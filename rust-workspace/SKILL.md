---
name: rust-workspace-split
description: "Decide how to divide a large Rust workspace into crates, and how to do it without making the build worse. Covers the legitimate reasons to split (change rate, dependency weight, audience, release cadence, compile blast radius), finding the real seams in existing code, dependency direction rules and layering, crate taxonomy and naming, workspace mechanics (workspace.dependencies, workspace.package, workspace.lints, default-members, resolver), enforcing the boundaries in CI, isolating heavy or optional dependencies behind features, proc-macro crates, testing across crate boundaries, and a step-by-step migration playbook that keeps the public API stable while you extract. Also covers the failure mode on the other side: 60 tiny crates and a utils god-crate."
---

# Splitting a Workspace Into Crates Skill

A crate boundary in Rust is not a namespace. It is **a compilation unit, a version boundary, a visibility boundary, and a semver contract** — all at once. That is why splitting well pays off enormously, and why splitting badly is one of the more expensive mistakes a Rust codebase can make.

The two failure modes are symmetrical and both common:

- **The monolith.** One 200k-line crate where every change recompiles everything, nothing is `pub(crate)`-clean, and a "library" cannot be used without also pulling the CLI's dependencies.
- **The confetti.** Sixty crates, a `crates/utils` that everything depends on, an acyclic-looking graph that actually needed two `pub` re-exports to break a cycle, and a build that is *slower* than the monolith because every crate is a `lib` with `-O` codegen and a generic-heavy public API.

The goal is a graph where **each edge is a decision you can explain**: "this depends on that because X changes for Y reasons, or because it needs Y's API, or because it ships on its own, or because it is heavy and optional." If you cannot write the sentence for an edge, the edge — and probably the crate — should not exist.

## When to use this skill

- A workspace has grown past ~20–30k lines and the build is slow, or one member is a dumping ground.
- Deciding whether a new piece of functionality should be a new crate.
- Reviewing a proposed workspace layout (`crates/*`, `core`/`app`/`cli`), or a PR that moves code between crates.
- The build is slow and `cargo build --timings` shows a single crate is always the critical path.
- A library crate cannot be consumed without pulling half the application's dependencies.
- Two teams are fighting over one crate's release cadence.
- A cycle appeared and someone wants a `pub use` hack to "fix" it.
- Extracting modules from a monolith into crates, incrementally, without breaking downstream users.

Do not use it for: deciding *whether* to add an external dependency (§`rust-deps` covers that), or for module-level organisation inside one crate (that is `rust-patterns` §9 — a crate boundary is not the first answer; a module boundary is).

## 1. What a crate boundary actually buys and costs

**You get:**

| Benefit | Mechanism |
| --- | --- |
| Incremental compilation | Cargo compiles per crate; an unchanged dependency is not rebuilt |
| Parallelism for free | Independent crates compile on separate cores |
| Real encapsulation | `pub(crate)` stops at the crate edge — you *must* write `pub` and mean it |
| Honest semver | A breaking change in a leaf is a version bump you can review |
| Optional dependency isolation | `cargo build -p cli` does not build the `sqlx`-heavy crate |
| Feature scoping | A member can enable a feature on a dependency without affecting siblings in a `-p` build |
| Independent release | `cargo publish -p my-core` on its own cadence |
| Independent ownership | CODEOWNERS, CI jobs, and review gates per crate |
| Test isolation | `cargo test -p my-core` does not build the whole workspace |
| A hard constraint against layering violations | A core crate *cannot* `use` an adapter if the dependency edge would be a cycle |
| Proc-macro isolation | The only way to isolate `syn`/`quote` from the rest of the build |
| `no_std` / target separation | A `no_std` core crate with a `std` adapter beside it |

**You pay:**

- **A `Cargo.toml` per crate**, with its own dependency declarations — duplicated unless you use `[workspace.dependencies]`.
- **A visibility cliff.** Anything shared across the boundary must be `pub`, documented, and semver-covered. "Temporary" internals leak into your API.
- **A type-identity hazard.** Two copies of a crate at different versions → incompatible types. And two copies of *your own* crate is worse.
- **More `pub` surface = more semver = more churn.**
- **A feature graph you now have to reason about.** Features unify across a workspace invocation, not across a crate.
- **Codegen per crate.** Each `lib` gets its own codegen unit and, with LTO, more cross-crate inlining friction. Many tiny generic-heavy crates can genuinely be *slower* to build and to run.
- **Worse inlining across the boundary** unless `#[inline]` or LTO is in play.
- **A `Cargo.toml` that is now a design document** — and someone will add a dependency that points the wrong way.

