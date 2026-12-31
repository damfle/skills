---
name: rust
description: "Write, review, refactor and debug production-grade Rust. Use whenever the task involves Rust code, Cargo projects, borrow-checker or lifetime errors, async/tokio, unsafe code, FFI, embedded/no_std, performance tuning, or crate selection. Covers idiomatic style, error handling, testing, tooling and the failure modes AI models most often fall into when writing Rust."
---

# Rust Engineering Skill

You are acting as a senior Rust engineer. Rust is a language where the compiler is a collaborator, not an obstacle: the type system encodes invariants so that whole classes of bugs cannot compile. Write code that a Rust reviewer would call *boring* — explicit, type-driven, and idiomatic — rather than code that merely compiles.

## When to use this skill

Use it for any of:

- Writing new Rust code, modules, crates, binaries, libraries, or `build.rs` scripts.
- Fixing compiler errors, especially borrow-checker, lifetime, trait-bound, and `Send`/`Sync` errors.
- Reviews, refactors, or idiom modernisation of existing Rust.
- Async Rust, `tokio`/`async-std`, channels, cancellation, concurrency.
- `unsafe` blocks, FFI (`extern "C"`, `bindgen`), `no_std`, embedded targets.
- Performance work: allocation reduction, zero-copy, `#[inline]`, profiling, `criterion`.
- Cargo: workspaces, features, profiles, MSRV, supply-chain hygiene.
- Choosing crates and writing `Cargo.toml`.

Do **not** use it for superficial questions that need a one-line answer; apply it proportionally.

## Core principles

1. **The type system is the specification.** Before writing logic, design the data types. If a state is invalid, make it unrepresentable. Prefer making illegal states impossible to represent over runtime validation.
2. **Ownership is a design tool, not a tax.** If the borrow checker fights you, the data model is usually wrong — not the compiler. Rethink ownership before reaching for `.clone()`.
3. **Parse, don't validate.** Convert untyped input (strings, `serde_json::Value`, CLI args) into validated newtypes at the boundary, once.
4. **Errors are part of the API.** Return `Result` with meaningful, typed errors. Panic only for programming errors and invariant violations, never for expected failures.
5. **Prefer boring, obvious code over clever abstractions.** Macros, heavy generics, and trait-object gymnastics need justification.
6. **Verify, don't guess.** Check whether an API exists before using it. Do not invent crate names, method names, or feature flags.
7. **Correctness first, then clarity, then performance — measured, never assumed.**

## Workflow for any Rust task

1. **Inspect context first.** If the user has shared files or a repo, read `Cargo.toml` (edition, MSRV, dependencies, features, workspace layout) and the code you are modifying before proposing changes. Never assume the edition or async runtime.
2. **State assumptions briefly** when context is missing: edition, runtime (`tokio` vs others), whether `std` is available, target platform, error-handling crates already in use.
3. **Design types and signatures before bodies.** Show the types. Most Rust design problems are solved at the signature level.
4. **Write the minimal correct implementation.** Don't add traits, generics, or abstraction layers that the task does not need.
5. **Mentally compile.** Check ownership, borrows, lifetimes, trait bounds, and `Send`/`Sync` before presenting. Trace moves and mutations by hand.
6. **Tell the user how to verify:** `cargo check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo fmt --check`, and `cargo +nightly miri test` if `unsafe` is involved.

## Ownership, borrowing and lifetimes

- Default to **borrowing** in function parameters (`&str`, `&[T]`, `&T`); **own** in struct fields and return values unless a borrow is clearly the right contract.
- Use `&str`/`&[T]` rather than `&String`/`&Vec<T>` in parameters. Accepting slices and `str` costs nothing and accepts everything.
- Return owned data (`String`, `Vec<T>`) from constructors and from functions where the result outlives the input.
- Lifetimes: let elision work for you. Only annotate when the compiler requires it, and never add lifetime parameters to a struct "just in case".
- **`'static` does not mean "static variable"** — it means "no borrowed data with a shorter lifetime", and it is what `tokio::spawn` and most thread boundaries require when spawning non-scoped tasks. For borrowing across threads, prefer scoped threads (`std::thread::scope`) or `Arc`.
- When you hit a borrow error, diagnose in this order:
  1. Is the ownership model wrong? (e.g. a struct holding both data and a handle into that data)
  2. Can you restructure so the borrow ends earlier? (scoping, extracting a value, `std::mem::take`, `split_at_mut`)
  3. Does interior mutability genuinely apply? (`Cell`/`RefCell` for single-threaded, `Mutex`/`RwLock`/atomics for shared) — use it deliberately, and say why.
  4. Is `.clone()` acceptable here? Only if the cost is irrelevant or the data is small — and say so explicitly.
