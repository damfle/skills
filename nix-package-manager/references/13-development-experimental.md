# Nix 2.36 — Development, Contributing, CLI Guidelines, Experimental Features

From the Nix 2.36 manual "Development" chapter (`development/*`: building, testing,
benchmarking, debugging, static-analysis, documentation, contributing, cli-guideline,
data-modeling, cxx, experimental-features, index), the `experimental-features` /
`extra-experimental-features` settings, and `glossary.md`.

## 1. Building Nix from source

`git clone https://github.com/NixOS/nix.git` (Windows: enable `core.symlinks` **before**
cloning); needs an existing Nix. Classic — `nix-shell`, then nixpkgs' phases:

```console
[nix-shell]$ out="$(pwd)/outputs/out" dev=$out debug=$out mesonFlags+=" --prefix=${out}"
[nix-shell]$ dontAddPrefix=1 configurePhase
[nix-shell]$ buildPhase; checkPhase; installPhase   # ./outputs/out/bin/nix --version
$ nix-build          # release build, current platform
```

Flakes (needs `flakes` + `nix-command`) — `nix develop` (adds `./outputs/bin/nix` to PATH), then
the same four phases; release build `nix build`. Environments: `stdenv`, `gccStdenv`,
`clangStdenv`, `ccacheStdenv` (fast rebuilds) → `nix develop .#native-clangStdenv`,
`nix build .#nix-cli-ccacheStdenv`.
Platforms (see `flake.nix`): x86_64/i686/aarch64/armv6l/armv7l/powerpc64(le)/riscv64-linux,
aarch64-darwin; foreign ones need remote builders or binfmt (NixOS only) —
`nix build .#packages.aarch64-linux.default`, `.#nix-everything-riscv64-unknown-linux-gnu`, and
`crossSystems` for the rest; `mesonBuildDir=build-<variant>` keeps several builds in one tree.
System type `<cpu>-<os>[-<abi>]` comes from Meson `host_machine`; manual cross-compiling needs
`--cross-file`. Tooling: `clangd` + `compile_commands.json`, `./maintainers/format.sh`,
`pre-commit-hooks-install`.

## 2. Testing, benchmarks, debugging, static analysis

Whole suite: `checkPhase`. Coverage: `nix build .#hydraJobs.coverage`.
Unit tests (googletest + rapidcheck) live in `src/<lib>-tests/`, shared test-only code in
`src/<lib>-test-support/` (headers under `nix/expr/tests/`, no tests inside), data in
`src/<lib>-tests/data`.

```console
meson test                        # all, from the build dir
meson test nix-store-tests        # one component
GTEST_BRIEF=1 GTEST_FILTER='ErrorTraceTest.*' meson test nix-expr-tests -v
GTEST_BRIEF=1 GTEST_FILTER='Group.my-failing-test' meson test nix-expr-tests --gdb
_NIX_TEST_ACCEPT=1 meson test nix-store-tests  # regenerate golden masters (shown SKIPPED)
```

GTest vars: `GTEST_FILTER`, `GTEST_BRIEF`, `GTEST_BREAK_ON_FAILURE`; root-only suites in
`nix-util-tests` start with `Root` and are excluded by default. Functional tests are bash scripts
in `tests/functional` (listed in `tests/functional/meson.build`), run in `installCheck` and in VM
tests.

```console
meson test --suite ca             # group == subdirectory of tests/
meson test --verbose ${testName}
_NIX_TEST_ACCEPT=1 meson test lang       # regenerate language golden output
meson test ${testName} --interactive     # keep the TTY, so inline gdb works
```

Debug by editing the script to `gdb --args nix …`. Other CI:
`.#hydraJobs.tests.functional_user` (NixOS VM), `.#hydraJobs.tests.{testName}` (integration),
`.#hydraJobs.installerScriptForGHA.*`.
Benchmarks (Google Benchmark) are off by default; build with `debugoptimized`:

```console
nix develop .#native-ccacheStdenv
cd build && meson configure -Dbenchmarks=true -Dbuildtype=debugoptimized && ninja
./build/src/libstore-tests/nix-store-benchmarks   # --benchmark_filter|--benchmark_format=json|csv
```

Debugging: dev shells set `mesonBuildType=debugoptimized` (symbols); unoptimised needs
`export mesonBuildType=debug` plus dropping `fortify` hardening; sanitizers via `appendToVar
mesonFlags "-Dlibexpr:gc=disabled" "-Db_sanitize=address,undefined"`; then `gdb --args
../outputs/out/bin/nix` + `break main`/`run` (macOS `lldb -- …`).
clang-tidy: `nix develop .#native-clangStdenv` → `configurePhase` →
`meson compile -C build clang-tidy` (auto-fix `clang-tidy-fix`); CI treats warnings as errors;
config `.clang-tidy`, suppression via `// NOLINT(check)` / `Checks:` / `CheckOptions:`.

