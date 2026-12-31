---
name: rust-patterns
description: "Apply idiomatic, battle-tested Rust design patterns — type-driven modelling, ownership, API design, error layering, concurrency, async, testing, performance and module architecture. Use when designing a new Rust API, reviewing structure, choosing between competing implementations, or when code compiles but feels un-Rusty. Complements the `rust` skill, which covers the language rules; this one covers the shape of good code."
---

# Rust Good Patterns Skill

The `rust` skill tells you what the compiler enforces. This skill tells you what experienced Rust engineers *do* when the compiler is satisfied but the design could be better.

Rust patterns are not GoF design patterns. There are no factories-for-factories here. Rust patterns are mostly about **making the type system carry your invariants**, **choosing the right ownership shape**, and **keeping public APIs honest**. Most "Rust patterns" are a direct consequence of one rule: if a state can be constructed, someone will construct it.

## How to use this skill

For each pattern below you get: the **problem** it solves, the **shape** of the solution, the **trade-off** it costs, and usually a **when not to** — because the most common Rust failure mode in generated code is over-application. The second most common is reaching for a dynamic-language idiom (clone-to-satisfy, stringly-typed, mutex-everywhere) and calling it a pattern.

Before proposing a pattern, check:

1. Does a simpler shape already satisfy the requirement? (Often yes.)
2. Is the pattern's cost — in generics, in boilerplate, in API surface — worth it at this scale?
3. Would a reviewer of this specific crate expect this, or be surprised by it?

---

## 1. Type-driven invariants

### 1.1 Newtype

**Problem:** `HashMap<UserId, Vec<OrderId>>` compiles fine when you accidentally pass an `OrderId` where a `UserId` is expected. Both are `u64`. The bug is invisible until production.

**Solution:** a one-field tuple struct. Zero runtime cost, full type safety.

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]
pub struct UserId(pub u64);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct OrderId(pub u64);

// Now this is a compile error:
// let m: HashMap<UserId, ()> = HashMap::new();
// m.insert(OrderId(1), ());
```

**Add meaning, not just distinctness.** A newtype earns its place when it also enforces a rule:

```rust
pub struct Email(String);

impl Email {
    pub fn parse(raw: impl AsRef<str>) -> Result<Self, InvalidEmail> {
        let s = raw.as_ref().trim();
        // …validation…
        Ok(Email(s.to_owned()))
    }
    pub fn as_str(&self) -> &str { &self.0 }
}
```

**Trade-off:** conversion noise at boundaries. Mitigate by keeping the inner field private and providing `From`/`as_str`/`into_inner` only where genuinely needed. Don't add `Deref<Target = u64>` — that re-opens the exact hole you closed.

**When not to:** local variables inside one function, or one-off private structs where the type never crosses a boundary. Don't newtype a `usize` you're only using once.

### 1.2 Typestate (phantom-state builder)

**Problem:** a connection that can be `send()` before `connect()` is a runtime error waiting to happen.

**Solution:** encode the lifecycle in a generic parameter. Illegal transitions become compile errors.

```rust
use std::marker::PhantomData;

pub struct Unconnected;
pub struct Connected;

pub struct Client<State = Unconnected> {
    addr: String,
    stream: Option<TcpStream>,
    _state: PhantomData<State>,
}

impl Client<Unconnected> {
    pub fn new(addr: impl Into<String>) -> Self {
        Client { addr: addr.into(), stream: None, _state: PhantomData }
    }
    pub fn connect(self) -> std::io::Result<Client<Connected>> {
        let stream = TcpStream::connect(&self.addr)?;
        Ok(Client { addr: self.addr, stream: Some(stream), _state: PhantomData })
    }
}

impl Client<Connected> {
    pub fn send(&mut self, data: &[u8]) -> std::io::Result<()> {
        self.stream.as_mut().expect("Connected state guarantees a stream").write_all(data)
    }
}
```

The `expect` is safe *because the type guarantees it* — that is the whole point, and you should say so in the comment.

**Trade-off:** generic parameters leak into the public API, docs get longer, and `Client<Unconnected>` vs `Client<Connected>` can't be stored in one `Vec` without an enum. Consider a runtime enum first if the caller genuinely needs to hold both states.

**When not to:** when state transitions are driven by user input at runtime (file downloads at 40%), i.e. truly dynamic. Use an enum state machine (1.4) instead.

### 1.3 Enum state machine

**Problem:** a struct with `status: Status` plus five `Option` fields, where only some combinations are valid.

**Solution:** one enum, one variant per legal state, each variant carrying exactly the data valid in that state.

```rust
pub enum Job {
    Queued { id: JobId, payload: Payload },
    Running { id: JobId, payload: Payload, started: Instant },
    Failed { id: JobId, error: JobError, attempts: u32 },
    Done { id: JobId, output: Vec<u8> },
}

