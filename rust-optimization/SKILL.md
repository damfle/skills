---
name: rust-speed
description: "Make safe Rust fast by changing the code, not the build flags. Covers the measurement discipline (criterion, divan, perf, flamegraph, dhat), allocation elimination, data layout and cache behaviour, bounds-check elimination without unsafe, hashing and string-handling wins, buffered I/O and syscall batching, async and lock contention, monomorphisation trade-offs, and the anti-patterns that quietly cost an order of magnitude. No unsafe, no intrinsics, no -C target-cpu: every trick here is safe code you can review."
---

# Rust Speed Without Unsafe Skill

Safe Rust is not slow. It is *unpredictable* if you write it like a scripting language and *fast* if you write it like Rust. The gap between the two is usually one of five things: an allocation in a loop, a hash map with the wrong hasher, a `String` where a `&str` would do, a data layout that thrashes the cache, or a syscall per item.

This skill is about closing that gap with code you can review. **No `unsafe`, no intrinsics, no `#[target_feature]`, no compiler flags.** Where unsafe would be the traditional answer, this skill gives the safe version — usually an iterator, a slice pattern, or a `assert!` that lets the compiler drop the check.

The rule that overrides everything else: **measure, then change one thing, then measure again.** A performance change without a before/after number is a rumour.

## When to use this skill

- A profile says a function is hot, or a benchmark regressed.
- Latency or throughput targets are being missed and the compiler flags are already cranked.
- Reviewing a diff where someone added `.clone()`, `format!`, or `HashMap` in a hot path.
- Writing a parser, codec, hasher, or anything with an inner loop over bytes.
- Deciding between `Vec<T>` vs `Box<[T]>`, `String` vs `Box<str>`, `HashMap` vs `BTreeMap` vs a `Vec` scan.
- A service is CPU-bound, memory-bound, or allocator-bound under load.

Do not use it for: cold paths (config load, CLI parsing, startup), correctness-first code that runs once, or anything where the measurement is missing. Say so when the user asks to optimise something clearly cold.

## 0. The discipline

1. **Benchmark in release, with realistic data.** `cargo bench` (criterion/divan) or a release binary. Never benchmark a debug build; never benchmark with a two-element `Vec` when production has 200k.
2. **Measure end-to-end first, then narrow.** A 30% win in a function that is 2% of runtime is a 0.6% win. Use a profiler to find the 30% before doing anything clever.
3. **Change one thing at a time**, and keep the number. "Allocation reduction: 41ms → 12ms" belongs in the commit message.
4. **Watch for the three clocks:** wall time, CPU time, and allocation count. A change that improves one and worsens another is a trade, not a win — say which way it goes.
5. **Prefer the readable win.** An iterator chain that is within 3% of a hand-rolled loop and a third of the length is the right choice. Note the 3%.
6. **Never trade safety for speed here.** If the only way to hit the target is `get_unchecked`, escalate before doing it — and usually, the data structure is the real problem.

## 1. Profiling: find the hot spot before touching code

| Tool | Answers |
| --- | --- |
| `cargo flamegraph` | Where is wall time going, top-down |
| `perf record -g` / `samply` | Same, with better zoom; `perf stat` for IPC, branch misses, cache misses |
| `cargo bench` + criterion | Whether the change helped, with confidence intervals |
| `divan` | Faster criterion alternative with allocation counting |
| `dhat` / `heaptrack` | Who is allocating, how much, and on which line |
| `cargo asm` / `cargo llvm-lines` | Whether monomorphisation or codegen is the problem |
| `cargo bloat --crates` | Which crates cost bytes in release |
| `perf stat -e cache-misses,branch-misses` | Whether the bottleneck is the CPU cache or branch prediction |
| `-Z print-type-sizes` (nightly) | Enum and struct sizes — the hidden memory cost |

Reading the output:

- **High allocation count in `dhat`** → §4. Usually the biggest and safest win.
- **`perf stat` shows high cache misses** → §6 data layout, not more speed per instruction.
- **High branch-misses** → §7 predictable structure: sorting, `chunks_exact`, dispatching outside the loop.
- **`cargo llvm-lines` shows one generic function is 30% of IR** → §10 monomorphisation.
- **Flat profile across many symbols** → the algorithm is the problem, not the code.
- **A `HashMap`/`SipHash` symbol high in the profile** → §8, change the hasher.