## 3. Contributing and documentation

Release notes for user-visible changes go in `doc/manual/rl-next` (filename is not part of the
doc): front matter `synopsis:` (title), `issues:`, `prs:`, optional `significance: significant`;
markdown body, manual links as `[text](@docroot@/example.md)`. Releases have `rl-MAJOR.MINOR.md`,
no `rl-next.md`. Branches: `master` (all changes merged here, kept release-worthy — branch from
it), `maintenance-*.*` (backports), `latest-release`, `backport-*-to-*`, else feature branch.
Reverting a regression is normal process, not a rejection.
Docs: `nix build .#nix-manual` → `./result/share/doc/nix/manual/index.html`; incrementally
`nix develop` + `mesonFlags="$mesonFlags -Ddoc-gen=true" mesonConfigurePhase` +
`cd build && meson compile manual`. API docs: `.#hydraJobs.internal-api-docs` /
`.#hydraJobs.external-api-docs` (C API **not stable yet**). Style: correct, consistent, complete,
skimmable; factual, no value judgements; minimal but runnable examples explained in prose;
**British English**; link terms/commands/options; never break released URLs. mdBook (web) +
lowdown (man/`--help`): one sentence per line, reference links near first use, admonitions
`> **Note**` / `> **Example**` / `> **Syntax**` (EBNF).

## 4. CLI guideline (condensed)

**Naming** — least astonishment; no acronyms/abbreviations unless already common (`nix init`);
shorten names > 10–12 chars ("prioritization"→"priority"); **noun-verb** grouping (`nix store
copy`, not `nix copy store`); grammar `nix [GROUP] [COMMAND] [ARGUMENTS] [OPTIONS]`, lowercase +
singular, GROUP = noun, COMMAND = verb. Only documented naming exceptions: `nix init`, `nix repl`.
**Classification** — *main* commands (`nix init`, `develop`, `build`, `run`) get the most care
(colors, emojis, alignment, completion, next steps, tips, best help); *infrequent* (`nix edit`,
`nix eval`) less; *utility/scripting* (`nix store copy`, `nix hash base16`) completion only.
**Help** — non-command help (`nix --help`, `nix store --help`) prints a *summary* of common cases
on **STDOUT, no pager**; command help (`nix init --help`, `nix help init`) shows the man page
**via the pager** (git-style); both end with an online-docs URL; structure mirrors git. Also
anticipate need: context-aware completion (bash/zsh/fish), "did you mean" on typos, next steps,
tips that educate without annoying; happy path first, then edge cases.
**Input** — `ARGUMENTS` are required positional inputs; their downsides (order to remember, weaker
completion, weaker errors) make `OPTIONS` usually better. Flags are boolean options in
positive/negative pairs (`--colors`/`--no-colors`, `--emojis`/`--no-emojis`). Main commands
**prompt** (fzf-like select) rather than error on bad input, and confirm dangerous actions; never
prompt when STDIN has no TTY.
**Output** — **STDOUT is for output, STDERR for human messaging** (progress, logs, warnings,
errors), so `nix build > build.txt` captures only results; `--json` for scripting; no TTY ⇒ no
design elements (no colors/emojis, ASCII), only warnings/errors, no progress. Every action gets a
visible reaction (explicit start, `Success! …`). Alignment: lines start with ≥1 space, first word
VERB right-aligned, second word NOUN left-aligned, `|>` anchors detail lines; test with
`--no-colors --no-emojis --ascii`; avoid **dim** text; minimal emoji set. Colors: red = error,
green = success, yellow/orange = warning, blue = stability. Tables: one entry per row, **never
print borders** (breaks `grep`), few columns by default, plus `--no-headers`, `--columns=a,b`,
`--sort`. Verbosity: ERROR 0, WARN 1, NOTICE 2, INFO 3, TALKATIVE 4, CHATTY 5, DEBUG 6, VOMIT 7;
default ERROR; `-vvv` = INFO; `--debug` = 6, `--quiet` = 0.

## 5. Data modeling (JSON + attribute sets)