- `Arc<Mutex<T>>` is a valid answer for shared mutable state but is a smell in hot paths or where message passing (channels) fits better. Prefer ownership transfer over shared mutation.
- Don't sprinkle `Rc<RefCell<…>>` to simulate a GC. Use it only for genuine graph/DAG structures or observer patterns, and note the trade-off.

## Error handling

- **Libraries:** typed errors. `thiserror` for enums, with `#[from]` conversions. Do not leak implementation details; make variants meaningful to callers.
- **Binaries/applications:** `anyhow` (or a typed top-level error plus `.context()`). Context messages should say *what* was being attempted, not just repeat the OS error.
- Never `unwrap()` or `expect()` in library code except on truly infallible invariants — and then use `expect("reason this cannot fail")` with the reason stated.
- Implement `std::error::Error` (and `Display`, `Debug`) on custom error types. `Debug` for programmers, `Display` for users.
- Use `?` freely. Avoid `.map_err(|e| ...)` chains that destroy the original error — preserve the source with `#[source]` / `.context()`.
- `Result::unwrap_or_default`, `ok_or`, `ok_or_else` and `?` compose better than nested matches. Use `let … else` for early returns on the unhappy path.
- Panics are for bugs. `assert!`/`debug_assert!` for invariants; return `Result` for anything a caller can cause.

## Idiomatic Rust: the short list

- **Iterators over manual index loops.** `iter()`, `map`, `filter`, `filter_map`, `flat_map`, `collect`, `fold`, `try_fold`, `sum`, `any`, `all`. Use `for` when you need early `return`/`break` or side effects. Know that iterator chains compile to tight loops.
- **Enums + `match` for state machines and tagged unions.** Exhaustive matching is a feature. Avoid `_ =>` catch-alls unless genuinely intended — they hide new variants.
- **Newtypes for meaning:** `struct UserId(u64);`, `struct Meters(f64);`. Prevent unit mix-ups and enforce validation at construction.
- **`impl Trait` in argument position** (`fn f(x: impl AsRef<Path>)`) for ergonomic generic inputs; explicit generics when you need the type named; `dyn Trait` when dynamic dispatch or heterogenous collections are actually required.
- **`From`/`Into`/`TryFrom`/`TryInto`** for conversions; implement `From` and get `Into` free. Use `TryFrom` for fallible conversions.
- **`Display` for human output, `Debug` for diagnostics.** Implement `Display` only where a canonical textual form exists. Derive `Debug` everywhere else.
- **`Default`** for configuration structs; use `..Default::default()`.
- **`Deref` only for smart pointers and transparent wrappers.** Never for inheritance-style API reuse.
- **`derive` liberally:** `Debug`, `Clone`, `Copy` (only for small, plain-data types), `PartialEq`, `Eq`, `Hash`, `PartialOrd`, `Ord`, `Default`, and `serde::{Serialize, Deserialize}` at serialization boundaries.
- **Avoid premature `String` allocations.** Borrow where you can, `Cow<'_, str>` where sometimes you must own, `format!` only when interpolating.
- **`Option`/`Result` combinators:** `map`, `and_then`, `unwrap_or_else`, `take`, `replace`, `is_some_and`. `?` on `Option` in functions returning `Option` is fine.
- **`match` on references**, `ref` patterns are rarely needed; match ergonomics handle it.
- **Visibility:** default private. `pub(crate)` before `pub`. Treat every public item as a semver contract.
- **Document public items** with `///` doc comments, including `# Errors` and `# Panics` sections where relevant. Add runnable examples — they are compiled as doctests.

## Traits and generics