## 2. Principle: work per byte, not per item

The fastest code does fewer things:

- **Don't allocate** what you can borrow (§4).
- **Don't copy** what you can move or reference (§3).
- **Don't grow** what you can allocate once with `with_capacity` (§4.1).
- **Don't branch** per element when you can branch once outside the loop (§7).
- **Don't dispatch** per element when the type is known (§10).
- **Don't call** per byte when a bulk operation exists — `copy_from_slice`, `extend_from_slice`, `memchr` (§8, §9).
- **Don't wake the OS** per item when you can batch — `BufWriter`, `write_vectored`, `spawn_blocking` a batch (§12).

Keep a mental cost table:

| Operation | Order of magnitude |
| --- | --- |
| Local branch, predicted | ~1 ns or less (pipelined) |
| Bounds check (predicted) | ~0.3 ns, often free inside iterations |
| Multiplication / shift | ~1 ns or less |
| Integer division | ~5–20 ns (avoid in hot loops) |
| `HashMap` lookup (SipHash) | ~20–50 ns |
| `FxHashMap` lookup | ~5–15 ns |
| `Vec` push, capacity available | ~1 ns |
| `Vec` push, reallocation | ~100 ns+ and copies everything |
| Heap allocation + free | ~20–100 ns (allocator-dependent) |
| `format!` of a string | ~50–150 ns + allocation |
| `String::from` for a short literal | ~20–50 ns |
| Syscall | ~200 ns – 1 µs (write, open) |
| `Mutex` uncontended lock | ~20 ns |
| `Mutex` contended | µs–ms (unbounded) |
| `Arc::clone` | ~5 ns (one atomic) |
| `chars()` over ASCII | ~5–10× slower than `bytes()` |

Use it to spot the obvious: a `format!` inside a loop over 100k items is 5–15 ms of pure allocation, and no compiler flag fixes that.

## 3. Ownership wins that are also speed wins

**Move, don't clone.** A `clone()` is a deep copy plus an allocation. In a hot path it is almost always avoidable.

```rust
// Slow: clones the whole config per request
fn handle(cfg: &Config) { let c = cfg.clone(); process(c); }

// Fast: borrow, or take by value and hand it back
fn handle(cfg: &Config) { process(cfg); }
```

**Borrow from the input.** A function that parses a request should return `&'a str` slices into the buffer, not owned `String`s. That is the zero-copy parser pattern (`serde` with `#[serde(borrow)]`, `nom`/`winnow`, `serde_json::from_slice` into a borrowed struct).

**`mem::take` instead of clone.** When you need to hand a field out of `&mut self`, `std::mem::take(&mut self.buf)` leaves an empty `Vec` behind at zero cost — where `.clone()` would copy every byte.

**`Arc` for sharing, but don't clone it per element.** Clone the `Arc` once at the top of a loop, or better, pass `&T` inside the loop:

```rust
// Per-iteration atomic increment
for item in &items { let d = state.clone(); use_it(&d, item); }

// Once, outside
let state = state.clone();
for item in &items { use_it(&state, item); }
```

**`&str` in parameters, `impl AsRef<str>` when you want flexibility** (§rust-patterns). `&String` forces a deref; `&str` is a fat pointer directly.

**`Box<[T]>` and `Box<str>` for read-only, fixed-size data.** One indirection, no spare capacity, half the struct size of a `Vec<T>`/`String` (24 bytes vs 16). For a struct held in a hot array, that matters.

## 4. Allocation elimination — the biggest safe win

Allocation is the default enemy. Every `Vec::new()` that grows, every `format!`, every `String::from` is malloc + memcpy + free.

### 4.1 Preallocate with `with_capacity`

```rust
let mut out = String::with_capacity(input.len());
let mut hits = Vec::with_capacity(items.len());
```

The single most common easy win. Know the count when you have it. Do not guess a huge number — over-allocating hurts more than a reallocation.

### 4.2 Hoist buffers out of loops and clear them

```rust
// Allocates N times
for row in rows { let s = format!("{}:{}", row.k, row.v); sink.push(s); }

// Allocates once, reuses
let mut buf = String::with_capacity(64);
for row in rows {
    buf.clear();                 // keeps the allocation
    use_fmt(&mut buf, &row);     // write! = no intermediate String
    sink.push(buf.as_str());     // or copy into sink's buffer
}
```