Applies to new attribute-set interfaces (primops) too; exceptions for feature testing
(`builtins?frobnicate`) and compatibility (stable interfaces aren't changed just to comply). Keep
**dictionary** (name → same-typed value; `std::map`) separate from **record** (fixed fields, own
types; `struct`). Extensibility: root must be a record; each dictionary item's value must be a
record; list items should be records (dictionary if order is irrelevant, else list of records);
streaming JSON must emit records. Bad `{"outputs":["out","bin"]}` (not extensible) and
`{"outputs":{"bin":{},"out":{}}}` (JSON field order isn't reliably preserved) → good
`{"outputs":[{"outputName":"out"},{"outputName":"bin"}]}`. Never encode optionality by omitting a
field within one schema version — always include it, `null` for "nothing".

## 6. C++ style guide (summary)

**`*-impl.hh` pattern**: declarations (incl. templates) in `foo.hh` for cheap rebuilds, template
*definitions* in `foo-impl.hh` (templates need definitions at use-sites); `foo.hh` deliberately
does **not** include `foo-impl.hh`, so callers include what they need; a missing include becomes a
build-time link error.

## 7. Experimental features

**What** — unstable functionality, changeable or removable at any time, that users must explicitly
enable via feature flags. Flags date from **Nix 2.4**; before that experimental features were only
documented as unstable (a source of confusion).
**When to gate** — changes likely to be reverted or adapted backwards-incompatibly after more
practical experience: language changes (new builtins, syntax/semantics), CLI changes.
**Lifecycle** — PR → guarded by a flag off by default → merged, released → use requires explicit
opt-in (risk awareness) → still freely changeable → then **removed** (flag removed) or declared
**stable** (flag removed). Stabilising needs evidence of user trials (feedback, fixed bugs, real
usage) plus maintainer confidence that the design is fit for purpose, interactions are understood,
and no outsized maintenance burden follows.
**vs RFCs** — orthogonal: experimental features are an *implementation* device (iterate and ship
without committing; audience developers + early testers); RFCs are *design and communication* (make
all implications explicit for the community).
**Enabling** — `experimental-features` (list, default *empty*) replaces the set,
`extra-experimental-features` adds: `nix --extra-experimental-features 'nix-command flakes' …`, or
`experimental-features = nix-command flakes` in nix.conf. `flakes` always enables `fetch-tree`;
several features have companion settings (`auto-allocate-uids`, `use-cgroups`,
`impure-env`⇐`configurable-impure-env`, `__contentAddressed`, `__impure`).

### Complete list — 20 tokens (Nix 2.36), exact `--extra-experimental-features` values

| Token | One-line description |
| --- | --- |
| `auto-allocate-uids` | Nix picks build UIDs instead of `nixbld*` accounts |
| `blake3-hashes` | Support for BLAKE3 hashes |
| `ca-derivations` | Content-addressed derivations (`__contentAddressed`): skip rebuilds when outputs are unchanged |
| `cgroups` | Run builds inside cgroups (`use-cgroups`) |
| `configurable-impure-env` | Allow the `impure-env` setting |
| `dynamic-derivations` | "Text hashing" outputs (build `.drv` files) + deps on outputs that are themselves derivations |
| `external-builders` | External builders / sandbox providers (`external-builders` setting) |
| `fetch-closure` | Enables the `fetchClosure` builtin |
| `fetch-tree` | Enables the `fetchTree` builtin (generic remote tree fetcher); implied by `flakes` |
| `flakes` | Enable flakes (`nix flake`) |
| `git-hashing` | Store objects hashed with Git's algorithm — unreadable by older Nix |
| `impure-derivations` | `__impure = true` derivations: non-fixed outputs differing per build, network access; only fixed-output/other impure derivations may depend on them; cannot also be content-addressed |
| `local-overlay-store` | Use the local overlay store |
| `mounted-ssh-store` | Use the mounted SSH store |
| `nix-command` | Enable the new `nix` subcommands |
| `parse-toml-timestamps` | Allow parsing timestamps in `builtins.fromTOML` |
| `pipe-operators` | Add the `|>` and `<|` operators to the Nix language |
| `read-only-local-store` | Allow the `read-only` parameter in local store URIs |
| `recursive-nix` | Builders may call Nix and build recursively; arbitrary substitutions disallowed (`requiredSystemFeatures = [ "recursive-nix" ];`) |
| `verified-fetches` | Git commit signature verification through `builtins.fetchGit` |

⚠️ **Not** feature names in 2.36 (grep-verified absent from the whole manual): `github-runner`,
`verified-fetch-git` (correct token: `verified-fetches`), `uid-registrar`, `daemon-trusted`.

## 8. Dev-relevant glossary terms

**derivation** — spec producing store objects from store objects, built sandboxed; expression →
store derivation → realisation. **content-addressing derivation** = `__contentAddressed = true`;
**FOD** = `outputHash` fixed in advance, builder has network; **impure derivation** = experimental,
always rebuilt; **input-addressed store object** = output of a non-CA, non-FOD derivation.
**realise** = make a store path valid; **validity** = its closure is readable. **substituter** =
extra store Nix obtains objects from; **binary cache** = `.narinfo`-based store. **installable** =
anything realisable (new `nix` command argument). **hermetic** = inputs mechanically identifiable.
**locking** (all inputs, top-down) vs **pinning** (one input, bottom-up). **deriving path** may
reference un-realisable outputs. **IFD** = import from derivation; **SRI** = `algo-base64` hashes.