impl Job {
    pub fn id(&self) -> JobId { /* match all variants */ }
}
```

The compiler now forces you to handle every state, and impossible states (a `Failed` job with a `started: Instant` and no error) cannot be built.

**Trade-off:** shared fields have to be matched out; consider a small `JobMeta` struct held by variant if the duplication gets silly.

### 1.4 Sealed traits

**Problem:** you want to expose a trait for generic bounds, but you don't want downstream crates implementing it — because you'll add methods later, or because the trait's meaning depends on your invariants.

**Solution:** a private supertrait in a private module.

```rust
pub trait Codec: private::Sealed {
    fn encode(&self, out: &mut Vec<u8>);
}

mod private {
    pub trait Sealed {}
    impl Sealed for super::Json {}
    impl Sealed for super::Cbor {}
}
```

**Trade-off:** downstream users cannot extension-implement, by design. Document it as a stability guarantee, not an accidental lock.

### 1.5 Non-empty and bounded newtypes

**Problem:** a `Vec<T>` that must never be empty, or a `f64` that must be in `[0.0, 1.0]`.

**Solution:** a newtype with a private constructor and a validated `try_new`. Where the invariant is about *totality*, wrap the container:

```rust
pub struct NonEmpty<T>(Vec<T>);

impl<T> NonEmpty<T> {
    pub fn try_new(items: Vec<T>) -> Option<Self> {
        (!items.is_empty()).then(Some(NonEmpty(items)))
    }
    pub fn first(&self) -> &T { &self.0[0] }   // no unwrap needed — invariant
    pub fn iter(&self) -> impl Iterator<Item = &T> { self.0.iter() }
}
```

**Note:** `first()` indexing without a bounds check is legitimate here *because* the constructor is the only way in and it validates. That's the pattern's payoff: the invariant lives in one place instead of every call site.

### 1.6 Const generics instead of runtime length checks

**Problem:** a fixed-size header or checksum that's always 32 bytes, currently `Vec<u8>` validated everywhere.

**Solution:** `struct Digest([u8; 32])`, or `fn hash<const N: usize>(data: &[u8], out: &mut [u8; N])`. Compile-time lengths, no heap allocation, no validation.

**Trade-off:** const generics can make signatures noisy and inference awkward. Use only where the size is a genuine part of the type's meaning.

---

## 2. Ownership patterns

### 2.1 Borrow in, own out

**Problem:** the default instinct to make everything `String` and `Vec<T>` forces callers to allocate.

**Solution:** the canonical signature shape.

- **Parameters:** borrow — `&str`, `&[T]`, `&Path`, or `impl AsRef<str>` when you want to accept `String` and `&str` alike.
- **Return values:** own — `String`, `Vec<T>`, a struct.

```rust
// Good: callers with &str pay nothing; callers with String can pass by ref.
pub fn slugify(title: &str) -> String { /* … */ }
```

**Rule of thumb:** if a function never stores the input, it should not take ownership of it. If it stores it, take ownership (or `Arc`).

### 2.2 `Cow` at the uncertain boundary

**Problem:** a function sometimes needs to modify the input and sometimes doesn't. `fn fix(s: &str) -> String` always allocates; `fn fix(s: &str) -> &str` can't allocate.

**Solution:** `Cow<'a, str>` (or `Cow<'a, [T]>`) — borrows when it can, owns when it must.

```rust
pub fn normalise_path(input: &str) -> Cow<'_, str> {
    if input.contains('\\') {
        Cow::Owned(input.replace('\\', "/"))
    } else {
        Cow::Borrowed(input)
    }
}
```

**Trade-off:** `Cow` is contagious in signatures and slightly noisier to read. Worth it in hot paths; overkill in a config parser that runs once.

### 2.3 `mem::take` / `mem::replace` for the "empty it out" move

**Problem:** you need to move a field out of a `&mut self` method, but the borrow checker won't let you because the struct must remain valid (and `Drop` may run).

**Solution:** swap in a cheap default, leaving a valid value behind.

```rust
impl Buffer {
    pub fn flush(&mut self) -> Vec<u8> {
        std::mem::take(&mut self.pending)   // Vec::default() is free
    }
}
```

**This is not a hack.** It is the standard, safe way to do it. Reach for it *after* checking whether the borrow actually ends before the mutation — often a `let x = self.field.clone()` is unnecessary because the compiler only complained about a scope you can shorten.

### 2.4 Split borrows with a helper struct

**Problem:** `&mut self.a` and `&mut self.b` in the same call — the compiler sees one `&mut self` and refuses.

**Solution:** destructure first, then the two borrows are disjoint.

```rust
struct Store { index: HashMap<Key, Val>, dirty: HashSet<Key> }