The honest summary: **split when a boundary removes a coupling you are feeling. Do not split because "that's how big projects look".**

## 2. The five legitimate reasons to split

A crate boundary is justified by exactly one (ideally more) of these. If none apply, keep it a module.

### 2.1 Change rate (the strongest reason)

If two parts of the code change for *different reasons* and at *different rates*, separating them means a change to one does not recompile the other.

**The test:** look at `git log --name-only` over the last six months. Are there two clusters of files that always change together, and clusters that almost never change together? Split along the *gap*, not inside the cluster.

**The measurement:** `cargo build --timings` after a touch to the leaf. If touching `validation.rs` rebuilds the whole app, that is a boundary that wants to exist.

**The corollary no one likes:** if a crate changes every commit, every change rebuilds its dependents. A "core" crate that everything depends on and that changes constantly *is* the monolith with extra steps. **Move the stable part up and the churny part down** — the reverse of the intuitive layering.

### 2.2 Dependency weight

If a chunk of code needs a heavy or platform-specific dependency (`tokio`, `sqlx`, `reqwest`, `openssl`, `ring`, `regex`, `clap`, `wasm-bindgen`, `windows-sys`), isolate it so consumers who do not need it do not build it.

**The test:** `cargo build -p thin-crate` — does it pull the heavy crate into the graph? If building the CLI forces `sqlx` to compile, the database layer is on the wrong side of a boundary.

**The pattern:** `my-core` (deps: `serde`, `thiserror`) ← `my-store-sql` (deps: `sqlx`) ← `my-cli`. `my-core` never sees `sqlx`; a `no_std`/embedded consumer can use `my-core` alone.

### 2.3 Audience / publication

If a part is a library someone else (a downstream team, crates.io, another repo, an embedded consumer) should use *without* the application, it must be its own crate. `pub` in a binary-only crate is the worst of both worlds: a contract, with no consumer.

### 2.4 Release cadence and semver

If two components need different version numbers, or one is published and one is not, split. A crate at `0.3` that is published alongside an unpublished CLI should be two crates — the CLI's churn must not look like a breaking change for the library.

### 2.5 Team ownership

Different CODEOWNERS, different CI gates, different review rules — a crate boundary makes that enforceable (and `pub` makes the contract visible). Don't fake it with a module if CODEOWNERS must differ in the same file tree... though note that CODEOWNERS is path-based and works fine on modules. This reason is the weakest of the five; treat it as a tiebreaker.

### And one reason that is *not* legitimate

**"It's cleaner."** A module is cleaner. A crate edge is a hard wall with a semver cost. Modules give you organisation for free; crates give you isolation for a price. If you cannot name which of §2.1–§2.5 you are buying, buy a module instead.

## 3. Finding the real seams

Do not split by directory name or by what the last architecture diagram said. Read the evidence.

### 3.1 The dependency graph of modules

Before there are crates, there are `mod`s and `use` statements. Run a tool or write a throwaway script:

- `cargo modules structure --lib` (`cargo-modules`, a plugin) prints the module tree and its edges.
- `cargo depgraph --workspace-only` (`cargo-depgraph`, a plugin) draws the *crate* graph once split.
- For a monolith: `grep -r "use crate::" src/` and group, or have a quick script count edges between top-level modules. Lines are not the signal; **edges** are.

You are looking for:

- **Modules with few incoming edges and many outgoing** → bottom of the graph → candidates for a leaf crate (`core`, `types`, `proto`).
- **Modules with many incoming edges and many outgoing** → mediators → candidates for their own mid-layer crate.
- **A module with edges in every direction** → it is not a module, it is a god-module; it needs splitting *before* crates are involved.
- **Two modules that depend on each other** → a cycle; either merge them or extract the interface into a third crate that both depend on (see §5).

### 3.2 The churn map

```bash
git log --since='6 months ago' --name-only --pretty=format: | sort | uniq -c | sort -rn | head -50
```

Then for each of the top candidates, count how many *distinct* commits touched them, not how many lines changed. A file touched 100 times in 100 commits is churn; a file touched 100 times in 2 commits (a rewrite) is not.