### 4.3 `write!` instead of `format!`

`format!` allocates a `String`; `write!` into an existing buffer does not.

```rust
use std::fmt::Write as _;
let mut out = String::new();
write!(out, "{id}: {name}\n").unwrap();   // no allocation beyond growth of `out`
```

For numbers specifically, `itoa` (integers) and `ryu` (floats) are dramatically faster than the default formatting machinery, which is generic over `Display` implementations. For one number into a buffer, they are worth it; for a config dump, they are not.

### 4.4 `extend_from_slice` and `copy_from_slice` over per-byte pushes

```rust
// Slow: N push calls, one per byte
for b in &chunk[..4] { out.push(*b); }

// Fast: one bulk copy, no capacity check per byte
out.extend_from_slice(&chunk[..4]);
```

`copy_from_slice` for fixed-size regions, `extend_from_slice` for appending an unknown-length slice, `Vec::resize`/`reserve` when you know the size. `chunks_exact(4)` + `try_into().unwrap()` on a `&[u8; 4]` is safe and has a free unwrap because the length is statically known:

```rust
for chunk in data.chunks_exact(4) {
    let word: [u8; 4] = chunk.try_into().expect("chunks_exact(4) yields 4 bytes");
    out.extend_from_slice(&word);   // the UnwrapErrs's infallible branch is optimised away
}
```

Note the `expect` message — it documents the invariant, and the compiler does not generate a branch.

### 4.5 `SmallVec` / `ArrayVec` for usually-short collections

```rust
use smallvec::SmallVec;
let mut ids: SmallVec<[u64; 8]> = SmallVec::new();   // no heap until the 9th
```

Worth it in a hot path where the collection is *usually* a handful of items and occasionally large. Not worth it for a config parsed once.

### 4.6 Avoid `collect()` when you only need an aggregate

```rust
// Allocates a Vec then throws it away
let sum: u64 = items.iter().map(to_id).collect::<Vec<_>>().iter().sum();

// No allocation at all
let sum: u64 = items.iter().map(to_id).sum();
```

`collect::<Vec<_>>().len()` → `.count()`. `collect::<String>().is_empty()` → `.any()`. `collect::<Vec<_>>()` then sort then iterate once → `sort_unstable` on a `Vec` you needed anyway. Any `collect` followed by one terminal op is a wasted allocation.

### 4.7 `Cow` for "sometimes owned"

```rust
fn normalise(s: &str) -> Cow<'_, str> {
    if s.contains('\\') { Cow::Owned(s.replace('\\', "/")) } else { Cow::Borrowed(s) }
}
```

The common case allocates nothing; the rare case allocates once. Use it at boundaries where the input *usually* needs no transformation.

### 4.8 `Option<Box<Large>>` to shrink enum size

A `Result<T, BigError>` where `BigError` is 200 bytes makes every `Result` in the signature 200+ bytes, copied on every return. Box the error: `Result<T, Box<BigError>>` (the `Box` is one pointer, 8 bytes) — or shrink the error enum with `#[non_exhaustive]` and `Box` only the large variant. Check with `std::mem::size_of::<Result<T, E>>()`.

Same trick for large enum variants: `enum Msg { Small(u32), Big(Box<BigPayload>) }` keeps the enum small. Niche optimisation helps too: `Option<NonZeroU32>` is 4 bytes, `Option<&T>` is 8, `Option<Box<T>>` is 8.

### 4.9 Avoid `Vec<bool>`

`Vec<bool>` is a bitfield with per-bit masking and no `&mut` to elements. Use `bitvec` (`BitVec`) if you really need bits, or `Vec<u8>`/`Vec<bool>` to `Vec<u8>` if you don't. `Vec<bool>` is slower and more annoying in almost every case.

### 4.10 Release memory when the peak matters

`drop()` a large temporary before allocating another; shrink long-lived buffers with `shrink_to_fit()` only after profiling says the memory matters (it costs a realloc and a copy).

## 5. Strings and bytes

Most "Rust is slow" code is string code. The wins are all safe.

**Compare and process bytes, not chars, for ASCII.** `chars()` decodes UTF-8 per character; `bytes()`/`as_bytes()` is a single load. If your protocol is ASCII (HTTP headers, CSV, most config), stay in bytes:

```rust
// Slow
if s.chars().any(|c| c == '.') { … }

// Fast
if s.as_bytes().contains(&b'.') { … }
if s.contains('.') { … }        // std uses memchr for a single byte
```

`str::contains(char)` and `str::contains(&str)` already use `memchr`/`memmem` internally — use them instead of a hand-rolled `windows()` scan.

**Case-insensitive ASCII comparison:** `eq_ignore_ascii_case`, not `to_lowercase() ==`. Lowercasing allocates and does Unicode mapping.

**Lowercasing ASCII:** `to_ascii_lowercase`, not `to_lowercase()`. Ten times faster and allocation-free on the `&str` path (`&str` → `String` still allocates, but the mapping is cheaper).

**Trim without allocation:** `str::trim` returns `&str`. Don't `to_string()` the result.

**Parse numeric fields from bytes directly.** `str::parse::<u64>()` is a function call with a lot of machinery; for a hot parser, a hand-rolled loop over ASCII digits (checked, saturating) is a big win — or use `atoi`/`lexical`.

**Avoid `String` keys.** Keys are usually `&str` from a borrowed buffer or an interned `Arc<str>`/`u32` id. A `HashMap<String, _>` lookup requires a `String` or a `&str` with `Borrow` — fine — but building the `String` to look it up is not.

**`Cow<str>` for deserialisation.** `#[serde(borrow)]` fields avoid copying when the input borrows. `serde_json::from_slice` into a struct with `&'a str` fields copies nothing for the borrowed fields.

**`bytes::Bytes` / `BytesMut` for network buffers.** Zero-copy slicing, shared buffers across tasks, no `Vec<u8>::clone()` per frame.

## 6. Data layout and cache behaviour

Once the algorithm is right and allocations are gone, the next bottleneck is the CPU cache. This is where safe Rust can win big without intrinsics.

**Struct size and ordering.** Fields are reordered by the compiler unless `#[repr(C)]`. Reorder manually only for FFI; otherwise shrink types. `u64` where `u32` would do, `String` (24 bytes) where `Box<str>` (16) or `&str` (16) would do, `Option<u32>` (8 bytes) where `NonZeroU32` (4) would do.

**Array of structs vs struct of arrays.** If a hot loop touches 3 of 12 fields of a struct over 100k elements, the CPU pulls 4 cache lines to use ~1/4 of them. A `struct of Vec<T>` for those 3 fields is a legitimate, safe optimisation:

```rust
// AoS: cache lines carry 9 fields you never read
struct Particle { pos: Vec3, vel: Vec3, colour: u32, lifetime: f32, … }

// SoA: the hot loop reads only what it touches
struct Particles { x: Vec<f32>, y: Vec<f32>, z: Vec<f32>, … }
```

Only after `perf stat` shows cache misses. Below ~1000 elements it rarely matters; above ~100k it often dominates.

**Keep the hot data contiguous.** One `Vec<u64>` beats a `Vec<Box<u64>>` (one allocation per element plus a pointer chase) every time. Prefer indices into a `Vec` over `Rc<RefCell<…>>` graphs: no refcount traffic, no pointer chasing, trivially serialisable.

**`Vec<T>` capacity in hot loops.** A `Vec` that reallocates copies the whole buffer. `with_capacity`, `reserve`, `reserve_exact` (when the exact size is known) all exist for this.

**Hash maps are cache-hostile by nature.** A `HashMap` lookup is one hash plus a random memory access. For small maps (under ~10 entries), a `Vec<(K, V)>` with a linear scan is often faster and always smaller. For static keys, a `match` on `&str` is a jump table the compiler can build.

**`BTreeMap` vs `HashMap`.** `BTreeMap` wins when you iterate ranges or need ordered iteration; `HashMap` wins for point lookups. Never pick `BTreeMap` for lookup speed.

## 7. Bounds checks and branches without unsafe

Safe Rust's bounds checks are cheap — a compare plus a rarely-taken branch — but in a tight loop they add up, and each one is a place the branch predictor must get right. You can eliminate most of them *safely*.

**Use iterators.** `for x in &slice` has no bounds check because the iterator carries the end pointer. `slice.iter().zip(other.iter())` removes the check on *both* slices simultaneously — the single most effective safe bounds-check elimination.

```rust
// Bounds check per access, per iteration
for i in 0..a.len() { out[i] = a[i] + b[i]; }

// Zero bounds checks: lengths are known equal by construction
for ((x, y), o) in a.iter().zip(&b).zip(&mut out) { *o = x + y; }
```