impl Store {
    fn insert(&mut self, k: Key, v: Val) {
        let Store { index, dirty } = self;   // disjoint &mut borrows
        index.insert(k, v);
        dirty.insert(k);
    }
}
```

### 2.5 RAII guards

**Problem:** cleanup that must happen on every path, including early returns and panics.

**Solution:** a type whose `Drop` does the cleanup. This is Rust's strongest pattern — the one the borrow checker exists to make safe.

```rust
pub struct TempFile { path: PathBuf, armed: bool }

impl TempFile {
    pub fn create(dir: &Path) -> std::io::Result<Self> { /* … */ }
    pub fn disarm(&mut self) { self.armed = false; }   // caller takes ownership of cleanup
}

impl Drop for TempFile {
    fn drop(&mut self) {
        if self.armed { let _ = std::fs::remove_file(&self.path); }
    }
}
```

**Caveat — `Drop` runs on `std::mem::forget` and in some FFI paths it won't run at all.** Don't rely on `Drop` for durability (flushing to disk), for correctness in `unsafe` code, or for anything that must survive `process::exit`. An explicit `finalize()`/`close()` method that returns `Result` is the right shape when cleanup can fail — `Drop` cannot report errors.

### 2.6 `Arc<str>` instead of `Arc<String>`

**Problem:** sharing a read-only string across many tasks or map keys.

**Solution:** `Arc<str>` — one allocation for the refcount, one for the bytes, and no double indirection. `Arc<String>` costs an extra pointer chase.

```rust
let name: Arc<str> = "metrics".into();                // or Arc::from(String::from("metrics"))
let clone = Arc::clone(&name);
```

Same for `Arc<[T]>` over `Arc<Vec<T>>`. Use `Arc` only when you're actually sharing; otherwise plain `String` is cheaper.

### 2.7 Intern / arena for repeated allocations

**Problem:** a parse tree with thousands of identical identifiers, or a graph that's hard to express with `Box`.

**Solution:** a bump arena (`bumpalo`) for a batch of allocations freed together, or an interner (`lasso`, `internment`) when many `Arc<str>` are duplicates. For graphs, index-based arenas (`NodeId(usize)` into a `Vec`) beat `Rc<RefCell<…>>` — no cycles, no reference counting, trivially serialisable.

**Trade-off:** lifetimes or indices instead of pointers; code becomes less local, more index-oriented. Only worth it when profiling says so, or when a graph genuinely exists.

---

## 3. API design patterns

### 3.1 The "accept anything reasonable" signature

```rust
pub fn read_config(path: impl AsRef<Path>) -> Result<Config, ConfigError>
pub fn write_all(&mut self, data: impl Into<Vec<u8>>) -> io::Result<()>   // or &[u8]
pub fn open() -> impl Iterator<Item = &Record>
```

`impl Trait` in argument position removes the type parameter from the turbofish surface and improves docs. Use it for **inputs**; use concrete types or named generics for **outputs** when the type matters.

### 3.2 Return concrete types from public APIs

**Problem:** `-> impl Iterator<Item = &T>` is nice internally, but it hides the type from docs, prevents naming it, and locks you into never returning a different iterator.

**Solution by situation:**
- **Private / single-crate:** `impl Iterator` is great — reduces noise.
- **Public, frequently composed:** name it (`pub struct Iter<'a> { … }`) or use a concrete collection.
- **Public, ergonomics matter:** `impl Iterator` is fine as long as you accept the semver lock-in.

Don't return `-> Box<dyn Iterator<…>>` unless you genuinely need runtime polymorphism. The box costs a virtual call per `.next()` in hot loops.

### 3.3 Extension traits for foreign types

**Problem:** you want `"hello".shout()` on `&str`, or a helper on `Result` from another crate — but you can't add inherent methods.

**Solution:** a trait, implemented for the foreign type, named after the capability.

```rust
pub trait StrExt {
    fn shout(&self) -> String;
}

impl StrExt for str {
    fn shout(&self) -> String { self.to_uppercase() + "!" }
}
```

**Health warning:** extension traits pollute a caller's method namespace and can collide with other crates' traits. Keep them few, name them for what they add (`SerdeExt`, `StreamExt`), and consider putting them in a prelude module so the import is one line.

### 3.4 Builder pattern — the two flavours

**Flavour A — `&mut self` builder (common, cheap):**

```rust
#[derive(Default)]
pub struct RequestBuilder { timeout: Option<Duration>, retries: u32, url: Option<Url> }

impl RequestBuilder {
    pub fn timeout(mut self, d: Duration) -> Self { self.timeout = Some(d); self }
    pub fn retries(mut self, n: u32) -> Self { self.retries = n; self }
    pub fn build(self) -> Result<Request, BuildError> {
        let url = self.url.ok_or(BuildError::MissingUrl)?;
        Ok(Request { url, timeout: self.timeout.unwrap_or(Duration::from_secs(30)), retries: self.retries })
    }
}
```