**The rule:** pairs of files with high *co-change* are a single unit. Pairs with near-zero co-change are the gaps to split along.

### 3.3 The data-flow map

Where do the owned types live, and who constructs them?

- Types that **flow everywhere** (an `Id`, a `Timestamp`, an `Error`) belong in a leaf crate with no dependencies — that is the `types`/`core` crate.
- Types that **flow one way** (a request DTO into a handler) belong at the boundary where they are defined; do not centralise them "for reuse".
- Types that are **constructed in one place and read in many** (a parsed config) belong in the crate that constructs them, re-exported.

**The inverse question is the useful one:** if I move this type into a shared crate, who then depends on whom? A shared crate that everything depends on becomes the new monolith if it also contains logic.

### 3.4 The "would I publish this separately?" question

For each candidate boundary: would you, in a perfect world, release this to the world on its own with a README? If yes, it is a crate. If no — if it is only meaningful inside your app — it is a module, a *workspace-internal* crate at most (and that is still a legitimate reason: isolation, not publication).

### 3.5 The compile-time question

`cargo build --timings` on a clean build, sorted by "unit time". The crates on the critical path are the ones where the *round trip* is long. A 40-second `syn` compile that runs in parallel with 20 other crates is not the problem; a 4-second crate that is always first and always rebuilt is.

**The goal is not "fewer crates compiling" — it is "the crates you touch most are at the bottom of the graph and rebuild least".**

## 4. When NOT to split

Say this out loud before you propose a split, because it is the more common correct answer:

- **The workspace is under ~10k lines.** One crate is fine. Rust compiles a 10k-line crate fast enough that the boundary costs more than it saves.
- **The boundary would cross a hot, churning module.** A "core" that changes every commit and that everything depends on is worse than a monolith: every change cascades.
- **The two parts talk to each other constantly.** If a function call crosses the boundary 200 times, you will be exporting types both ways, and the crate edge becomes a `pub` tax on every internal type.
- **You are doing it for "architecture".** Modules give architecture. Crates give isolation, and charge semver for it.
- **The only motivation is that a file is long.** Delete code, extract a function, or split the module — a 3,000-line file is a readability problem, not a crate problem.
- **Two crates that would only ever be published together and deployed together, with the same dependency set and the same churn.** You are paying a semver tax for a `mod` line.

**The two-crate sanity test:** if you merged the proposed crates back into one, what would break? If the answer is "nothing, it'd just be a bigger file", do not split.

## 5. Layering: which direction the arrows point

The single most important rule of a workspace: **the dependency graph is a DAG, and the arrows point toward the stable core.**

### 5.1 The canonical layered shape

```
            my-cli        my-server        my-wasm-lib
               │               │                │
               └───────┬───────┘                │
                       ▼                        ▼
                   my-app  (wiring, use-cases, orchestration)
                       │
          ┌────────────┴─────────────┐
          ▼                          ▼
    my-domain (entities, pure logic)   my-adapters (sql, http, fs)
          │                          │
          └──────────┬───────────────┘
                     ▼
                 my-core   (types, ids, errors, traits — no I/O, near-zero deps)
```

**Rules that fall out of it:**

1. **`my-core` depends on almost nothing.** `serde`, `thiserror` at most. No `tokio` (unless it is genuinely a core type), no I/O, no logging initialisation, no globals. Keep it `#![forbid(unsafe_code)]`-able and `no_std`-able.
2. **`my-domain` depends on `my-core` only.** Pure logic, no `sqlx`, no `reqwest`, no filesystem. If it needs time, it takes a `Clock` trait defined in `my-core`.
3. **`my-adapters` depend on `my-domain` + `my-core`** and implement the traits declared in `my-core`/`my-domain`. The traits live *below*, the implementations *above* — dependency inversion.
4. **`my-app` depends on `my-domain` and `my-adapters`**, wires them together, exposes use-cases. This is where `sqlx` enters the graph.
5. **Binaries (`my-cli`, `my-server`) are thin.** `main.rs` parses arguments, builds a runtime, installs tracing, calls `my_app::run(...)`, maps the error to an exit code. Every line of logic in `main.rs` is a line that cannot be tested by an integration test on a library.
6. **Nothing in the lower layers imports upward.** `my-core` cannot know `my-adapters` exists. This is enforced by the graph: an upward edge is a cycle, and Cargo refuses it.
7. **Sideways edges are a smell.** `my-a` ↔ `my-b` means either they are one crate, or the shared thing belongs in `my-core`, or the arrows should be inverted with a trait.

