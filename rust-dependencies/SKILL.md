---
name: rust-deps
description: "Keep a Rust project's dependency surface small and deliberate — especially in a Cargo workspace with several crates. Covers promoting transitive dependencies to direct ones at zero build cost, re-export facades, workspace version unification, feature minimalism, std replacements, feature-unification traps, and the cargo tooling (tree, machete, deny, bloat, timings) that proves a change worked. Use when auditing dependencies, splitting or merging workspace crates, fighting compile times or binary size, or reviewing a Cargo.toml diff."
---

# Rust Dependency Diet Skill

Adding a dependency in Rust is cheap in the small and expensive in the large. The cost is not the line in `Cargo.toml` — it is the **compile units**, the **binary bytes**, the **supply-chain surface**, the **semver churn**, and the **audit burden** it creates for every consumer of your crate.

This skill is about reducing that surface *without* reinventing HTTP clients. The core trick, and the one people miss: **a crate that is already in your dependency graph is nearly free to depend on directly.** If `bytes 1.7` is already being compiled because `reqwest` needs it, declaring `bytes = "1"` yourself adds *zero* compilation, *zero* binary size, and *zero* new supply-chain exposure — it just makes the edge explicit, reviewable, and yours to control.

Most of the rest is knowing what a workspace does to your resolution and what Cargo will not tell you unless you ask.

## When to use this skill

- Auditing or shrinking `Cargo.toml` / `[workspace.dependencies]`.
- Deciding whether a new dependency is worth adding, or whether something already in the tree covers it.
- Compile-time or binary-size complaints (`cargo build --timings`, `cargo bloat`).
- Adding, splitting, or merging crates in a workspace, and reconciling their versions.
- Reviewing a diff where someone added a crate for one function.
- Diagnosing duplicate crate versions or surprising feature unification.
- Designing a library's public API so downstream users need fewer direct dependencies.

Do not use it to argue that a security-critical crate should be replaced by hand-rolled code. Cutting `ring` or `rustls` for a dependency count is a bad trade; say so.

## 1. The cost model: what you are actually optimising

Count these, in this order:

1. **Compile units not already in the graph.** New crates, and new `proc-macro` / `-sys` crates especially.
2. **Duplicate major versions.** Two copies of the same crate in one binary: double compile, double size, type-incompatibility between the copies.
3. **Enabled features.** A dependency with default features on may pull ten more crates than the one feature you wanted.
4. **Binary size and code paths.** `cargo bloat --release --crates` tells you which crates cost bytes.
5. **Supply-chain and audit surface.** Every crate is an argument in `cargo deny check advisories`, and a partial-security-review target.
6. **Semver exposure.** Every direct dep's breaking release is your breaking release, plus a code change.
7. **Public API coupling.** Returning `sqlx::Error` makes `sqlx` part of your contract forever.

"Number of dependencies" as a raw count is the least interesting metric. A workspace with 40 crates that all resolve to one version each and none of which are proc-macros is healthier than three crates with three copies of `syn`.

## 2. Principles

- **Promote, don't add.** If it is in the graph, depending on it directly is a *bookkeeping* change, not a cost. That is the cheapest dependency you will ever add.
- **Declare a range, not a pin.** `bytes = "1"` unifies with whatever `1.x` is resolved; `bytes = "1.7.2"` starts a fight with the lockfile.
- **One version per crate across the workspace.** Version skew inside a workspace is the single biggest source of duplicated compile units.
- **Features are the hidden dependency.** `tokio` with `features = ["full"]` is a different, much larger crate than `tokio` with `["rt", "macros"]`. Treat a feature list as part of the dependency.
- **Never rely on an undeclared crate.** Rust 2018+ requires a `--extern` for `use foo::`; the only legitimate ways to reach a transitive crate are (a) declare it, or (b) use a re-export from a crate you do declare. "It works because something else pulls it in" is not a thing and never was.
- **Promotion is one-way.** You can always drop a direct dep again; you can never unsee an API you now call.
- **Cut what you don't need, keep what you can't prove you don't.** Measure with `tree`, `bloat`, `timings` before and after.
- **A workspace is a build unit, not a package unit.** Building the whole workspace unifies features across all members; building one member does not. Your results depend on the invocation.