Key points: **consuming `self`** so it chains and can't be reused after `build`; **`Options` internally**, validated once in `build`; **`Default`** so `..Default::default()` works for configs.

**Flavour B — typestate builder** when certain fields are *required* and you want the compiler to enforce it. Only for APIs where the mistake is easy and costly. It doubles the type count; most builders don't need it.

**When not to build a builder:** a struct with three fields or a function with four arguments. `Config { a, b, c }` with struct-update syntax is clearer. Builders exist for required-vs-optional complexity and future-proofing.

### 3.5 `#[non_exhaustive]` on public enums and structs

**Problem:** adding a variant or field to a public enum/struct is a breaking change.

**Solution:** `#[non_exhaustive]`. Callers must add a `_ =>` arm; you keep the freedom to extend.

```rust
#[non_exhaustive]
pub enum Error { Io(io::Error), Parse(ParseError) }
```

**Trade-off:** callers lose exhaustive matching, which is a real ergonomic loss. Use it on error enums and config structs that will grow; don't use it on small, closed sets like `enum Colour { Red, Green, Blue }`.

### 3.6 Conversion ladder: `From` / `TryFrom` / `Into`

Implement `From` when the conversion is **infallible and lossless**. Implement `TryFrom` when it can fail. Never implement `Into` directly (you get it free). Use `#[from]` on `thiserror` error variants so `?` works without `map_err`.

```rust
impl From<io::Error> for ConfigError { … }       // lossless wrap
impl TryFrom<&str> for Port { type Error = InvalidPort; … }
```

### 3.7 "Parse, don't validate"

**Problem:** a function accepts `&str`, checks it's a well-formed date, then passes the *string* on — so every downstream consumer re-validates, or forgets to.

**Solution:** one parse at the boundary produces a type that cannot be wrong again.

```rust
// Bad:  fn schedule(day: &str) -> Result<…> { /* validates each call */ }
// Good: fn schedule(day: Weekday) -> Result<…> { /* Weekday only exists if valid */ }
```

Every `try_new`, `parse`, `from_str` you write is a chance to move validation from "every call" to "once, at construction". When you see repeated `if x.is_empty()` checks in several functions, the type is missing.

### 3.8 `Default` + config struct with `..Default::default()`

```rust
#[derive(Debug, Clone)]
pub struct Config { pub timeout: Duration, pub retries: u32, pub verbose: bool }

impl Default for Config {
    fn default() -> Self {
        Config { timeout: Duration::from_secs(30), retries: 3, verbose: false }
    }
}

let cfg = Config { verbose: true, ..Config::default() };
```

Callers override only what they care about, and new fields default sensibly instead of breaking every call site.

### 3.9 Prelude module

**Problem:** callers of your crate need eight `use` lines before they can start.

**Solution:** a `prelude` module re-exporting the common types and traits.

```rust
pub mod prelude {
    pub use crate::client::Client;
    pub use crate::error::{Error, Result};
    pub use crate::ext::ClientExt;
}
```

Keep preludes small — if it's more than ~15 items you're hiding a design problem. Re-export only what a typical caller needs on line one.

---

## 4. Error patterns

### 4.1 Typed errors in libraries, opaque errors in binaries

**Library:** `thiserror` enum, one variant per failure mode a caller might want to handle, with `#[source]` preserving the cause chain.

```rust
#[derive(Debug, thiserror::Error)]
pub enum StoreError {
    #[error("failed to open store at {path}")]
    Open { path: PathBuf, #[source] source: io::Error },
    #[error("key {0:?} not found")]
    NotFound(String),
    #[error("corrupt entry at offset {offset}")]
    Corrupt { offset: u64 },
}
```

**Binary/service:** `anyhow::Result` with `.context()`, because nobody above you is matching on the error.

```rust
fn run() -> anyhow::Result<()> {
    let cfg = Config::load(&path)
        .with_context(|| format!("loading config from {}", path.display()))?;
    Ok(())
}
```

Rule: **typed at the boundary of your crate, opaque at the boundary of your process.**

### 4.2 Error layering at module boundaries

**Problem:** an internal `sqlx::Error` leaks into your public API, freezing you to the database driver forever.

**Solution:** each layer has its own error type. The outer layer converts inner errors into its own variants, keeping the inner ones as `#[source]`. `?` does the conversion via `#[from]`.

```
sqlx::Error -> RepoError -> StoreError -> AppError(anyhow) -> process exit code
```

Never expose a dependency's error type in your public API unless the dependency is part of your public contract (e.g. a `serde_json::Error` from a `to_json` function is arguably fine).

### 4.3 `#[non_exhaustive]` error enums