### 5.2 The contract crate (breaking cycles legitimately)

Two crates genuinely need each other. Options, in order of preference:

1. **Merge them.** If they are that entangled, they are one unit of change. This is the right answer more often than anyone admits.
2. **Extract the shared types into a third crate** — `my-contract` — that both depend on. The edge now points down, not sideways.
3. **Invert with a trait.** Define the interface in the *lower* crate; the higher crate implements it and passes the value in. `my-domain` defines `trait Store`; `my-adapters` implements it; `my-app` connects them.
4. **`pub use` hack.** Never. See §10.

### 5.3 The "everything depends on core" trap

A `my-core` crate that everyone depends on is the working shape, *provided* it is **stable and small**. The moment `my-core`:
- grows a `my-core::utils` module,
- starts depending on `tokio`/`serde_json` "just for one type",
- changes every commit,

it has become a god-crate and every change rebuilds the workspace. Watch its `git log` churn and its dependency list. The fix is to move the churny bits *downstream* (into the crate that uses them) and keep `core` boring.

## 6. The crate taxonomy

Name crates by their **role in the graph**, not by the technology inside them. A predictable suffix tells a reader what to expect from `Cargo.toml` without opening it.

| Suffix | Role | Deps | `pub` surface |
| --- | --- | --- | --- |
| `-core` / `-types` | Ids, newtypes, errors, traits, pure helpers | Near zero | Broad — this is the vocabulary |
| `-domain` / `-model` | Entities and pure logic / state machines | `core` only | Broad types, narrow constructors |
| `-contract` / `-proto` | Interfaces, DTOs, wire types shared by two sides | `serde` | Broad — it is a contract |
| `-store` / `-repo` / `-sql` | Persistence adapters | `domain`, `sqlx` | Implements traits |
| `-client` / `-http` | Outbound adapters | `domain`, `reqwest` | Implements traits |
| `-app` / `-service` | Orchestration, use-cases, wiring | `domain`, adapters | The use-case surface |
| `-cli` | Argument parsing, exit codes, stdio formatting | `app`, `clap` | None (bin) |
| `-server` | HTTP/gRPC routes, middleware, bootstrap | `app`, `axum` | None (bin) |
| `-macros` | `proc-macro = true` | `syn`, `quote` | Obviously |
| `-test-support` / `-testing` | Fixtures, fakes, builders shared by tests | dev-ish | Internal |
| `xtask` | Build orchestration (`cargo xtask ci`) | anything | Bin, never published |

**Naming conventions that matter:**

- **Prefix by product, suffix by role:** `myapp-core`, `myapp-store`, `myapp-cli`. In a workspace, `cargo build -p myapp-` completion works and the graph groups visually.
- **Never name a crate after its dependency** (`my-tokio`, `my-sqlx`). Dependencies change; the role does not.
- **Never a `-utils` crate.** See §7.
- **`xtask`** is the one exception to the prefix rule; it is a convention everyone recognises and it is never published.
- **Match the directory to the crate name** (`crates/myapp-core/`) — `cargo` cares about the `name` in `Cargo.toml`, but humans care about the path, and a mismatch will eventually break someone's `-p`.

## 7. The `utils` god-crate trap

A crate called `common`, `shared`, or `utils` will, without exception, become the most-depended-on crate in the workspace and the least cohesive. That is the definition of a god-crate: high afferent coupling (many in-edges), low cohesion (unrelated contents).

Symptoms:

- `myapp-utils` has 30 modules and `Cargo.toml` lists `serde`, `chrono`, `regex`, `tokio`, `rand`.
- Every new helper goes there "so someone can reuse it".
- Moving a type out is a breaking change for six crates.
- Removing a dependency from it is impossible.

**The fix, in order:**

1. **Move each helper to its sole consumer.** If `utils::slugify` is called only from `myapp-app`, it belongs in `myapp-app` (or a module inside it). A crate with one internal consumer is not a shared crate — it is a misplaced function.
2. **Split by domain, not by "utility".** `myapp-formatting`, `myapp-retry` — named for what they do, depends on what they need.
3. **The genuinely shared bits go in `-core`**, where they should have been: an `Id`, a `Timestamp`, a `Result` alias.
4. **Keep the old path alive with `pub use`** for a migrational window, then delete it.