## 3. The diagnostic workflow

Run these before proposing changes, and again after.

```bash
# What is in the graph, and who is pulling it?
cargo tree --workspace --depth 1                    # direct deps per member
cargo tree --workspace --duplicates                 # duplicate versions — the big win
cargo tree -i bytes --edges normal                  # who depends on bytes, and at what version
cargo tree -e features -i serde --workspace         # which members enable which features

# What is expensive?
cargo build --release --timings                     # per-crate compile time, HTML report
cargo bloat --release --crates -n 30                # binary size by crate
cargo llvm-lines --release | head -30               # monomorphisation bloat

# What is unused or dubious?
cargo machete                                       # unused deps (stable, fast)
cargo +nightly udeps                                # unused deps (more thorough)
cargo deny check bans                               # duplicate versions, banned crates
```

Notes on reading the output:

- `cargo tree -d` is the first thing to run in any workspace. Duplicates are almost always a version skew between members, not a genuine requirement.
- `cargo tree -i <crate>` prints the *reverse* graph with versions — that is exactly the "is it already here and at what version" question §4 answers.
- `cargo tree` defaults to `--edges normal,build`; add `-e all` to include dev-dependencies, or `-e normal` to exclude build scripts.
- `cargo tree` defaults to the current package. In a workspace, pass `--workspace` or `-p <member>` deliberately — the answer differs.
- `cargo build --timings` writes `target/cargo-timings/cargo-timing.html`; sort by "unit time" and look for `syn`, `proc-macro2`, `serde_derive`, `tokio`, `regex`, `ring`, `openssl-sys`. Those are the usual suspects.
- `cargo bloat --crates` is the honest measure of binary cost, not the crate count.

## 4. Pattern: promote a transitive dependency

**Problem.** You need `bytes::Bytes` (or `http::HeaderMap`, or `futures_util::StreamExt`, or `chrono::DateTime`). You do not want to add a dependency.

**Reality.** You are already compiling it. `reqwest` pulled `bytes 1.7` in. Adding `bytes = "1"` to your `Cargo.toml` adds **no compilation unit** — it promotes an existing node in the graph to a direct edge.

**Shape.**

```toml
[dependencies]
bytes = "1"                       # already resolved at 1.7 via reqwest — no new crate
http = "1"                        # already resolved via axum
futures-util = { version = "0.3", default-features = false, features = ["sink"] }
```

**Procedure.**

1. `cargo tree -i <crate> --edges normal` → confirm it is present, at what version, and via which path.
2. Declare a **range** matching its major version (`"1"`), not the exact patch. Cargo resolves it to the version already in `Cargo.lock`, so nothing recompiles.
3. `cargo tree -d` → confirm **no new duplicate** appeared.
4. `cargo build --timings` → confirm no new compile unit.
5. Optionally pin the feature set to what you actually use, so a later user of the crate does not drag in defaults.

**Why it is a win.**

- The dependency becomes *visible and reviewable* — it was already in your binary, now it is in your `Cargo.toml` where `cargo deny` and your reviewers see it.
- You can choose its features deliberately instead of inheriting whatever a mid-graph crate enabled.
- You can later drop the intermediate crate (`reqwest`) and keep `bytes`.
- Your MSRV and audit story now include it explicitly, which is honest.

**Why it can go wrong.**

- **Pinning a patch (`"=1.7.2"`) or a higher minor than the tree** forces a re-resolution and may recompile the whole subtree that depends on it. Declare `"1"`.
- **The transitive crate is an implementation detail.** Upstream may stop using it, or bump a major. You then own that migration — which is fine and predictable, and better than being silently exposed.
- **It is a proc-macro, a build-script-only crate, or a `-sys` crate.** Promoting these is usually wrong: you do not call them from your code, and their cost is real. Check before promoting.
- **The crate is behind a feature you would not otherwise enable.** Enabling that feature on the intermediate crate may pull *more* crates than the direct dependency would. Compare `cargo tree -e features` before and after.
- **You add a *different* major.** `chrono 0.4` in the tree, `chrono 0.5` in your manifest → two copies, double compile, incompatible types. The `cargo tree -d` check catches exactly this.