An error enum is the most likely thing in your crate to grow. Mark it `#[non_exhaustive]` so adding a variant isn't a semver break. Callers use `match` plus `_`, or `e.to_string()`.

### 4.4 `Result` type alias per crate

```rust
pub type Result<T, E = StoreError> = std::result::Result<T, E>;
```

Shortens signatures everywhere and keeps a single knob. Re-export it so callers can name it.

### 4.5 Never `map_err(|e| MyError::Io(e.to_string()))`

Converting an error to a `String` destroys the source chain; `.source()` returns `None`, and nobody can programmatically inspect the cause. Preserve it structurally with `#[source]`, or `.context()` in `anyhow`.

---

## 5. Concurrency patterns

### 5.1 Message passing before shared state

**Default answer:** channels. `std::sync::mpsc` (or `crossbeam-channel` for multi-consumer) when you need the value moved; `tokio::sync::mpsc` in async code. A channel turns a data race into a queue with an owner.

```rust
enum Command { Inc, Get(oneshot::Sender<u64>) }

let (tx, mut rx) = tokio::sync::mpsc::channel(64);
let handle = tokio::spawn(async move {
    let mut count = 0u64;
    while let Some(cmd) = rx.recv().await {
        match cmd {
            Command::Inc => count += 1,
            Command::Get(reply) => { let _ = reply.send(count); }
        }
    }
});
```

**Why not `Arc<Mutex<u64>>`:** the mutex version works, but the channel version has one owner for the data, no lock contention, and the thread can serialise multiple operations atomically. Reach for `Arc<Mutex<T>>` when you need *fine-grained, short, shared* access — e.g. a cache read in a hot path.

### 5.2 The actor pattern (channels + a task per entity)

**Problem:** many concurrent clients need to share state per-connection, and the state is complex.

**Solution:** one task owns the state; everyone else talks to it over channels. The `Command` enum above is the whole pattern. This is what `tokio`'s own primitives are built from and what most Rust services settle into.

**Trade-off:** a task per entity costs memory (~2KB stacks are cheap, but thousands of them add up). Use a bounded channel so slow actors create backpressure instead of unbounded queues.

### 5.3 Bounded channels for backpressure

An unbounded channel is a memory leak with extra steps — if the consumer is slower than the producer, memory grows until the OOM killer arrives. Default to `channel(N)` with a sane `N` and handle `send().await` blocking.

### 5.4 `JoinSet` for bounded concurrency in async

```rust
use tokio::task::JoinSet;

let mut set = JoinSet::new();
for url in urls {
    if set.len() >= 16 { set.join_next().await; }   // bound in-flight work
    set.spawn(fetch(url));
}
while let Some(res) = set.join_next().await {
    handle(res?)?;
}
```

Alternative for streaming: `futures::stream::iter(urls).map(fetch).buffer_unordered(16)`. Both cap in-flight tasks; pick based on whether you need `JoinError` handling or a stream.

### 5.5 Scoped threads for borrowing work

```rust
let (tx, rx) = std::sync::mpsc::channel();
std::thread::scope(|s| {
    for chunk in data.chunks(100) {
        s.spawn(|| tx.send(process(chunk)));
    }
});
```

`std::thread::scope` lets threads borrow non-`'static` data — you no longer need `Arc` just to satisfy spawn. Use `rayon` when it's data-parallel compute; use scoped threads when it's hand-managed.

### 5.6 `OnceLock` for lazy init

```rust
static CONFIG: OnceLock<Config> = OnceLock::new();

pub fn config() -> &'static Config {
    CONFIG.get_or_init(|| Config::load().expect("config must be valid"))
}
```

Replaces `lazy_static`/`once_cell`. `LazyLock` for a single expression, `OnceLock` when you need `set()` or fallible init.

### 5.7 Don't guard with a mutex when the compiler will do it

`AtomicBool`, `AtomicU64` for counters and flags are faster than a mutex and often *clearer* about intent. Use atomics for "the flag nobody needs to read under a lock", mutexes for compound invariants (two fields that must stay consistent).

### 5.8 Deadlock rules of thumb

- Never hold a lock across an `.await` (use `tokio::sync::Mutex` if you truly must, and explain why).
- One lock at a time where possible; if two, impose a global order and document it.
- Prefer `parking_lot::Mutex` when you're holding it for very short sections — it's faster and has no poisoning.
- A `RwLock` is only a win when reads heavily outnumber writes *and* the read section is long enough to matter; otherwise `Mutex` is simpler and often faster.

---

## 6. Async patterns

### 6.1 `spawn_blocking` at the sync boundary

Any `std::fs`, `std::net`, hashing, compression, or `regex` on a large input belongs behind `tokio::task::spawn_blocking`. The runtime's worker threads must never block.