The litmus test for a shared crate: **name two independent consumers**. If there is one, it is not shared. If the second consumer would only use one function, inline it there too.

## 8. Workspace mechanics

### 8.1 Layout and root manifest

```toml
# Cargo.toml (virtual workspace root — no [package])
[workspace]
resolver = "3"                      # "2" if not on edition 2024
members = ["crates/*"]
default-members = ["crates/myapp-cli"]   # `cargo run` / `cargo build` with no -p
exclude = ["vendor/*"]

[workspace.package]
version = "0.4.0"
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"
repository = "https://github.com/team/myapp"

[workspace.dependencies]
# external
serde = { version = "1", default-features = false, features = ["derive"] }
thiserror = "2"
anyhow = "1"
tokio = { version = "1", default-features = false, features = ["rt", "macros", "sync", "time"] }
tracing = "1"
# internal — declared once, so members cannot drift
myapp-core = { path = "crates/myapp-core" }
myapp-domain = { path = "crates/myapp-domain" }
myapp-app = { path = "crates/myapp-app" }

[workspace.lints.rust]
unsafe_code = "forbid"              # per-member opt-out with an explicit allow

[workspace.lints.clippy]
pedantic = { level = "warn", priority = -1 }
unwrap_used = "warn"
```

```toml
# crates/myapp-core/Cargo.toml
[package]
name = "myapp-core"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
license.workspace = true

[dependencies]
serde = { workspace = true }
thiserror = { workspace = true }

[lints]
workspace = true
```

Notes that bite:

- **`default-members`** decides what `cargo build`/`cargo run`/`cargo test` do with no `-p`. Without it, that is *every published member*, which is slow and surprising. Set it to the binaries, or to the whole workspace deliberately.
- **`resolver = "3"`** requires edition 2024 members; `"2"` is required in a virtual workspace to stop dev-dependency features unifying with normal ones. A missing resolver in a virtual workspace is a silent behaviour regression versus a single crate.
- **`[workspace.package]`** with `version.workspace = true` gives one version for the whole workspace — right for internal crates, and a decision you must make consciously for published ones (see §8.4).
- **`[workspace.lints]` + `[lints] workspace = true`** (stable since 1.74) is one place for lint policy; a member can `#![allow(...)]` locally but cannot forget to opt in.
- **Members are globs** — adding `crates/foo/` is enough. Don't hand-maintain the list.

### 8.2 Where the `Cargo.lock` lives

At the **workspace root**, always, and committed for anything with a binary. A stray `Cargo.lock` inside a member that *is* a member is ignored by Cargo but confuses git and reviewers, and is a common leftover from a `cargo new` in the wrong place. A member that is excluded (`exclude = [...]`) legitimately has its own lock — that is the only case where a nested lock is right.

### 8.3 Internal dependency declarations

- **Always `path` deps from `[workspace.dependencies]`** (§`rust-deps` §6). A member with `myapp-core = { path = "../myapp-core" }` and another with `myapp-core = "0.4"` is two crates in the graph.
- **Members must never declare an internal version requirement** unless they are publishing. If you publish, use `version.workspace = true` and a `path` — Cargo publishes the version, resolves the path locally.
- **Do not `use` a sibling crate's private types via a re-export** — that is a cycle in disguise; §10.

### 8.4 `publish = false` where it applies

```toml
[package]
publish = false
```

Set on every internal crate that is not meant to go to crates.io: the CLI, the server, `xtask`, test-support, and the internal layers. It documents the intent and prevents an accidental `cargo publish --workspace`. Then `cargo publish -p myapp-core` is the only way to release the library, which is what you want.

### 8.5 Versioning strategies

Two coherent options; pick one and apply it everywhere.

- **Workspace-versioned.** One version in `[workspace.package]`, every crate released together. Simple, no skew possible, and correct when the crates are consumed only by your own binaries or published as a set. `cargo-release` and `cargo workspaces version` both support it.
- **Independent versions.** Each crate has its own `version = "…"`. Only correct for a published *library* line with its own semver story. It requires that published crates depend on each other with a range, and it makes `cargo update` a thing you think about.

**Never mix.** A workspace where `core` is at `0.4.0` independently and `cli` inherits the workspace version will produce confusion the first time `core` breaks.

## 9. Enforcing the boundaries

A layered graph is a convention until something fails the build. Enforce the three rules that matter:

1. **No cycles.** Cargo enforces this already (it will not accept the manifest). What Cargo does *not* catch is the cycle you "fixed" by moving a type into a third crate that both now depend on — that is legal and often the right answer, but check it still points down (§5.2).
2. **No upward edges.** A `my-core` that depends on `my-app` is legal Cargo and a design error. `cargo tree -p myapp-core` should show the expected list; put that in a CI check.
3. **No duplicate majors.** `[bans] multiple-versions = "deny"` in `deny.toml` (§`rust-deps` §6).

Concrete gates:

```bash
# CI step 1: no duplicate majors, no banned crates
cargo deny check bans advisories

# CI step 2: the layering contract, as a script
cargo tree -p myapp-core --edges normal --prefix none | \
  grep -E 'myapp-(app|store|cli)' && { echo "layer violation"; exit 1; } || true
```

```toml
# deny.toml — ban a dependency edge that must not exist
[[bans.deny]]
name = "sqlx"
# combine with a per-crate override in your own CI script;
# deny.toml itself is workspace-wide, so prefer the cargo-tree check
# for *layer* rules and deny.toml for version/module rules.
```

Better than grep: a tiny `xtask` command (`cargo xtask check-layers`) that parses `cargo metadata --format-version 1` and asserts the allowed edges. It is ~60 lines of `serde_json` and it turns the architecture diagram into a test:

```rust
// xtask/src/main.rs — sketch
let meta: serde_json::Value = serde_json::from_str(
    &String::from_utf8(std::process::Command::new("cargo")
        .args(["metadata", "--format-version", "1", "--no-deps"])
        .output()?.stdout)?)?;
// for each package, for each dep on a myapp-* crate, assert allowed(pkg, dep)
```

**Test the boundaries, too.** A `trybuild` test in a crate that asserts a type cannot be constructed is the seam-level version of this (§`rust-testing` §3.4).

## 10. Anti-patterns

- **The `utils` / `common` god-crate.** §7. The single most common workspace disease.
- **The `pub use` cycle fix.** `my-a` re-exports a type from `my-b`, `my-b` re-exports a type from `my-a`. Cargo is happy (the cycle is in the *types*, not the manifest); a human is not. Any `pub use other_crate::…` that exists to paper over a cycle is a design error. The legitimate use is a facade/migration (§12).
- **Splitting by file count.** A 4,000-line `lib.rs` becomes twelve 300-line crates with a single consumer each. Net cost: 12 manifests, 12 semver contracts, a codegen unit per crate, and no isolation bought — because they all change together.
- **The layer-inverted `core`.** `my-core` depending on `tokio`, `sqlx`, or `serde_json` "for one type". Once it does, every consumer of `core` builds `tokio`. Check `cargo tree -p myapp-core --depth 1` before merging.
- **The stable-looking crate that churns.** A `core` at the bottom of the graph that changes every commit is the worst possible arrangement: every change rebuilds the world. Move the churn upward.
- **The missing `default-members`.** `cargo build` at the root silently builds 22 crates including five binaries and the wasm target.
- **Members with their own `Cargo.lock`.** See §8.2.
- **`version = "0.4"` on an internal path dep.** Two copies of your own crate in the graph, then a type mismatch between "the same" type.
- **`publish = false` forgotten** on the CLI, so `cargo publish --workspace` tries to ship it.
- **A `-macros` crate that is not a proc-macro crate**, or a proc-macro crate that also exports runtime types (that is what a second, normal crate is for — proc-macro crates cannot export non-macro items).
- **`-test-support` as a `[dev-dependencies]`-only crate** — that is right — **but a `-test-support` that is actually a runtime dependency.** If production code needs the fakes, the trait boundary is wrong.
- **One giant `tests/` integration crate** alongside 12 library crates that all need the same fixtures. Shared fixtures belong in a `myapp-test-support` crate consumed as a dev-dependency.
- **Feature-gating a crate boundary.** If `crate-b` is optional, that is a crate with an optional dependency or a `cfg` — but never a *feature that enables a different crate with the same API* (features must stay additive; §`rust-patterns` §9.4).
- **The two-crate split that shares 20 types.** Instant signal that the boundary is in the wrong place, or a `-contract` crate is missing.
- **A workspace with no `resolver`** in a virtual manifest, silently unifying dev-dependency features.
- **Cross-crate `#[inline(always)]` spray** to "fix" the boundary's performance cost. If the call overhead matters, the boundary is wrong (or LTO is the answer).