**The type-identity trap.** Two copies of a crate at different versions means `chrono::DateTime` from copy A is not `DateTime` from copy B, and your function will not compile. Promotion is most valuable *precisely* because it prevents that.

## 5. Pattern: reuse through re-exports

**Problem.** A library you consume re-exports the types you need (`axum::http`, `reqwest::StatusCode`, `sqlx::types::chrono`, `tokio::sync::mpsc`, `hyper::body`). You are about to add `http` as a dependency for one type.

**Solution.** Use the re-export. If the intermediate crate re-exports it, that crate has already made the API decision for you — and your types will be the same ones your other deps expect.

```rust
use axum::http::{HeaderMap, StatusCode};   // not: http = "1" in Cargo.toml
use reqwest::header::CONTENT_TYPE;         // not: headers = "0.4"
use tokio::sync::oneshot;                  // not: futures-channel
```

**Then, go one step further: re-export it yourself** if you are a library. `pub use bytes;` or `pub use serde;` means your consumers do not add the dependency and cannot get a version mismatch:

```rust
// lib.rs — the facade pattern
pub use bytes;                       // users write `mycrate::bytes::Bytes`
pub use serde::{Deserialize, Serialize};   // derive macros come along for free

pub mod prelude {
    pub use serde::{Deserialize, Serialize};
    pub use crate::error::{Error, Result};
}
```

This is how `axum`, `bevy`, and `sqlx` keep their ecosystems dependency-coherent. The rule: **a type that appears in your public API should be re-exported**, or the caller is forced to guess your dependency version.

**Trade-off.** Re-exporting makes that dependency part of your semver contract. Do it deliberately; do not blanket `pub use` everything.

## 6. Pattern: workspace version unification

**Problem.** `crates/a` wants `serde = "1.0.190"`, `crates/b` wants `serde = "1.0.210"`. Different features. Two resolutions, confusing lockfile, occasional duplicate.

**Solution.** One place to declare versions; members inherit.

```toml
# workspace Cargo.toml
[workspace]
members = ["crates/*"]
resolver = "2"                        # "3" if all members are edition 2024

[workspace.dependencies]
serde = { version = "1", default-features = false, features = ["derive"] }
serde_json = "1"
thiserror = "2"
anyhow = "1"
tokio = { version = "1", features = ["rt", "macros", "sync", "time"] }
bytes = "1"
tracing = "1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
clap = { version = "4", features = ["derive"] }
# internal crates: path dependencies declared once
my-core = { path = "crates/core" }
my-proto = { path = "crates/proto" }
```

```toml
# crates/consumer/Cargo.toml
[dependencies]
serde = { workspace = true, features = ["derive"] }   # additive, per-member
my-core = { workspace = true }
```

**What inheritance gives you.**

- One version per crate across the workspace → `cargo tree -d` is quiet by construction.
- One place to bump, one diff, one review.
- Members can *add* features, never *subtract* them — which is the correct semantics for additive features.
- Internal `path` deps declared once; no member can drift them.

**Member-level gotchas.**

- A member **cannot turn off** features another member (or the workspace) enabled. Feature unification is union, not intersection.
- `default-features = false` on an inherited dependency is historically awkward — put it in `[workspace.dependencies]` and have members opt in explicitly with `features = [...]`.
- `--workspace` builds unify features across all members for that invocation. `cargo build -p a` does not. If a member's build suddenly pulls half of `tokio`, check who else is in the same invocation.
- `resolver = "2"` is required in a virtual workspace to avoid unifying dev-dependency features with normal ones; edition 2024 workspaces should set `resolver = "3"`.

**Enforcement.** Put this in `deny.toml` and wire it into CI:

```toml
[bans]
multiple-versions = "deny"
# escape hatch for genuinely needed duplicates:
skip = []
```

Then a new duplicate fails CI with the two versions and the two dependency paths. This single check is worth more than every manual audit you will ever do.

## 7. Pattern: feature minimalism

