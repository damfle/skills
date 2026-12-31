---
name: rust-testing
description: "Write Rust tests that catch real bugs and stop at the right place. Covers test surface design (where to put the seams), unit vs integration vs doctest vs property vs snapshot, choosing assertions that fail informatively, testing async and time, test doubles without mock frameworks, fixtures and builders, what NOT to test, and the metrics for \"is this enough\". Use when adding tests to a crate, reviewing a test suite for gaps or bloat, or when tests are slow, flaky, or brittle."
---

# Rust Testing Discipline Skill

The goal of a test suite is not coverage. It is **a signal that survives refactoring and a failure message that tells you what broke**. A suite of 800 tests that mutate implementation details on every change is worse than 60 tests on the behaviours that matter, because it costs you a rewrite every time you refactor and it teaches the team to distrust red.

Rust gives you an unusually good toolkit for getting this right: the type system removes whole classes of tests you don't need to write, `#[cfg(test)]` lets tests live next to the code, `cargo test` runs doctests, and macros like `assert_matches!` mean a failure can be specific. The temptation is to compensate for a rigid language by writing *assertion-heavy* tests. Resist it — the rigidity means you need **fewer** tests, aimed better.

## When to use this skill

- Adding tests to a new crate or module.
- Reviewing a test suite: is it slow, flaky, brittle, or bloated?
- A change required editing 40 tests — that's a test-surface problem, not a test problem.
- Deciding where a test belongs (same file, `tests/`, doctest, `proptest`, `insta`, `trybuild`).
- Testing async, timeouts, retries, or time-dependent code.
- Testing a boundary (HTTP client, database, filesystem, clock, random) without a real server.
- Someone asks "is this tested enough?"

Do not use it for: "write a test for this one function" as a one-off (just do it); benchmark design (that is `rust-speed`).

## 1. The three questions before writing any test

Ask these for every test you are about to add. If you cannot answer the first, delete it.

1. **What bug would this catch?** Name the regression. "User with a trailing comma in the name gets the wrong slug" — not "testing `slugify`".
2. **What happens if the implementation changes but behaviour doesn't?** The test must survive. If renaming a private field breaks it, it is testing the wrong thing.
3. **Would this test fail on the *current* code, if the bug were present?** If you cannot imagine it going red, it is not a test, it is a decoration.

The fourth, quieter question: **is this already prevented by a type or a `#[deny]`?** If `Port::try_from(0)` returns `Err` because the type cannot hold 0, you do not need a test that "0 is invalid" at every call site. One test on the constructor is enough.

## 2. The test pyramid, Rust edition

Rust has more layers than "unit/integration/e2e". Use them for the right things.

| Layer | Lives in | Tests | Cost | Use when |
| --- | --- | --- | --- | --- |
| Type-level | `trybuild`, `compile_fail` doctests | Invariants the compiler enforces | Slowest to run, highest value | A newtype/typestate exists *for* the compile error |
| Unit | `#[cfg(test)] mod tests` in the file | Private functions, pure logic, edge cases | Instant, can reach private internals | Logic with branches; parsing; state machines |
| Doc test | `///` on public items | The documented example | Free-ish, compiled | Every public API example — they are docs *and* gates |
| Integration | `tests/*.rs` | Public API as a consumer sees it | Builds the crate once per file | End-to-end through the public surface |
| Property | `proptest` in unit or integration | Invariants across generated inputs | Medium | Codecs, parsers, normalisers, arithmetic |
| Snapshot | `insta` | Structured output, CLI text, serialised forms | Fast | Formats that are stable-but-verbose |
| Fixture | A real tempdir / temp DB / `mock` server | The real dependency, not a fake | Slow, only a handful | The wiring between your code and the real thing |

Rules of thumb:

- **Most tests are unit tests on pure logic.** That is where the branches are.
- **One or two integration tests per crate**: build it, exercise the happy path through the public API, prove the wiring.
- **Every public function with an example has a doctest.** Doctests are documentation that cannot rot.
- **Fixtures for the boundary, fakes for the middle.** A `tempfile::tempdir` for filesystem code is better than a `MockFs`; a fake `Repository` trait is better than a real database for business logic.
- **`#[ignore]` the slow ones** and run them in CI nightly, not on every `cargo test`.

## 3. Test surface design — the part that actually matters

A **test surface** is the set of things you can reach from a test. If your tests keep breaking when you refactor, the surface is wrong: it is exposing private internals, or it is too coarse to isolate anything.

### 3.1 The seam is the boundary, not the function

Design for testability the same way you design for API: put seams where *behaviour changes*, not where *code changes*.

- **Good seam:** `trait Clock { fn now(&self) -> Instant; }` — tests control time without sleeping, and the production impl is `SystemClock`.
- **Good seam:** `trait Store { fn get(&self, k: Key) -> Result<Option<Val>, StoreError>; }` — business logic tests use an in-memory impl; the real one gets its own integration test with a tempdir.
- **Bad seam:** a `#[cfg(test)]` getter on a struct that exposes its private `Vec` to "make it testable". That test now knows the implementation, and you cannot change the layout without breaking it.
- **Bad seam:** passing 12 parameters through every function so a test can inject them. A small `Config`/context struct is the seam.

### 3.2 Test behaviour at the boundary you own

Put tests one layer *above* the implementation and one layer *below* the consumer:

```
consumer → [ your module's public API ] ← tests here
                    ↓
            private internals ← tests here too, but fewer, and only for logic
```

- Integration tests use **only** the `pub` API. If you cannot test it through `pub`, either the API is wrong or the test is too granular.
- Unit tests may reach into private modules, but they should still assert outcomes, not call sequences.
- If you have to add `pub` items *only* to make something testable, that is an API smell — usually the logic belongs in a `pub(crate)` helper in a module the test can see.

### 3.3 One test file per boundary, one test per behaviour

- `tests/cli.rs` tests the CLI contract (usage, exit codes, stdio), not the internals.
- `tests/api.rs` tests the HTTP route contract (status, JSON shape, headers).
- `tests/roundtrip.rs` tests encode/decode as a pair.
- The unit tests in `src/slug.rs` test `slugify` — and nothing about HTTP.

### 3.4 The "would the compiler catch it?" filter

Before writing a test, ask whether the compiler or type system already guarantees it. If yes, do not write it — or write *one* `trybuild` test for the invariant and stop.

| Invariant | Type-level already? | Needs a test? |
| --- | --- | --- |
| `Port` cannot be 0 | Yes (private field) | One test on the constructor, no more |
| `Client<Unconnected>` cannot `.send()` | Yes (typestate) | One `trybuild` test, if you care |
| `Email` has an `@` | Yes (validated constructor) | One test for accept, one for reject |
| Two fields stay consistent | No (needs a runtime check) | Yes — property test or explicit assertions |
| Encode then decode is identity | No | Yes — property test |
| No panic on any input | No | Yes — `proptest` or fuzz |
| Error is `io::ErrorKind::NotFound` | No | Yes — one assertion on the *kind*, not the message |

### 3.5 "Parse, don't validate" pays for tests too

A function that takes `Weekday` needs no test for "what if `day` is `"funday"`?" — the type cannot hold it. Every `try_new` you add removes a class of invalid-input tests from every caller. When a test suite has 40 tests that feed invalid strings to 10 functions, the fix is usually a newtype, not more tests.

## 4. Assertions that fail informatively

A test that fails with `assertion failed: left == right` and no context costs you ten minutes. `assert_eq!(got, expected)` prints both values; use it instead of `assert!(got == expected)` whenever you can. Then go further:

**Name the value under test.** `assert_eq!(parsed.port, 8080, "port parsed from {input:?}")` — the message runs only on failure, so make it name the input.

**`assert_matches!` for enum variants** (stable since 1.89, or `assert_matches` crate earlier):