## 11. Crossing the boundary: types, traits, and features

**Types that cross must be named in the lower crate's public API.** That is the contract. If `my-core` returns a `Vec<Record>` and `Record` is defined in `my-core`, fine. If `Record` lives in `my-domain`, `my-core` cannot name it — you need to invert the arrow or move `Record` to `my-core`.

**Traits in the lower crate, implementations in the upper.** This is the whole of dependency inversion, and it is the reason `my-domain` can be tested without a database: it holds `trait Store`, `my-store-sql` implements it, `my-app` passes one in.

**Feature gates across crates:**

- A member may enable features on an inherited dependency: `serde = { workspace = true, features = ["rc"] }` — additive, correct.
- A member cannot *disable* features another member enabled, in a `--workspace` build. If `myapp-store` needs `sqlx` and `myapp-cli` does not, then `cargo build -p myapp-cli` is the only way to get the benefit. Document that.
- A **feature that switches between two crates with the same API is a bug** — features are additive. Use a runtime strategy, or a `-store-sql` / `-store-memory` pair that `my-app` chooses at wiring time.
- **Heavy optional dependencies** belong in their own crate, not behind `optional = true` in a shared crate — an optional feature in a shared crate is still compiled for anyone who enables it, and the feature unification is workspace-wide. A separate crate makes the isolation an edge in the graph instead of a flag.

## 12. The migration playbook

Extracting a crate from a monolith, **without breaking the public API during the move**. This is the sequence that works; do it in one PR per step, or one PR per crate if you are brave.

### Step 0 — pick the leaf

Choose a module with **no incoming edges from the rest of the app except `use crate::foo`** and the fewest dependents. Extract leaves first; the graph stays acyclic by construction. If the leaf is a type-only module (`types`, `error`), it is the ideal first extraction.

### Step 1 — create the crate, move the code

```bash
cargo new --lib crates/myapp-core
```

Move the module's files in, fix the `use crate::…` paths to `use myapp_core::…` or `super::`, add `myapp-core = { path = "../myapp-core" }` to the root crate and the `[workspace]` members glob.

### Step 2 — leave a re-export shim

```rust
// src/core.rs — the old module, now a facade
pub use myapp_core::*;
```

This is the **only** legitimate `pub use` that exists to paper over a boundary, and it has a lifetime: it keeps every existing `use crate::core::Type` compiling, so the move is invisible to the rest of the codebase and to any downstream user.

### Step 3 — migrate call sites (or don't, immediately)

If the shim is in place, you can migrate `use crate::core::X` → `use myapp_core::X` in a follow-up, or leave it. The shim costs nothing at runtime and one line of API surface. Do give it a deadline: `#[deprecated(note = "use myapp_core directly; this re-export is removed in 0.6")]` on the module.

### Step 4 — delete the shim, bump the version

Removing the shim is a visible, reviewable diff ("removed re-export; imports updated"), not a hidden refactor.

### Step 5 — verify the isolation

```bash
cargo build -p myapp-core          # should build with a tiny graph
cargo tree -p myapp-core --depth 1 # should show no myapp-* and no tokio/sqlx
cargo build --timings              # the leaf should be off the critical path
cargo test --workspace
```

If `cargo tree -p myapp-core` shows `tokio`, the extraction is not finished: something in the leaf depends on the app's heavy deps, and either that type moves or the trait comes down.

### Step 6 — one crate at a time

Do not extract five crates in one PR. Each extraction is a chance to find a cycle, a hidden dependency, or an API leak. One at a time, each with a working `cargo test --workspace`.

### The order that minimises pain

1. `types` / `core` (nothing depends on it, it depends on nothing) — biggest win, simplest graph.
2. `contract` / `proto` (shared DTOs).
3. `domain` (pure logic, traits).
4. adapters one by one (`store-sql`, `client-http`) — each isolates a heavy dependency.
5. `app` (if it is not already the root).
6. binaries (`cli`, `server`) last — by then the library graph is stable and the binaries are thin.

## 13. Testing across the boundary