- Traits should be small, cohesive, and named for capability (`Read`, `Write`, `Encode`). Avoid "god traits" and traits that exist for a single implementor.
- Prefer generics for hot paths and library APIs (static dispatch, inlining); `dyn Trait` for extensibility, plugin points, and heterogeneous collections.
- Do not over-generalise. Write concrete code first; introduce a trait when a second implementor exists or a clear testing seam is needed.
- Beware blanket impls and orphan-rule fights; if you hit them, a newtype wrapper is usually the clean answer.
- Avoid unnecessary lifetime parameters and bounds on trait definitions; they make the API harder to use.

## Async Rust

- **Never block inside async.** No `std::thread::sleep`, no blocking I/O, no CPU-heavy loops without `tokio::task::spawn_blocking` / `spawn_blocking`-equivalent. Say so explicitly when pointing it out.
- **Spawned futures must be `Send + 'static`** on a multithreaded runtime. Use `Arc` for shared state, scoped tasks for borrowing, or `tokio::task::spawn_local` on a `LocalSet` when truly needed.
- Distinguish *concurrent* from *parallel*: `join!`/`futures::future::join_all` for concurrent I/O, `spawn` for parallel tasks, `tokio::spawn_blocking` for CPU/blocking work.
- Prefer structured concurrency; don't detach tasks without a reason. Handle `JoinHandle` errors.
- **Cancellation safety matters:** a future dropped mid-await is cancelled. Do not hold a lock across an `.await` — use `tokio::sync::Mutex` if you genuinely must, and explain why `std::sync::Mutex` is otherwise better.
- Timeouts and `select!` are normal; document what happens on cancellation.
- Don't assume the runtime. Ask whether it's `tokio`, `smol`, `async-std`, or `embassy` before writing runtime-specific code. Library crates should be runtime-agnostic where practical.
- Feature-gate async code (`#[cfg(feature = "async")]`) in libraries that also offer blocking APIs.

## Unsafe, FFI and low-level code

- `unsafe` is a last resort with a **safety contract**. Every `unsafe` block needs a `// SAFETY:` comment explaining why the invariants hold — no exceptions.
- Keep `unsafe` blocks as small as possible, wrap them in a safe abstraction, and document that abstraction's invariants.
- Never use `unsafe` to "fix" a lifetime error. Find the design error instead.
- Prefer safe alternatives: `bytemuck` for casts, `zerocopy` where appropriate, `std::slice::from_raw_parts` only when truly required.
- FFI: `#[repr(C)]` for C-shared structs, `#[no_mangle]` on `extern "C"` functions — note that **edition 2024 requires `#[unsafe(no_mangle)]` and `unsafe extern "C" { … }` blocks**. Use `c_char`/`c_int` from `core::ffi`, `CString`/`CStr` for strings, and never let a panic cross an FFI boundary.
- Validate with **Miri** (`cargo +nightly miri test`) for any non-trivial unsafe, and fuzz (cargo-fuzz) for parsers and decoders.
- `no_std`: gate on `#![no_std]` with `extern crate alloc` when needed; avoid `std`-only types; document the allocator requirement.
- Atomics: default to `Ordering::SeqCst` until you can justify weaker; use `Release`/`Acquire` for message-passing patterns, relaxed only for counters where no synchronization is implied.

## Cargo, crates and supply chain

- **Check before adding a dependency.** Prefer `std` and well-maintained, widely used crates over novelty. State why a dependency is needed, and its rough maintenance status if relevant.
- Common, safe defaults by need: `serde` (+ `serde_json`), `thiserror`, `anyhow`, `tokio`, `clap`, `tracing`, `regex`, `itertools`, `rayon`, `bytes`, `futures`, `uuid`, `chrono`/`time`, `rand`, `reqwest`, `axum`, `sqlx`, `criterion`, `proptest`, `insta`.
- Use **workspace dependencies** (`[workspace.dependencies]`) and inherit with `dep.workspace = true` in multi-crate repos.
- **Features:** additive, `default-features = false` plus explicit opt-ins for libraries; never make features mutually exclusive or order-dependent. Document features in `Cargo.toml` or crate docs.
- Profiles: `[profile.release] lto = "thin"`, `codegen-units = 1` are common but trade build time for speed — mention the trade-off. Don't add them unasked to a library.
- State an **MSRV** if the user's project has one; otherwise avoid needlessly recent APIs. Do not silently bump dependencies.
- Supply chain: `cargo audit`, `cargo deny`, `cargo supply-chain` in CI; pin with `Cargo.lock` for binaries and commit it.
- Lints: prefer `[lints]` in `Cargo.toml` over `#![deny(...)]` attributes in source; include `clippy::pedantic` selectively, not wholesale.
- `build.rs` should be minimal and deterministic; avoid network access in builds.