```rust
assert_matches!(result, Err(StoreError::NotFound(ref k)) if k == "missing");
```

Beats `assert!(matches!(…))`, which prints only "false".

**`Result` and `Option` assertions with context:**

```rust
let value = parse(input).expect("parse should succeed for a valid fixture");
assert_eq!(value.count, 3);
```

Not `parse(input).unwrap()` — when it fails you get `called Option::unwrap() on a None value` and no input.

**`assert_eq` over ad-hoc `assert!(a == b)`** — the macro prints both sides in a diff-style format.

**Compare the whole value once.** Five `assert_eq!` calls on five fields of a struct can be one `assert_eq!(actual, expected)` with a constructed expected value — and if a sixth field appears, the test compares it too. Snapshot macros are the extreme version of this.

**Don't compare error strings.** `assert_eq!(e.to_string(), "key not found")` breaks on every wording change. Assert on the variant, or on a machine-readable code, or use `assert_matches!`. If a user-facing message *is* the spec, snapshot it — that makes the change a reviewed diff rather than a silent break.

**Don't assert on log output** unless logging is the product. It is flaky, order-dependent, and not the behaviour.

**`#[track_caller]` on test helper functions** so the failure points at the caller's line, not the helper's. When you write a custom `assert_*`, this is not optional.

```rust
#[track_caller]
fn assert_valid_email(s: &str) { … }
```

## 5. What NOT to test

This is the section that saves the most time. Every item is a common way a suite grows without getting stronger.

- **Getters and setters.** `Config::timeout()` returning the value you set is what the language does. No test.
- **`#[derive(Debug, Clone, PartialEq)]`.** The derive is tested upstream. Unless you have a hand-written impl that does something interesting, no test.
- **Trivial delegation.** `fn len(&self) -> usize { self.items.len() }` — no test. The interesting behaviour is elsewhere.
- **Third-party library behaviour.** You don't need to test that `HashMap` finds keys. Test *your* policy, not their container.
- **Private implementation details.** If the test breaks when you reorder a struct's fields or rename a `let`, it is over-specified. Never assert on a `Debug` string of an internal type.
- **Every branch by citation count.** 100% line coverage is easy to reach with useless tests and impossible to reach meaningfully. Aim for **branch coverage of the decision logic**, not line coverage.
- **Both sides of a boolean in the same function.** If `if x { a } else { b }` is tested with `x = true`, the `false` path needs a test — not a duplicate of the `true` path with `b` asserted twice.
- **The happy path of a one-line wrapper.** One integration test covers six wrappers at once.
- **Allocator behaviour.** "Does this Vec allocate twice" — that is a benchmark, not a test.
- **Compiler-guaranteed properties.** `Send`, `Sync`, lifetime rules — the compiler already fails on those. (A single `trybuild` test is the exception, when the property is the point.)
- **A test that asserts the same thing another test asserts.** Duplicate coverage is the most common bloat. Search the suite before you add.
- **A test per `#[case]` repetition when a table does it.** Six near-identical tests become one `rstest` table with 6 cases.

**The honest heuristic:** a test earns its place if it would *fail* when the behaviour regresses and it *would not* fail when a healthy refactor happens. If it cannot satisfy both, delete it or move the assertion up a layer.

## 6. Property-based tests — the highest value per line

`proptest` generates inputs you would never think of. For anything with an inverse function, a parser, a normaliser, or an arithmetic relation, it finds bugs a hand-written suite misses.

**The round-trip.** The workhorse:

```rust
proptest! {
    #[test]
    fn encode_decode_is_identity(records in prop::collection::vec(any::<Record>(), 0..64)) {
        let bytes = encode(&records);
        prop_assert_eq!(decode(&bytes).unwrap(), records);
    }
}
```

**The invariant.** "This is always sorted", "this never panics", "this is never longer than the input":

```rust
#[test]
fn never_panics_on_arbitrary_input(data in prop::collection::vec(any::<u8>(), 0..4096)) {
    let _ = parse(&data);   // must not unwind; the assertion is "we return"
}
```