**Problem.** `tokio = { version = "1", features = ["full"] }` in one member turns on 40 crates for everyone in the workspace and bloats the binary.

**Solution.** Enable the smallest feature set that compiles, and let consumers add theirs.

```toml
# workspace root: the shared minimum
tokio = { version = "1", default-features = false, features = ["rt", "macros", "sync", "time"] }
```

```toml
# a crate that needs networking
tokio = { workspace = true, features = ["net"] }
# a crate that needs fs
tokio = { workspace = true, features = ["fs"] }
```

**Rules.**

- Start from `default-features = false` and add back. Use `cargo add -F` or edit by hand, then compile.
- Use `dep:` syntax for optional deps so features do not silently create implicit feature names:

```toml
[dependencies]
serde_json = { version = "1", optional = true }

[features]
json = ["dep:serde_json"]
```

- A feature must be **additive**: enabling it on top of another combination must never break the build. Mutually exclusive features are a design bug.
- Never use `features = ["full"]` outside an application crate you control. It is a blanket global switch that defeats everyone else's minimalism.
- For libraries, list features in docs and test the important combinations: `cargo hack --feature-powerset test` (bounded with `--depth` or `--include-features`).

**Verify.** `cargo tree -e features -i tokio --workspace` then `cargo bloat --release --crates` before/after. If a feature change did not change the graph, revert it — don't carry the diff.

## 8. Pattern: drop a dependency to `std`

Before writing "add crate X", check whether std has it now. This is the only way to *reduce* a dependency count without losing functionality.

| Instead of | Use | Stable since |
| --- | --- | --- |
| `lazy_static` / `once_cell::sync::Lazy` | `std::sync::LazyLock` | 1.80 |
| `once_cell::sync::OnceCell` | `std::sync::OnceLock` | 1.70 |
| `once_cell::unsync::OnceCell` | `std::cell::OnceCell` | 1.70 |
| `atty` | `std::io::IsTerminal` | 1.70 |
| `num_cpus` | `std::thread::available_parallelism` | 1.59 |
| `backtrace` (for printing only) | `std::backtrace::Backtrace` | 1.65 |
| `byteorder` | `{to,from}_{le,be,ne}_bytes` on primitives | 1.32 |
| `memoffset` | `std::mem::offset_of!` | 1.77 |
| `bencher` / `test::black_box` | `std::hint::black_box` | 1.66 |
| manual boxed error for a kind | `std::io::Error::other` | 1.74 |
| `path-clean` hacks | `std::path::absolute` | 1.79 |
| `matches` crate | `std::matches!` / `assert!(matches!(..))` | 1.42 |
| `cfg-if` (sometimes) | `#[cfg(...)]` blocks | — |
| `itertools` (often) | `Iterator` adapters, `fold`, `try_fold` | — |

**Caveat:** each of these requires your **MSRV** to be at least that version. Never bump MSRV silently to drop a dependency — say "this requires Rust 1.80; your MSRV is 1.72, so keeping `once_cell` is the right call here."