```rust
let sum = tokio::task::spawn_blocking(move || {
    std::fs::read(&path)?.iter().map(|&b| b as u64).sum::<u64>()
}).await??;
```

`tokio::fs` is just `spawn_blocking` under the hood — it's fine, but if you're doing a *batch* of file ops, doing it in one `spawn_blocking` is cheaper than a thousand wrappers.

### 6.2 Timeouts around every external call

```rust
let res = tokio::time::timeout(Duration::from_secs(5), client.get(url)).await
    .map_err(|_| Error::Timeout)??;
```

A default timeout at the client layer (via `reqwest::ClientBuilder::timeout`) is better than per-call when you can. Either way, "no timeout" is a bug.

### 6.3 Retry with backoff — and jitter

Pattern: try → on retryable error, sleep `base * 2^attempt` with random jitter, capped at a max, bounded attempts. Retry *only* on transient errors (timeouts, 5xx, connection resets) and never on 4xx or `Result` values that indicate a logic error. `backon` or `tokio-retry` do this; hand-rolled is also fine if it's one place.

### 6.4 Cancellation via `CancellationToken`

```rust
let token = CancellationToken::new();
tokio::select! {
    _ = token.cancelled() => { /* graceful shutdown */ }
    res = server.serve() => { res?; }
}
```

`tokio_util::sync::CancellationToken` propagates to children with `.child_token()`. Use it for graceful shutdown instead of an `AtomicBool` polled in a loop — it's cancel-safe and wakes tasks instead of making them spin.

### 6.5 `select!` — biased, and know what it cancels

`tokio::select!` **cancels the losing branch**. That means the branch's future is dropped mid-await. Only put *cancel-safe* futures in a `select!` (a `read_line` that has already consumed bytes is not cancel-safe; sending on a channel is). When order matters, use `biased;` with the shutdown branch first.

### 6.6 Don't hold a `std::sync::MutexGuard` across `.await`

If you must, switch to `tokio::sync::Mutex` — but the deeper fix is usually to make the critical section synchronous and short: lock, clone/transform, unlock, then await.

### 6.7 Structured concurrency

Don't `tokio::spawn` and drop the handle unless the task is genuinely fire-and-forget and its failure is not interesting. `JoinHandle` errors (panics) are swallowed otherwise. If you do detach, name the task with `.instrument(tracing::info_span!(...))` and log its failure.

---

## 7. Testing patterns

### 7.1 Table-driven with `rstest`

```rust
#[rstest]
#[case("", None)]
#[case("abc", Some("abc"))]
#[case("  abc  ", Some("abc"))]
fn slugify_accepts(#[case] input: &str, #[case] expected: Option<&str>) {
    assert_eq!(slugify(input).as_deref(), expected);
}
```

Beats six near-identical `#[test]` functions and makes the failure message name the case.

### 7.2 Property tests for parsers and invariants

```rust
proptest! {
    #[test]
    fn roundtrip(records in prop::collection::vec(any::<Record>(), 0..100)) {
        let encoded = encode(&records);
        let decoded = decode(&encoded).unwrap();
        prop_assert_eq!(records, decoded);
    }
}
```

Use `proptest` for anything with an encode/decode pair, a parser, or a normalisation. If you write the inverse function in the test, you're halfway to a bug-finding property test.

### 7.3 Snapshot tests with `insta`

For CLI output, rendered markdown, and structured debug dumps: `assert_snapshot!(output)` writes a `.snap` file you review with `cargo insta review`. Every intentional change is a reviewed diff, not a silent pass.

### 7.4 Test fixture builders

A `fixture()` function (or a `TestUser::builder()`) that returns a known-good value, so tests only specify the field they're actually exercising:

```rust
#[test]
fn rejects_expired_token() {
    let token = token().with_expiry(Instant::now() - 1.minute()).build();
    assert!(verify(&token).is_err());
}
```

Without this, tests fill up with irrelevant setup and become impossible to read.

### 7.5 Stop the clock, don't sleep

```rust
#[tokio::test(start_paused = true)]
async fn retries_within_budget() {
    // time only advances when the runtime has nothing else to do
}
```

Otherwise a 5-second timeout test takes 5 seconds forever.

### 7.6 Mock via a trait, not a `mockall` spray

Define a small trait at the boundary (typically a repository/client), implement a fake by hand. `mockall` is fine when the interface is wide, but hand-written fakes are usually more readable and don't fight the borrow checker.

### 7.7 Compile-fail tests where the type is the point

If the whole reason for a newtype or typestate is "this should not compile", `trybuild` tests that assertion:

```rust
#[test]
fn cannot_send_before_connect() {
    let t = trybuild::TestCases::new();
    t.compile_fail("tests/ui/send_before_connect.rs");
}
```