**`chunks_exact` / `windows` for sliding access.** `chunks_exact(4)` on a `&[u8]` gives `&[u8; 4]`-convertible slices; `windows(N)` gives the N-1 overlap. Both avoid `i + k < len` arithmetic and per-access checks.

**`split_at` / `split_first` / `split_last` instead of indexing.** They check once and give you the borrow structure. `let (first, rest) = slice.split_first().unwrap();` is a single check and a branch the compiler knows is cold.

**Prove the bound with an `assert!` before the loop.** The compiler can often hoist it:

```rust
assert_eq!(a.len(), b.len());           // one check, outside
for i in 0..a.len() { out[i] = a[i] ^ b[i]; }   // both checks provable
```

An `assert!` in a loop is not "free" — it's a branch the predictor handles. Move it out of the loop; a fixed-size `[u8; 32]` and a `try_into()` does the same thing with the length in the type.

**`get()` + early return for the unhappy path.** Instead of indexing and hoping, do:

```rust
let Some(&first) = slice.first() else { return; };
```

One check, no panic machinery on the hot path, no `unwrap`.

**`#[cold]` on the error path.** A panic or an error branch marks a function cold if you annotate it — the compiler moves it out of the hot instruction stream, which improves i-cache and branch prediction. It is an attribute, not a flag, and safe:

```rust
#[cold]
fn on_invalid(data: &[u8]) -> ! { panic!("invalid header: {data:?}") }
```

**Don't hand-roll index loops "for speed".** The iterator version compiles to the same loop or better. If you *have* to index, `slice[i]` inside a `for i in 0..slice.len()` is already optimised by LLVM when the bound is provable.

**Integer overflow checks.** `x + 1` panics on overflow in debug, wraps in release. `wrapping_add`, `saturating_add`, `checked_add` are all the same speed as `+` in release. Prefer the one with the semantics you want; `checked` adds a branch but it is cheap and explicit.

**Branchless where it is obvious.** `if cond { 1 } else { 0 }` → `cond as u8`. Sorting before a loop makes a predictably-branchy check into a predictable branch. `#[inline]` on a tiny hot helper (see §10) helps the compiler fold the branch into the caller.

**Avoid integer division in hot loops.** Division is ~5–20 ns and not pipelined. `x / 10` on a `u64` is a multiply-shift the compiler usually handles; `x % n` for a non-constant `n` is a real divide. If `n` is a power of two, `%` becomes a mask — but only if the compiler can see it. Precompute reciprocals, or restructure to avoid the division.

## 8. Hashing and maps

`std::collections::HashMap` uses SipHash 1-3 by default. It is DoS-resistant and slow-ish. For short keys (`u64`, `u32`, short `&str`) in a hot path, replacing the hasher is a safe, large win.

```rust
use rustc_hash::FxHashMap;          // fast, not DoS-resistant — for internal/numeric keys
use ahash::AHashMap;                // fast and reasonably random — good default for untrusted input

let mut counts: FxHashMap<u64, u64> = FxHashMap::default();
```

- **`FxHashMap`** for integer keys and internal state. Not DoS-resistant: never use it for attacker-controlled keys in a server.
- **`AHashMap`** for `&str` keys from untrusted input — fast with reasonable DoS resistance.
- **`std::HashMap`** for anything you cannot reason about; the security default.
- **`BTreeMap`** only when you need ordered iteration or ranges.
- **`Vec<(K, V)>` linear scan** for maps with under ~10 entries — smaller, faster, no hashing.
- **`array`-indexed `Vec`** for dense integer keys — O(1) with no hash at all.

**Build with capacity.** `HashMap::with_capacity(n)` avoids the rehash-and-reinsert of growth. A `HashMap` that grows to 1000 entries rehashes ~10 times, touching every key.

**`entry` API avoids two lookups.**

```rust
// Two lookups: contains_key then insert
if !map.contains_key(&k) { map.insert(k, 0); }
*m.count(k);

// One lookup
*m.entry(k).or_default() += 1;
```

**Small-set membership: `match` or a sorted array with `binary_search`.** For 5–20 static keys, a `match` on the value compiles to a jump table or a comparison chain that beats a hash map. A sorted `Vec<&str>` + `binary_search` is one branch prediction per comparison and no hashing at all.