Also in this category: **write the 20-line thing.** A one-function dependency (`is-odd`, `hex`, `percent-encoding` for one call site) is worth inlining if the implementation is short and the licence is permissive. The rule of thumb: *if it fits in a function and you can test it in a doctest, inline it.* But mind licences (check the original's terms before copying code) and mind the opposite failure: never hand-roll crypto, parsers of untrusted input, or anything where the crate is the security review.

## 9. Pattern: dev-dependencies and target-specific dependencies

**Two free lunches.**

**Dev-dependencies do not reach consumers.** `cargo tree -e all` shows them, but they are not in the binary and consumers do not build them. So a heavy `proptest` / `insta` / `criterion` / `reqwest`-in-mock-server is cheap for the ecosystem and only costs *your* test build. Two implications:

- Don't contort production code to avoid a dev-dependency.
- But *do* keep dev-deps in `[workspace.dependencies]` too, so their versions unify and the test graph does not duplicate them ten times.

**Target-specific dependencies are only compiled for that target.**

```toml
[target.'cfg(unix)'.dependencies]
nix = { version = "0.29", features = ["fs"] }

[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.59", features = ["Win32_Foundation"] }
```

A `windows-sys` dep does not compile on Linux, so it is not in the Linux binary and does not count against Linux compile time. `cargo tree --target x86_64-unknown-linux-gnu` shows the truth for a given target — the default `cargo tree` uses the host.

## 10. Pattern: workspace shape — merge or split

**Splitting costs.** Every new member is a `Cargo.toml`, a set of duplicated dependency declarations, and a potential version skew. Members also stop sharing private items — anything used across the boundary must be `pub(crate)` → `pub`, which widens your API and forces docs.

**Merging costs.** One version number for everything, no independent release cadence, worse incremental builds, and a feature-powerset that is larger than any consumer needs.

**Decision rule.**

- Split when a component has **independent versioning**, a **heavy optional dependency** (keep `sqlx` out of the CLI's binary), a **distinct audience**, or a **proc-macro** boundary (proc-macros must be their own crate).
- Split when the build graph benefits: a fast-changing leaf should not force recompiling the core.
- Do **not** split for "clean architecture" alone. A `crates/utils` that everything depends on and that depends on nothing is usually a sign the abstractions are in the wrong place.
- A crate with one function is a cost with no benefit. Fold it into its consumer until there is a second consumer.

**Internal crates: use `path` deps in `[workspace.dependencies]`, not version deps.** A member depending on `my-core = "0.3"` while also depending on `my-core = { path = "../core" }` is how you get two copies of your own crate in the graph — and then types from one do not match the other. If you publish workspace members, set `version = { workspace = true }` and keep the path link; Cargo handles both.

**`[workspace.dependencies]` with `default-features = false` and a member overriding it** does not work — see §6. Choose the workspace default, then add.

## 11. Pattern: replace heavy crates with lighter equivalents

Only when profiling or `cargo bloat` says it matters, and only when the replacement's correctness story is at least as good.

| Heavy | Lighter | When it applies |
| --- | --- | --- |
| `reqwest` (default TLS, hyper, h2, …) | `ureq` (blocking, fewer deps) | simple blocking HTTP; no HTTP/2 needed |
| `regex` | `regex-lite` | no Unicode classes / no need for the full engine |
| `serde` + derive | manual impls | 3 tiny types in a no-proc-macro crate |
| `chrono` (default) | `chrono` with `default-features = false` or `time` | you only need formatting or only need durations |
| `uuid` with `v4` + `serde` | `uuid` with just `v4` | no, really, you are not serialising it |
| `tokio` full | `tokio` with `rt` + `net` | almost always |
| `parking_lot` | `std::sync::Mutex` | uncontended short locks |
| `anyhow` | `thiserror` only | you are a library (see `rust-patterns` §4.1) |

**Proc-macro crates are the expensive ones.** `syn`, `quote`, and `proc-macro2` are a large fixed cost in every build that uses a derive, and they recompile on every clean build. Fewer derive-heavy dependencies in leaf crates is a real compile-time win. Do not add `serde` with `derive` to a crate that serialises one struct by hand.

## 12. Pattern: align, don't fork (`[patch]`)

**Problem.** A transitive crate pulls an old or vulnerable version of something, and you cannot change it.

**Solution, in order of preference:**

1. Bump your direct dependency so it moves to the newer transitive version.
2. Add a direct dependency at the desired version — this *unifies* (that's the promotion pattern from §4) rather than patching.
3. `[patch.crates-io]` pointing at a git revision or a local fork. This is the last resort: it changes your whole workspace's resolution, breaks `--offline` builds, and adds a supply-chain question.

```toml
[patch.crates-io]
openssl = { git = "https://github.com/…", rev = "…" }   # really, avoid this
```

Never `[patch]` to "fix" a duplicate version that a plain `cargo update -p foo --precise 1.7.2` would fix.

## 13. Anti-patterns

- **The one-function dependency.** `is-odd`, `hex` for one `format!`, `percent-encoding` for one literal. Either it is already in the graph (§4 — then it is free) or you should inline twenty lines.
- **`features = ["full"]`.** A global switch that defeats minimalism for every dependent.
- **A second major version, smuggled in.** `chrono 0.5` while the tree is on `0.4`. Your types will not match anyone else's. `cargo tree -d` catches it; run it after every dependency change.
- **Version skew inside the workspace.** `crates/a` on `serde 1.0.190`, `crates/b` on `1.0.210`. Symptoms: duplicated compile time, confusing feature sets, occasional type mismatch. Fix with `[workspace.dependencies]`.
- **Relying on an undeclared crate.** It does not work; and "it compiled once" is not evidence. The legitimate forms are: declare it, or use a re-export.
- **`[patch]` as a first response.**
- **A `utils` crate with one function** that everything depends on and that depends on nothing.
- **Pinning exact patches in a workspace manifest.** `=1.7.2` blocks unification and forces recompiles; use `"1"`.
- **Adding a dependency to avoid writing a `match`.** A new dep for a 15-line enum dispatch is a bad trade: compile time, review surface, and a new breaking-release clock.
- **Forgetting to re-export a type that appears in your API.** Now every consumer must add your dependency to name your type.
- **Ignoring `dev-dependencies` in version unification.** Ten members each with their own `proptest = "1.4"` is ten copies in the test graph.
- **Cutting a security crate for dependency count.** Not a win. Say so if asked.

## 14. Review checklist

Before you present a dependency change, check:

- [ ] Did I run `cargo tree -d --workspace` before and after, and is the duplicate count unchanged or lower?
- [ ] Is every new dependency already in the graph (promotion), or genuinely new? If new, why is it worth it?
- [ ] Is the declared range a major version (`"1"`), not an exact pin?
- [ ] Does the change appear in `cargo build --timings` as a new compile unit, or not?
- [ ] Did I enable `default-features = false` where possible, and pick the minimal feature set?
- [ ] Is the new dep in `[workspace.dependencies]` (not just the member), so it cannot skew later?
- [ ] If I added a `pub` API type from that dependency, did I re-export it?
- [ ] Is the version consistent with the workspace's MSRV — and did I say so if it forces a bump?
- [ ] Did `cargo deny check bans advisories` pass?
- [ ] Does the `Cargo.toml` diff explain *why* each line is there?

## 15. Command cheat sheet

| Question | Command |
| --- | --- |
| Who pulls this in, and at what version? | `cargo tree -i <crate> --edges normal` |
| Which versions are duplicated? | `cargo tree --workspace -d` |
| Which member enables which feature? | `cargo tree -e features -i <crate> --workspace` |
| What does this target actually build? | `cargo tree --target <triple>` |
| What is my direct surface? | `cargo tree --workspace --depth 1` |
| Full graph including dev-deps | `cargo tree -e all` |
| Per-crate compile time | `cargo build --release --timings` |
| Binary size by crate | `cargo bloat --release --crates -n 30` |
| Monomorphisation bloat | `cargo llvm-lines --release` |
| Unused dependencies | `cargo machete` / `cargo +nightly udeps` |
| Duplicates + bans + advisories as a gate | `cargo deny check` |
| Force a specific version to unify | `cargo update -p <crate> --precise <ver>` |
| Feature-combination testing | `cargo hack --feature-powerset test` |

## 16. The one-paragraph version

The cheapest dependency is one you are already compiling: find it with `cargo tree -i`, declare it as a range (`"1"`, not a pin) so it unifies with what is resolved, and confirm with `cargo tree -d` that you did not smuggle in a second major. Make that the rule in a workspace by declaring versions once in `[workspace.dependencies]` and inheriting with `workspace = true`, so skew is impossible rather than merely discouraged; turn on `multiple-versions = "deny"` in `deny.toml` so a duplicate fails CI instead of quietly costing you compile time for a year. Strip features down to the `rt`/`macros`/`time` you need, check std before reaching for a crate (and check the MSRV before claiming std is available), keep dev-dependencies in the workspace manifest so the test graph does not duplicate either, and re-export any dependency type that appears in your public API so consumers never have to guess your version. Then, and only then, ask whether the crate belongs in the graph at all — because the best way to shrink a dependency tree is not to have added the branch in the first place.