**The relation.** `f(x) == f(round(x))`, `abs(x) <= len(x)`, `min <= mean <= max` — properties with no inverse.

**Use it when:** you have an encoder/decoder, a parser, a sorting key, a numeric computation, a normalisation function, or a `set`-like structure. **Do not use it when:** the input has no interesting structure (a test of a one-bit flag), or the property is just "the same test with random data" — a table is clearer.

**Shrinking is why you use it.** proptest's shrinker reduces a failing 4000-element input to a minimal 3-element one that still fails. That is the whole value. Add `#![proptest_config(ProptestConfig::with_cases(1_000_000))]` only for nightly/slow suites; default 256 cases is a good balance.

**Register the regressions.** When proptest finds a counterexample, put it in the `proptest!` block as a plain `#[test]` with the exact input — the property stays as a generator, and the concrete case becomes a fast unit test.

**`arbitrary` + fuzzing** is the next level when the input is untrusted: `cargo fuzz`, with `libfuzzer-sys`. Worth it for parsers and decoders; overkill for a config loader.

## 7. Snapshot tests — when and when not

`insta` turns "assert this structured output is correct" into a reviewed diff.

```rust
#[test]
fn renders_help() {
    insta::assert_snapshot!(render_help());
}
```

**Use it when:** the output is long, stable, and easier to eyeball than to assert field by field — CLI `--help`, rendered Markdown, serialised JSON, error pages, parse trees.

**Do not use it when:** the output contains timestamps, random IDs, ordering that can vary, or absolute paths. Snapshot filtering (`insta::Settings::redact`) exists, but a snapshot that needed heavy scrubbing is usually a sign the assertion should be on a structured value instead.

**Do not use it as a substitute for thinking.** "Update all snapshots" on a 60-file diff hides regressions. Review every snapshot diff like code.

**Inline snapshots** (`assert_snapshot!(x, @"...")`) put the expectation in the source and read well for short outputs. Use those where they fit; use `.snap` files for longer ones.

**Commit the `.snap` files.** A snapshot that is not in version control is not a test.

## 8. Async and time

Async tests fail for one reason: the test did not control time or the scheduler.