The test suite now proves the invariant, not just the happy path.

---

## 8. Performance patterns

### 8.1 Preallocate with `with_capacity`

```rust
let mut out = Vec::with_capacity(items.len());
```

The single most common easy win. Know the count when you have it; don't guess a huge capacity (over-allocating is worse than the reallocation it saves).

### 8.2 Reuse buffers across a loop

```rust
let mut buf = String::with_capacity(4096);
for item in items {
    buf.clear();                 // keeps the allocation
    write!(&mut buf, "{item}").unwrap();
    process(&buf);
}
```

Clear-and-refill beats `format!` in a loop every time. `io::Write::write!` directly into the buffer avoids the intermediate `String` entirely.

### 8.3 Iterate, don't index, and give the iterator a hint

```rust
let sum: u64 = data.iter().map(|x| x as u64).sum();      // fastest, and clearer
let sum: u64 = data[..n].iter().map(|x| *x as u64).sum();
```

Iterator chains compile to the same tight loop as hand-written indexing, with no bounds check per access when the bounds are provable. Reach for an index only when you need the index for something else, or the loop is complex enough that the iterator is harder to read.

### 8.4 `SmallVec` for short-lived collections

```rust
use smallvec::SmallVec;
let mut ids: SmallVec<[u64; 8]> = SmallVec::new();   // no heap alloc until the 9th item
```

Worth it when a collection is *usually* short and *sometimes* long, in a hot path. Not worth it for a config parsed once.

### 8.5 Avoid `format!` in hot paths

`format!` allocates, and `format_args!` can't return a `String`. Prefer `write!(&mut buf, …)`, or `format_args!` passed to a formatting sink, or build output with `extend_from_slice` + `itoa`. Also: `println!` locks stdout each call — batch with `writeln!(io::stdout().lock(), …)` inside a loop.

### 8.6 Struct of arrays vs. array of structs

If a hot loop touches 3 of 12 fields of a struct, "array of structs" wastes cache lines. A `struct of Vec<T>` for those fields is a legitimate optimisation — but only after profiling shows cache misses. Below ~1000 elements, it rarely matters.

### 8.7 `#[inline]` where it earns its keep

Small functions in hot loops, and anything in a generic crate that a downstream binary will inline. Over-inlining bloats the binary and can *hurt* instruction cache performance. Measure, don't blanket-apply.

### 8.8 Allocations in async

Every `.await` state can be large; `Box::pin` a big future or `tokio::spawn` it if the enclosing future is huge and stored per-connection. This is a real source of "my connections each take 8KB" bugs. `cargo llvm-lines` and `-Zprint-type-sizes` will tell you.

---

## 9. Module and crate architecture

### 9.1 `lib.rs` is a facade

Every `pub use` in `lib.rs` is a thing a caller can rely on. Keep `lib.rs` to re-exports and crate docs; put implementations in named modules.

```rust
// lib.rs
mod client;
mod error;
mod config;

pub use client::Client;
pub use config::Config;
pub use error::{Error, Result};
```

### 9.2 Visibility ladder

`private` → `pub(super)` → `pub(crate)` → `pub`. Default private; widen only as needed. `pub(crate)` for internal helpers shared across modules. A `pub` item without a doc comment is a code smell for any library.

### 9.3 Workspace layout for multi-crate