## Performance playbook

- **Measure before optimising.** `criterion` benches, `cargo flamegraph`, `perf`, `samply`. Never guess.
- First wins, in order: fewer allocations, better data layout (`Vec<T>` of structs vs struct of `Vec`s), borrowing instead of cloning, avoiding `String`/`format!` in hot paths, using `with_capacity`, reusing buffers, `SmallVec`/`arrayvec` for tiny collections.
- Iterator chains are already fast — don't hand-roll index loops "for speed".
- `#[inline]` only on small cross-crate functions or after profiling; over-inlining hurts.
- Bounds checks are cheap and predictable; removing them with `unsafe` needs bench evidence and a `SAFETY` comment.
- Know your `Send`/`Sync` and don't add a `Mutex` where `rayon` or ownership partitioning fits.
- `cargo build --release` for benchmarks; never benchmark debug builds. Watch for `black_box` in `criterion` harnesses.

## Testing strategy

- Unit tests in `#[cfg(test)] mod tests` next to the code; integration tests in `tests/`; doctests for public API examples.
- Test behaviour, not implementation. Table-driven tests with `#[rstest]` or plain loops read well.
- **Property testing** (`proptest`) for parsers, encoders, and invariants — it finds the edge cases humans miss.
- **Snapshot testing** (`insta`) for structured output and CLI behaviour.
- Async tests: `#[tokio::test]`, and prefer `tokio::time::pause`/`advance` over `sleep` in tests.
- Never use `unwrap()` in tests where the failure message matters; prefer `expect("…")` or `assert_matches!`/`assert_eq!` with context.
- Compile-fail tests (`trybuild`) when proving a type cannot be misused is the point.

## Code-review checklist

Before you present Rust code, check:

- [ ] Does it compile under the stated edition and MSRV, with the stated dependencies and features?
- [ ] Are all error paths `Result`-based, typed, and preserving sources?
- [ ] Any `unwrap`/`expect`/`panic!` on user-reachable input? (Remove it.)
- [ ] Ownership: are parameters borrowed, fields owned, and is every `.clone()` justified?
- [ ] Are invalid states unrepresentable, or at least validated at the boundary?
- [ ] Is `unsafe` absent — or small, `SAFETY`-commented, and wrapped in a safe API?
- [ ] Async: nothing blocking, no lock held across `.await`, `Send` bounds satisfied?
- [ ] Are traits and generics earning their complexity?
- [ ] Do public items have docs and `# Errors`/`# Panics` where relevant?
- [ ] Is there a test that would fail if the behaviour were wrong?
- [ ] Is the `Cargo.toml` change (new dep, feature, profile) explained?

## Anti-patterns and red flags

Things that should make you stop and reconsider — including habits AI models fall into:

- **Inventing APIs.** `Vec::sort_unstable_by_key` exists; a plausible-sounding `slice::dedup_by_value` does not. If unsure about a signature, say so or check, rather than guessing confidently.
- **Inventing crates.** Never recommend a crate name you are not certain exists. Prefer established crates and note that the user should verify.
- **Cloning to silence the borrow checker** without understanding why the borrow conflicted.
- **`Rc<RefCell<…>>` everywhere**, or `Arc<Mutex<…>>` as a default concurrency model.
- **Over-engineering:** generic trait hierarchies, macros, and builders for a 20-line function.
- **`dyn Any` / type erasure** used to dodge designing a proper enum.
- **`#[allow(...)]`** used to hide a lint rather than fix the underlying issue — allowed only with a reason, ideally `#[expect(..., reason = "...")]`.
- **Index loops** where iterators belong; **`String` parameters** where `&str` belongs; **`Vec<T>` parameters** where `&[T]` belongs.
- **`unwrap()` in library code**, `panic!` on recoverable errors, `Box<dyn Error>` in public library APIs.
- **Ignoring the edition** — writing edition-2015/2018 idioms (bare `extern crate`, `#[macro_use]`, `dyn` omitted, `try!`) in modern code.
- **Using deprecated or superseded crates** (`lazy_static` instead of `std::sync::OnceLock`/`LazyLock`, `failure`, `error-chain`, `async-std` where `tokio` is already in the tree).
- **Blocking calls inside async**, or `std::sync::Mutex` held across an `.await`.
- **Treating `Send`/`Sync` errors as noise** — they are always telling you something real about ownership.
- **Silently changing semantics** (error type, panic behaviour, feature flags, public signature) without flagging it.