**`#[tokio::test]`** for single-threaded, **`#[tokio::test(flavor = "multi_thread", worker_threads = 2)`** when the code under test requires real parallelism (rare; most don't).

**Paused time.** The single most important trick:

```rust
#[tokio::test(start_paused = true)]
async fn retries_three_times_then_fails() {
    // time only advances when the runtime has nothing else to do
    let err = fetch_with_retry(&server).await.unwrap_err();
    assert_matches!(err, Error::Exhausted { attempts: 3 });
}
```

`start_paused = true` makes `tokio::time::sleep` and `timeout` advance instantly. A retry test that took 7 seconds now takes 2 ms, and it is deterministic.

**Never `tokio::time::sleep` in a test to "wait for" something.** Use a channel, a `Notify`, or a `JoinHandle.await`. A sleep is a race condition with a delay.

**For background tasks:** get a handle you can await. If your code spawns internally, expose a way to wait for completion (`flush()`, a `JoinHandle`, a `Notify`) — otherwise the only test you can write is a flaky sleep.

**Channel-based synchronisation:**

```rust
let (tx, mut rx) = tokio::sync::mpsc::channel(1);
let handle = tokio::spawn(consumer(rx));
tx.send(item).await.unwrap();
drop(tx);                                  // signal the consumer to finish
handle.await.unwrap();                     // now deterministic
```

**Test doubles for time** via a `Clock` trait if the logic needs wall-clock dates, not just ordering. `Instant::now()` cannot be faked, so a `Clock` seam is the only way to test "expires in 24 hours" without waiting a day.

**Bound the test.** A test with no timeout can hang the CI. Wrap with `#[tokio::test]` plus your own `tokio::time::timeout`, or rely on the escalation harness above.

**Do not call `block_on` inside a test.** It panics inside a runtime. Use an async test.

## 9. Test doubles without a mock framework

`mockall` is fine when the interface is wide, but hand-written fakes are usually clearer and cheaper.

**Fake (stateful, in-memory):**

```rust
#[derive(Default)]
struct FakeStore {
    items: RefCell<HashMap<Key, Val>>,
    fail_next: Cell<bool>,
}

impl Store for FakeStore {
    fn get(&self, k: Key) -> Result<Option<Val>, StoreError> {
        if self.fail_next.replace(false) { return Err(StoreError::Unavailable); }
        Ok(self.items.borrow().get(&k).cloned())
    }
}
```

`RefCell` and `Cell` are the right tools here: the trait takes `&self`, and the fake wants to mutate. That is what interior mutability is for.

**Spy (records calls):** a `Vec<Call>` behind a `RefCell`, appended in each method, then `assert_eq!(spy.calls(), vec![Call::Get(1), Call::Put(1, "x")])`. Use sparingly — asserting call sequences is the most brittle kind of test. Assert *outcomes* where you can.

**Only stub what the test exercises.** A fake where every method is `unimplemented!()` is a good fake: it tells the reader which operations matter, and it panics loudly if the test unexpectedly reaches one.

**The line for `mockall`:** the trait has more than ~5 methods and you need to return different values per call. Below that, a 20-line fake is clearer, has no macro, and does not need the external crate.

**The boundary test — use the real thing.** For your own SQL, a `tempfile` SQLite database beats a fake every time: it catches the schema mismatch that a fake hides. For HTTP, `wiremock` or `httpmock` running on localhost beats a fake client for contract testing. Keep these to a handful and mark them `#[ignore]` if slow.

## 10. Fixtures and builders

Tests should read as: **arrange one interesting thing, act, assert**. Everything else is a fixture.

**A known-good default**, so each test names only what it cares about:

```rust
fn user() -> User {
    User { id: UserId(1), name: "ada".into(), email: Email::parse("ada@example.com").unwrap() }
}

#[test]
fn rejects_empty_name() {
    let mut u = user();
    u.name.clear();
    assert_matches!(validate(&u), Err(ValidationError::EmptyName));
}
```

**Builder when there are many fields:**

```rust
let cfg = Config::builder().timeout(Duration::from_millis(10)).build();
```

**`tempfile` for anything touching disk** — `tempdir()` is removed on drop and is safe under parallel test execution. Never write to a fixed path like `/tmp/test.db`: two tests on two threads will race, and they will also race in CI.

**`tempfile`'s `NamedTempFile`** when you need a path that exists as a file, and remember it is deleted when dropped — keep the binding alive.

**Test data in `tests/data/`** loaded with `include_str!` / `include_bytes!` — compiled in, no path lookup, works from any cwd. For large corpora, `std::fs::read` relative to `CARGO_MANIFEST_DIR`.

**No global mutable state.** `static mut`, `lazy_static` with a mutated `HashMap`, `env::set_var` — all of these make tests order-dependent under `cargo test`'s default parallelism. If you must, serialise with `serial_test`, and prefer a fixture passed in.

**`set_var` is `unsafe` in edition 2024** — and for good reason: it is a data race with any concurrently running thread. Use a config struct instead, or `serial_test::serial`.

## 11. Failure injection and the unhappy paths

The tests a mature suite has, and a new suite does not:

- **Every error variant is reachable.** A fake that can be told to fail (`fail_next` above) lets you test each branch with a one-line setup. An error path with no test is an error path that is broken.
- **The `?` chain.** When a function maps an error with `.context(...)`, test that the source is preserved — not `to_string()`, but `err.source().is_some()` or `assert_matches!` on the inner kind.
- **Cancellation.** Drop a future mid-flight (a `select!` with a `Pending` branch) and assert nothing is left half-written. This is the one place where "it works in the happy path" is a lie.
- **Empty and boundary sizes.** Empty slice, one element, exact capacity, capacity + 1, max value, zero. Those are the bugs; the middle is under control.
- **Concurrency at least once.** Two tasks incrementing a counter through your API, asserted at the end. It is not a stress test, it is a smoke test for a missing lock.
- **A timeout, if the function has one.** Set the timeout to 1 ms against a slow fake and assert the timeout variant, using paused time.

## 12. Organising and naming

**Name the behaviour, not the method.** `rejects_empty_name`, `retries_three_times_then_fails`, `slugifies_non_ascii_title`. A reader of `cargo test` output should be able to see what the suite guarantees.

**The pattern that reads well:** `function_under_test_should_behaviour_when_condition`, or `behaviour_when_condition`. No `test_` prefix — the module already says that.

**Flat file per module.** `src/parse.rs` + `src/parse.rs`'s `#[cfg(test)] mod tests`, not a parallel `tests/parse_tests.rs` duplicating the module tree. Integration tests in `tests/` are the opposite: one file per *boundary*, named after the boundary.

**`rstest` for tables:**

```rust
#[rstest]
#[case("", None)]
#[case("  x ", Some("x"))]
#[case("a-b", Some("a-b"))]
fn slugify_matches_expected(#[case] input: &str, #[case] expected: Option<&str>) { … }
```

One test, many cases, each case named in the failure message. This is the correct response to "I need 20 similar tests".

**`mod` inside tests for grouping** — `mod parsing { … } mod validation { … }` inside `#[cfg(test)] mod tests` — gives you `cargo test parsing` filtering for free.

**`cargo nextest run`** is `cargo test` with better parallelism and clearer output; use it in CI if available. Note that doctests need `cargo test --doc` still.

## 13. Speed and flakiness

**A test suite that takes 10 minutes will not be run.** Keep `cargo test` under a couple of minutes for a medium crate.

- **Paused time** (§8) is the biggest single win for async test suites.
- **`cargo nextest`** parallelises better and per-test-times-out.
- **Mark slow tests `#[ignore]`** with a reason: `#[ignore = "spawns a real query planner"]`. Run with `cargo test -- --ignored` in a nightly CI job.
- **Never `sleep` to wait.** Every "flaky" async test is almost always a sleep that was long enough on the developer's machine.
- **Never depend on test execution order** or shared files. `tempfile`, not fixed paths. Fresh state per test, not `static mut`.
- **`--test-threads=1`** is a band-aid for a test that shares state; fix the test instead.
- **Random data in a test is a flake with a seed.** Either fix the seed (`StdRng::seed_from_u64`) or use `proptest`, which logs the seed on failure. Never `rand::random()` in a test without recording it.

**If a test is flaky, delete it or make it deterministic — do not re-run it.** A flake in CI trains people to hit "re-run", which is how real regressions get waved through.

## 14. The "is this enough?" metrics

Coverage answers "which lines executed"; it does not answer "which behaviours are protected". Use these instead, in order:

1. **Every `pub` function with a doc example has a doctest.** Non-negotiable; it is documentation and a test in one.
2. **Every error variant is produced by at least one test** (reachability — §11).
3. **Every `if`/`match` arm in the decision logic has a case that takes it.** Branch coverage of the logic, not line coverage of the file.
4. **The round-trip property exists** for any encode/decode pair.
5. **A `trybuild` test** exists if a newtype or typestate exists *for* its compile error.
6. **The failure message is informative** — read the test output, not just the green tick.
7. **Mutation testing** (`cargo mutants`) as the tiebreaker when you need to know: it injects small bugs and checks whether a test fails. A high surviving-mutants count in a module is the honest answer to "is this tested?" — but run it on a module, not the whole workspace, because it is slow.

**Line coverage as a gate is usually a mistake**: it rewards 100%-covered getters and punishes a well-factored `match`. If you must, track *diff coverage*: new lines in a PR should be covered, existing lines should not be an obstacle.

## 15. Anti-pattern catalogue

- **The change-detector test.** Asserts the current implementation's exact shape; breaks on every refactor and catches nothing. Symptoms: assertions on `Debug` output, on field order, on private structs.
- **The mirror test.** Asserts the same thing as another test, in a different file. Duplicate coverage is the most common bloat.
- **The `assert!(matches!(…))`** with no message — the failure is "false" and you have to go read the code.
- **The `unwrap()` in a test** with no context — the failure tells you the value was None and nothing about the input.
- **`assert_eq!(err.to_string(), "…")`** — a test that breaks on every wording change, and passes on the wrong error that happens to format the same.
- **The sleep-and-hope.** `tokio::time::sleep(100ms)` then assert. Flaky in CI, slow locally.
- **The fixed path.** `/tmp/out.txt` shared by two tests, or a port `8080` that is busy. `tempfile` and `port 0` (OS-assigned).
- **The order-dependent suite.** Test B needs A's side effect. Passes alone? It is not a test.
- **Global `set_var` / `static mut`** as a fixture. Data races with the harness; `unsafe` in edition 2024; order-dependent.
- **The 200-line `#[test]`** with no helper names — you cannot see which behaviour it tests, so when it fails you cannot tell what broke.
- **One test per assertion** for a struct's five fields — five tests that break together; compare the struct once.
- **The mock-everything suite.** Every interaction recorded and asserted; nobody can refactor anything. Assert outcomes where possible, and keep mocks to the boundary.
- **`#[ignore]` with no reason**, or an `#[ignore]` that has been failing for a year. Both are dead tests.
- **The `assert!(result.is_ok())`** with no check of *what* the Ok contains. Half a test.
- **The test that never fails.** No assertion, or an assertion on a value that is always true. Delete it.
- **Testing the framework.** A test that asserts `serde` serialises a struct, or that `Vec::len` is 0 for an empty `Vec`.
- **"Update all snapshots"** on a large diff. A reviewed diff, or a hidden regression.
- **Pinning a dependency version because a test broke.** The test is wrong, or the dependency found a real bug.

## 16. Checklist before you present a test suite

- [ ] Does each test name the bug it would catch (or the behaviour it protects)?
- [ ] Would a healthy refactor break any of these? If yes, the test is on the wrong surface.
- [ ] Are private internals asserted anywhere they shouldn't be?
- [ ] Does every error variant have a test that reaches it?
- [ ] Is there a property test for every encode/decode or parse/print pair?
- [ ] Is every `sleep` replaced by a channel, `Notify`, or paused time?
- [ ] Are there duplicate tests asserting the same thing?
- [ ] Does any test depend on execution order, a shared path, or global state?
- [ ] Is the suite under a couple of minutes? Are the slow ones `#[ignore]`d with a reason?
- [ ] Do the assertions print the input and the expectation, not just `false`?
- [ ] Is a type-level invariant tested with `trybuild` rather than assumed?
- [ ] Do the doctests compile (`cargo test --doc`) and are they real examples?
- [ ] Is there anything in §5 ("What NOT to test") still in the suite?

## 17. The one-paragraph version

Write tests that name a regression, not a function; put most of them as unit tests on pure logic next to the code, one or two integration tests on the public API, and a doctest on every public example. Design the seam at the boundary you own — a `Clock` or a `Store` trait, a `tempfile` for disk, a localhost server for HTTP — and let the type system delete the tests you no longer need: if the invariant is guaranteed by the compiler, one `trybuild` test is the entire coverage you need. Assert outcomes, not call sequences, and make the failure message name the input and the expectation; `assert_eq!` prints both sides, `assert_matches!` names the variant, and a hand-written assert gets `#[track_caller]`. Reach for a property test for every encode/decode pair, a snapshot for stable long output, `rstest` for the twenty similar cases, and paused time instead of every `sleep`. Then delete the getters, the derives, the duplicate assertions, the tests of the framework, and the change detectors — because the measure of a good suite is not how many tests it has, it is how few of them you had to write to make a real bug go red, and how little of the suite you had to touch when you refactored the code underneath it.