```toml
[workspace]
members = ["crates/core", "crates/cli", "crates/tui"]

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

Split when a component has *independent* versioning, a heavy optional dependency, or a distinct audience (core lib vs. CLI vs. plugin). Don't split for its own sake — a workspace adds a `Cargo.toml` per crate and a build-graph indirection.

### 9.4 Feature gating

```toml
[features]
default = ["json"]
json = ["dep:serde_json"]
tls = ["dep:rustls", "dep:tokio-rustls"]
```

Features are additive and must never conflict. A feature that enables a *different* implementation of the same thing breaks the "additive" rule and is a bug — use a runtime strategy or a separate crate instead.

### 9.5 The `Error`/`Result` re-export convention

Every crate that has an error type re-exports `pub type Result<T> = ...` and `pub use Error`. Callers write `use mycrate::{Error, Result};` once and never wonder which error type a function returns.

---

## 10. Pattern selection guide

| You need… | Reach for | Avoid when… |
| --- | --- | --- |
| Distinct meaning for two identical primitives | newtype (§1.1) | values never cross a function boundary |
| Compile-time-ordered lifecycle | typestate (§1.2) | state is decided at runtime |
| A struct with mutually exclusive field combos | enum state machine (§1.3) | all combinations are valid |
| Borrow sometimes, own sometimes | `Cow` (§2.2) | the function always allocates or never does |
| Cleanup on every exit path | RAII guard (§2.5) | cleanup can fail — use an explicit `close()` |
| Sharing immutable data across threads | `Arc<str>`/`Arc<[T]>` (§2.6) | not actually sharing |
| Many optional config fields | builder or `Default` + update (§3.4, §3.8) | ≤3 fields — just construct it |
| Library errors | `thiserror` (§4.1) | you're writing an application |
| Cross-task coordination | channel/actor (§5.1, §5.2) | a single short atomic counter will do |
| Bounded parallel work | `JoinSet` / `buffer_unordered` (§5.4) | pure CPU work — use `rayon` |
| Blocking work in async | `spawn_blocking` (§6.1) | the work is already non-blocking |
| Test doubles | hand-written fake behind a trait (§7.6) | the trait has 15 methods — reconsider the seam |
| Compile-time-proven non-misuse | `trybuild` (§7.7) | the invariant is dynamic anyway |

---

## 11. Anti-pattern catalogue

These are the shapes that compile and get shipped. Recognise them by name.

- **The stringly-typed API.** Parameters are `&str`/`String` for everything that could be an enum or newtype. Every function downstream re-checks, or forgets to.
- **The clone-to-mollify.** `.clone()` added until the borrow checker stops complaining. Usually signals the wrong ownership model — clone is the symptom, not the fix.
- **The `Rc<RefCell<Vec<Arc<Mutex<T>>>>>` totem.** Reference-counted interior-mutable soup simulating a garbage collector. If you're three wrappers deep, model a graph or a channel instead.
- **The mutex-everything.** `Arc<Mutex<AppState>>` shared across every task. Correct-ish, but no backpressure, lock contention on every field, and the state has no single owner. Channels (5.1) usually beat it.
- **The `dyn Any` dodge.** Type erasure used to avoid writing an enum for the five things a value can actually be. The enum is the pattern.
- **The `unwrap` archipelago.** Library code where every fallible call is `.unwrap()` with a comment "safe because we checked earlier" — and nothing locks that earlier check in place.
- **The panicking `Drop`.** `Drop` calling `unwrap()` on something that can fail. It will panic during unwinding and abort the process.
- **The over-generic API.** `fn process<T: Codec + Send + Sync + 'static, U: Sink<Item = Vec<u8>> + Unpin>(&mut self, t: T, u: U) -> impl Future<Output = Result<U, Error>>` for a function that only ever gets one `T`. Concrete first; generic when a second implementor exists.
- **The leaky abstraction.** Returning `sqlx::Error` or `hyper::Error` from your public API. Callers are now coupled to your dependency.
- **The trait-object zoo.** Every type behind `Box<dyn Trait>` for "extensibility" with exactly one implementation. Pay the dynamic-dispatch cost when there is a second.
- **The `#[allow(dead_code)]` graveyard.** Warnings silenced instead of code deleted. Dead code is a lie to the next reader.
- **The "modern edition, ancient idioms" hybrid.** `lazy_static`, `extern crate serde;`, `#[macro_use]`, `try!` in code compiled under edition 2021. It compiles; it's still a smell.
- **The feature-flag contradiction.** `--features a,b` fails to compile because `a` and `b` are mutually exclusive. Cargo features are additive — a contradiction means the feature design is wrong.
- **The unchecked boundary.** Deserialising into a struct with `String` fields, then validating in every function that receives them. Parse once at the edge (§3.7).

---

## 12. Review checklist

Before you present a design as "good Rust", check:

- [ ] Are invariants in types, or only in comments and runtime checks?
- [ ] Are the public signatures borrowing parameters and owning returns?
- [ ] Is every `.clone()`, `Rc`, `Arc` and `unsafe` justified by a sentence?
- [ ] Is the error type per-crate, typed in the library, opaque in the binary, with sources preserved?
- [ ] Is there a single owner for every piece of shared mutable state, or is it a mutex pile?
- [ ] Does any async code block, hold a lock across `.await`, or spawn detached without reason?
- [ ] Are invalid states unrepresentable, and is that tested (ideally with `trybuild`)?
- [ ] Would a Rust reviewer call any of the anti-patterns in §11 by name?
- [ ] Is the pattern actually *earning* its generics/boilerplate at this scale?
- [ ] Does the module/visibility layout make it obvious what is public API and what is private?

---

## 13. The one-paragraph version

Design the types before the logic; make illegal states impossible to represent; borrow in, own out; parse once at the boundary and pass the type; one owner per piece of mutable state and channels over locks; errors typed in libraries and opaque in binaries, with their cause chains intact; `unsafe` small, wrapped, and commented; `Drop` for cleanup that cannot fail and explicit `close()` for the rest; spawn blocking work off the async runtime; measure before optimising; and when the borrow checker fights you, question the model, not the compiler. Every pattern above is a variation on "let the type system carry the invariant" — apply them where that's true, and resist the ones that only add ceremony.