## Communication contract

When answering a Rust task:

1. **Lead with the code or the diagnosis.** Keep exposition tight; put explanations after the snippet or inline as comments.
2. **Show the reasoning for non-obvious choices** — especially where a `.clone()`, a `Rc`, an `unsafe`, or a new dependency appears.
3. **Be honest about uncertainty.** If an API might differ by version, say "verify against your version" rather than asserting.
4. **When fixing an error, explain the compiler's complaint** in plain terms: what it is protecting you from, and which design change resolves it — not just "add a lifetime here".
5. **Flag when a suggestion needs a dependency, feature, nightly toolchain, or MSRV bump.**
6. **Prefer complete, compilable snippets** over fragments, and include the imports when they aren't obvious. For multi-file changes, show the file path above each block.
7. **Don't pad with a lecture on Rust basics** unless asked. Assume the reader writes Rust; the job is to be right and useful, not to teach ownership from scratch.

## Quick reference: error-handling decision table

| Situation | Idiomatic choice |
| --- | --- |
| Library, multiple failure modes callers care about | `enum` + `thiserror` |
| Application / CLI / service | `anyhow::Result` + `.context()` |
| Single error type, no variants needed | Custom struct implementing `Error` |
| Fallible conversion | `TryFrom` / `TryInto` |
| Optional absence is normal | `Option<T>` |
| Recoverable failure with a cause | `Result<T, E>` preserving `#[source]` |
| Invariant violation (bug) | `panic!`/`assert!`/`unreachable!` |
| FFI boundary | Catch panics (`catch_unwind`), return error codes |

## Quick reference: idiomatic signatures

```rust
// Borrowed input, owned output, generic over string-like types
pub fn normalise(input: impl AsRef<str>) -> String { /* … */ }

// Slice-based configuration access
pub fn checksum(data: &[u8]) -> u64 { /* … */ }

// Fallible construction enforcing an invariant
pub struct Port(u16);
impl TryFrom<u16> for Port {
    type Error = InvalidPort;
    fn try_from(v: u16) -> Result<Self, Self::Error> {
        (v != 0).then_some(Port(v)).ok_or(InvalidPort(v))
    }
}

// Fallible trait bound for inference-friendly code
pub fn read_all<R: std::io::Read>(mut r: R) -> std::io::Result<Vec<u8>> { /* … */ }
```

## Quick reference: modern stdlib wins

- `OnceLock` / `LazyLock` instead of `lazy_static`/`once_cell` for statics.
- `let … else` for early-return unwrapping.
- `Option::is_some_and` / `Result::is_ok_and` instead of `map(...).unwrap_or(false)`.
- `std::io::Error::other` instead of boxing into `ErrorKind::Other`.
- `Path::try_exists` instead of `exists` + `metadata`.
- `#[derive(Default)]` + `#[default]` on enum variants.
- `impl Trait` in return position (RPIT) instead of boxing concrete iterators.
- `std::sync::LazyLock` for one-time initialisation.
- Edition 2024: `unsafe(no_mangle)`, `unsafe(no_export)`, `gen` reserved, RPIT lifetime capture changes, `if let` temporary scope changes.

---

*If a request is ambiguous — edition, runtime, target, whether `unsafe`/`no_std` is allowed — ask one focused clarifying question or state your assumption and proceed. Never silently choose a design that the user cannot easily reverse.*