**Bulk dedupe: sort then `dedup`.** A `HashSet` for deduplicating 100k items is 100k hashes and 100k random writes. `sort_unstable(); dedup();` is N log N contiguous comparisons — often faster — and gives you sorted output for free.

**`BTreeSet` for ordered membership** — cheaper than a `HashSet` you then sort.

## 9. Parsing and scanning

Parsers are where the micro-choices compound.

- **Stay in `&[u8]`.** Avoid `String` and `chars()` until you know the input is valid UTF-8 and you need it. `std::str::from_utf8` checks; `%` of parsers only need bytes.
- **`memchr` for delimiter scanning.** `memchr::memchr(b'\n', buf)` is a SIMD-accelerated byte search, safe API. `chunks`/`split` use it under the hood for single-byte separators.
- **`memmem::find` for substring search** — same idea, safe API.
- **`aho-corasick` for many patterns** — one pass over the input instead of one per pattern.
- **`split` / `splitn` / `split_ascii_whitespace`** over manual index bookkeeping — the iterator carries the state and the bounds.
- **Streaming over the whole file.** `BufReader::lines()` or a custom chunked reader over a whole-file `read_to_string` when the input is large; `serde_json::Deserializer::from_reader().into_iter()` for NDJSON instead of `from_str` on all of it.
- **Zero-copy deserialisation.** `&'a str` and `&'a [u8]` fields with `#[serde(borrow)]`; avoid `serde_json::Value` in hot paths (it is a tree of owned `String`s and `Map`s).
- **Skip validation you can't use.** If you deserialise into a struct of `String`s and then validate every field, you have validated once too many — parse into validated newtypes at the boundary instead (§rust-patterns §3.7). That is a *correctness* win that also happens to be a speed win: validate once.
- **`serde_json::from_slice` over `from_str`** when you have bytes — no UTF-8 check first.

## 10. Generics, `dyn`, and code size

**Monomorphisation is the default cost model.** A generic function instantiated for 15 types is 15 copies of the code: faster per call, bigger binary, more i-cache pressure, longer builds.

- **Hot, small, generic loops:** generics win — devirtualised, inlinable.
- **Large functions instantiated for many types:** use `dyn Trait` behind a `Box` at a *boundary* (once per request), or move the generic to a small inner function and keep the body monomorphic ("outline the generic, share the body").
- **`#[inline]`** on tiny cross-crate helpers so the call disappears. Do **not** blanket-apply it: over-inlining bloats the binary, worsens i-cache, and lengthens builds. `#[inline(never)]` on cold paths to keep them out of the hot stream.
- **`#[inline(always)]`** only when you have measured that the compiler's heuristic was wrong, and only on a one-or-two-line function.
- **`impl Trait` in argument position** is sugar for a generic — same monomorphisation. Use it for ergonomics, not for speed.
- **`dyn` in a hot loop is slow** — a vtable load and an indirect call per iteration that the predictor may mispredict. A closed enum + `match` is faster and exhaustive, or move the dispatch outside the loop.

Run `cargo llvm-lines --release | sort -rn | head -30` when a build is slow or the binary is suspicious. The usual offenders are generic `Hash`/`Debug`/`Serialize` impls for many types.

## 11. Async without burning the runtime

Async overhead is real but small per await; the problem is usually *badly shaped* async.

- **Don't `spawn` per tiny item.** A task is an allocation, a poll, a wake, and a context switch. Batch work into one task with a loop, or use `futures::stream::buffer_unordered` on a bounded stream.
- **Don't hold a lock across `.await`.** Not just a correctness hazard — it serialises every waiter.
- **CPU work goes in `spawn_blocking` or `rayon`.** A hash, a compression, a JSON parse of a large payload, a regex on a big input: blocking the runtime thread stalls every task scheduled on it. `spawn_blocking` moves it to the blocking pool.
- **Small `select!` is fine; `select!` in a tight loop is not.** Each `select!` polls every branch; a loop that runs `select!` per byte pays for all the branches per byte.
- **`tokio::task::yield_now()` is not a perf tool.** It is a fairness tool; it costs a wake.
- **One `UdpSocket` per message is a design smell.** Batch by design (§12).
- **`tokio::sync::mpsc` with a bounded capacity** — not for speed, for backpressure; an unbounded queue is a memory leak that looks fast.
- **Don't `Arc::clone` per await** in a loop; clone once outside, or hold the `&T` for the loop's duration where lifetimes allow.