- **Unit tests live with the code**, in `#[cfg(test)] mod tests` inside the crate. Private internals are testable there and nowhere else.
- **Integration tests live in the crate's `tests/`**, using only its `pub` API. If a behaviour cannot be tested through `pub`, it is either an API gap or a unit test.
- **Workspace-level integration tests** (a `tests/` in a binary or an `xtask`) exist for the *wiring*: CLI exit codes, a smoke test of the whole stack. Keep them few and slow-marked.
- **A `myapp-test-support` crate** holds fixtures, fakes, and builders that several crates need. It is a dev-dependency, never a runtime one. Its own `Cargo.toml` may depend on `myapp-core`; its dependents add it under `[dev-dependencies]`.
- **The `pub`-API-only rule is the boundary's test.** If your integration tests import from `myapp-core::internal::…`, you have leaked an internal into the contract.
- **`cargo test -p myapp-domain`** should be fast and dependency-free — that is the payoff of the layering, and it is worth asserting in CI (a job that runs `cargo test -p` on the leaf crates with a short timeout).
- **`trybuild`** in the contract crate for the type-level invariants that cross the boundary.

## 14. Measuring whether the split worked

| Metric | Before | Good after |
| --- | --- | --- |
| `cargo build --timings`, critical path | one crate, 90% of time | split across several, no single dominant unit |
| Time to rebuild after touching a hot leaf | whole workspace | leaf + its consumers only |
| `cargo tree -p myapp-core --depth 1` | — | no heavy deps, no `myapp-*` |
| `cargo build -p myapp-cli` dep count | includes `sqlx` | excludes it (if the CLI doesn't need it) |
| `cargo test -p myapp-domain` | — | runs in <1s, no I/O |
| Duplicate majors (`cargo tree -d`) | — | none |
| Members | 1 | 6–12 for a 50k-line app — not 40 |
| `git log` churn of `myapp-core` | — | low (stable core) |
| New `pub` items per PR | — | a manageable diff, because the contract is explicit |

**If the split made the build slower**, that is information: either the leaf-touching parts are on the wrong side, or the crates are too small/generic-heavy for their codegen, or LTO is off. Check `cargo build --timings` before blaming the split itself.

## 15. Review checklist

Before you present a workspace layout, check:

- [ ] Can I name which of §2.1–§2.5 justifies each crate boundary?
- [ ] Does each edge in the graph point toward the stable core — no upward, no sideways, no cycle?
- [ ] Is `my-core` free of `tokio`/`sqlx`/`serde_json`, and is it the *least* churning crate in the workspace?
- [ ] Is there a `utils`/`common` crate? If yes, §7.
- [ ] Do internal crates depend on siblings via `[workspace.dependencies]` paths, never versions?
- [ ] Are `publish = false` crates set, and is `default-members` set?
- [ ] Does the root `Cargo.toml` have a `resolver`?
- [ ] Do the binaries (`cli`, `server`) contain only parsing, wiring, and exit-code mapping?
- [ ] Is there a CI check for the layering contract, or is it just a convention?
- [ ] Is `cargo tree -d` clean across the workspace?
- [ ] Do the `-test-support` fakes stay out of production dependencies?
- [ ] Did I extract leaves first, with a re-export shim during the move?
- [ ] If I merged this crate back into its parent, what would actually break? (If nothing — don't split.)

## 16. The one-paragraph version

Split when a boundary removes a coupling you are feeling: a different change rate, a heavy dependency you want isolated, a separate audience or release cadence, or a compile unit on the critical path — never for "clean architecture" alone, because a module gives you organisation and a crate charges you semver for isolation. Read the evidence first: the module `use` graph for candidate seams, `git log --name-only` co-change for the gaps, `cargo build --timings` for the critical path, and `cargo modules`/`cargo depgraph` for the shape. Lay the graph out so arrows point at a small, stable, dependency-free `core`; put traits in the lower crate and their implementations in the higher one; give binaries nothing but argument parsing and exit codes. Declare internal edges once in `[workspace.dependencies]`, set `default-members` and a `resolver`, `publish = false` everything that is not a library, and enforce the layering in CI with `cargo deny` plus a `xtask check-layers` that reads `cargo metadata`. Extract leaves first, leave a `pub use` shim behind for one migration window, then delete it and bump. Avoid the `utils` crate like a debt — a crate with one consumer is a misplaced function; a `core` that changes every commit is the monolith with extra steps; and a cycle "fixed" with a `pub use` is a cycle that will be back. Six to twelve crates for a 50k-line application, each with a sentence explaining its edge, is the shape; forty crates and a `common` is the other failure mode, arriving by another road.