## 12. I/O: syscalls are expensive

The OS is slower than your code. The wins are about *counts*.

- **`BufReader` / `BufWriter` around every file handle.** Without them, `read()`/`write()` is a syscall per call. `BufWriter::with_capacity(64 * 1024, file)` when throughput matters.
- **`LineWriter` flushes on every newline** — fine for interactive output, terrible for a log loop. Use `BufWriter` for bulk.
- **Batch writes into a single buffer**, then one `write_all`. `write!` into a `String`/`Vec<u8>` and one `write_all` beats N `write!` to a `BufWriter` — one fewer copy, one fewer flush.
- **`write_vectored` / `IoSlice`** to send several buffers in one syscall.
- **`io::copy`** can use `sendfile`/`splice` on Linux — for file-to-socket copies it beats a manual loop.
- **`TcpStream::set_nodelay(true)`** to disable Nagle's algorithm on latency-sensitive request/response protocols. Not a compiler flag; a socket option, and safe.
- **Reuse connections and buffers.** A new `reqwest::Client` per request builds a connection pool per request. One client per process.
- **`read_to_end` with a capacity hint**: `let mut buf = Vec::with_capacity(known_len); file.read_to_end(&mut buf)?;` avoids the doubling reallocations.
- **`mmap` is rarely faster** for read-once files and complicates error handling; `read` into a reused buffer is usually as fast.
- **`stdout` is line-buffered when a terminal, block-buffered when a pipe** — and `println!` locks on each call. For bulk output: `let mut out = io::stdout().lock(); writeln!(out, …)` in a loop.
- **`stream::iter` / chunked reads** to bound memory and keep the working set in cache.

## 13. Concurrency and contention

- **Contention scales worse than any micro-optimisation.** A contended `Mutex` is µs–ms of waiting; count the lock acquisitions before counting anything else.
- **Shrink the critical section.** Do the work outside the lock, or compute from a cloned snapshot and write back once.
- **Shard instead of one lock.** `DashMap` (sharded `HashMap`), or `Vec<Mutex<T>>` indexed by `key % n`, or per-worker state with occasional merges. This is the single biggest concurrency win after removing the lock entirely.
- **Message passing over shared state.** A channel hands ownership to one consumer — no contention, no lock. Actor pattern (§rust-patterns §5.2).
- **Atomics for counters, mutexes for invariants.** A contended `AtomicU64` counter false-shares across cores; shard it per thread and sum on read.
- **`CachePadded` (crossbeam-utils) for per-thread slots** that would otherwise share a cache line.
- **`RwLock` only when reads greatly outnumber writes and the read section is long.** Otherwise `Mutex` is simpler and often faster; `parking_lot` is a faster `Mutex` with no poisoning.
- **`rayon` for data-parallel compute.** `par_iter()` on a `Vec` of 100k items is a big win; on 100 items the work-stealing overhead is the cost. Break-even is roughly 10k items with non-trivial per-item work — measure for your case.
- **Avoid `Arc` ping-pong.** `Arc::clone` is an atomic increment (one cache line bouncing between cores). Clone once per task; do not clone per item.
- **`std::thread::scope`** to borrow data across threads instead of `Arc`-wrapping it — no refcount traffic at all.

## 14. Benchmarks that don't lie

- **Criterion** for statistically robust benches with change detection: `cargo bench -- --save-baseline before`, change, `cargo bench -- --baseline before`. It tells you whether the change is real.
- **`divan`** for faster iteration and allocation counts (`&simple::args![…]`), good for screens.
- **`black_box(input)`** around inputs *and* outputs so LLVM cannot constant-fold the whole benchmark away — the most common way a benchmark lies.
- **Bench the function, not the I/O.** Do not include file or network I/O in a microbenchmark; that is a different measurement.
- **Bench at realistic sizes.** 10 items hides allocation; 10M items hides cache effects in other ways. Use the production distribution.
- **Run with the release profile and without a debugger attached.**
- **Keep a baseline in CI** (`criterion` + `cargo bench --baseline main` or `criterion.rs`'s comparison) so a regression is a failing check, not a rumour.
- **`dhat` in a test** gives you an allocation count assertion: "this function performs at most 2 allocations" is a benchmark you can run in a unit test.

## 15. Anti-pattern catalogue

- **`format!` in a hot loop.** Allocation plus formatting machinery per iteration. Use `write!` into a reused buffer.
- **`String::from("literal")` where `&str` would do.** An allocation for a constant.
- **`.clone()` in the loop body** for a config, a `Vec`, or a `String` — usually a borrow that could be a reference.
- **`collect::<Vec<_>>()` then one terminal op.** Wasted allocation (§4.6).
- **`Vec::new()` in a loop** instead of `clear()` on a reused one.
- **`unwrap()` on a `Result` inside a hot loop** where the happy path is guaranteed — the panic path bloats the function even if never taken. Use `let … else` or `?` to keep the hot path small.
- **`HashMap` with the default hasher for integer keys** in a lookup-heavy loop.
- **`HashMap::contains_key` then `insert`** — two lookups; use `entry`.
- **`chars().nth()` / `chars().collect::<Vec<_>>()`** for indexing a string. Keep the `&str`, or use `as_bytes()`.
- **Hand-rolled index loops** where iterators eliminate bounds checks and read better.
- **`for i in 0..a.len() { a[i] … }` with no `zip`** when a second slice has the same length — two bounds checks per iteration that `zip` removes.
- **`Vec<Box<T>>` where `Vec<T>` works.** One allocation per element and a pointer chase per access.
- **`Rc<RefCell<Graph>>` for a data structure.** Refcount traffic, pointer chasing, no serialisation. Indices into a `Vec` are faster and safer.
- **`par_iter()` on a small or uneven workload** — rayon's overhead can exceed the work.
- **Inlining everything.** `#[inline]` on large functions bloats the binary and slows the build; the i-cache misses cost more than the call did.
- **A `Mutex` around the whole app state** in a multi-threaded server. Contention dominates; shard or pass messages.
- **Benchmarking debug builds, or with `black_box` missing.** Both produce numbers that mean nothing.
- **"Optimising" by adding `unsafe`.** If the only path to the target is `get_unchecked` or `transmute`, this skill stops; escalate and rethink the data structure.
- **Optimising a cold path.** If the profiler does not point at it, leave it readable.

## 16. Checklist before you present a speed change

- [ ] Do I have a before/after number from a release benchmark (criterion/divan), not a guess?
- [ ] Did the profiler say this code is hot, or am I optimising on vibes?
- [ ] Is there a `dhat`/`heaptrack` number showing the allocation count dropped (or the same)?
- [ ] Did I hoist every allocation and `format!` out of the loop?
- [ ] Is every parameter borrowing (`&str`, `&[T]`) and every return owning, with no unnecessary `clone()`?
- [ ] Did I use `zip`/`chunks_exact`/`iterators` instead of indexed access where the bound could be proved?
- [ ] Is the hasher appropriate for the key type and trust level (`FxHashMap` vs `AHashMap` vs `std`)?
- [ ] Is the buffer preallocated (and not over-allocated)?
- [ ] Is I/O buffered and batched?
- [ ] Did I check `size_of` on the hot structs and `Result`/`Option` types?
- [ ] Is the change still readable — and if it's 3% faster and twice as long, did I say so instead of keeping it?
- [ ] Is there an unsafe block anywhere in the diff? (If yes: stop and justify, or revert.)

## 17. The one-paragraph version

Measure with a profiler and a release benchmark before touching a line; then remove allocations (hoist buffers, `with_capacity`, `write!` over `format!`, `collect` only when you need the collection) because that is the biggest safe win and the easiest to verify. Next, make the CPU do less per byte: `&str`/`&[u8]` instead of `String`/`chars()`, `zip`/`chunks_exact`/iterators instead of indexed access, `assert!` or a fixed-size array instead of a per-iteration bounds check, a fast hasher instead of SipHash for internal keys, and a `Vec` linear scan instead of a `HashMap` for tiny maps. Then fix the memory hierarchy: cut struct sizes, split hot and cold fields (AoS→SoA) when `perf stat` says cache misses, and keep the hot data contiguous. Then the OS: buffer the I/O, batch the writes, one client per process, `spawn_blocking` for CPU work inside async. Then contention: fewer locks, shorter critical sections, sharding, or message passing. Keep every change that shows a number in the commit message, and revert the ones that only look fast — and never, at any point in this list, reach for `unsafe`, because the safe version is nearly always the same speed and always yours to keep.
