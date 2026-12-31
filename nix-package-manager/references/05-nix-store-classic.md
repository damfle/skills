# Classic `nix-store` — complete subcommand reference (Nix 2.36 manual)

From `/tmp/nix-manual/bundles/04b-classic-nix-store.md` — nix-store man pages, Nix 2.36.

## Overview

`nix-store` performs **primitive operations on the Nix store** — the low-level workhorse
behind `nix-build`/`nix-env`; the manual notes you generally don't run it manually.

```
nix-store <operation> [options…] [arguments…] [--option <name> <value>] [--add-root <path>]
```

It takes **exactly one operation flag**. Available operations: `--realise`, `--serve`,
`--gc`, `--delete`, `--query`, `--add`, `--add-fixed`, `--verify`, `--verify-path`,
`--repair-path`, `--dump`, `--restore`, `--export`, `--import`, `--optimise`,
`--read-log`, `--dump-db`, `--load-db`, `--register-validity`, `--print-env`,
`--generate-binary-cache-key`. Per-subcommand offline help: `man nix-store-<op>` or
`nix-store --help --<op>`.

## Cross-cutting options

### `--add-root <path>` (all operations; affects realisation only)

Registers the result of `--realise` / `--force-realise` as a **GC root**: `<path>` becomes
a symlink to the result store path, plus a uniquely named symlink to `<path>` in
`/nix/var/nix/gcroots/auto/`. Deleting `<path>` makes the auto-dir symlink dangle, so the
collector stops protecting the path. **Caveats:** GC roots cannot be moved/renamed (the
`auto/` symlink keeps the old location); multiple results give numbered symlinks
(`foo`, `foo-2`, `foo-3`, …).

### Common build flags (accepted by all Nix commands)

- `--verbose` / `-v` (repeatable; levels 0 errors-only … 5 "Vomit"), `--quiet`
- `--log-format`: `raw` | `internal-json` (msg field may change between releases) | `bar` | `bar-with-logs`
- `--max-jobs` / `-j <n>` — parallel build jobs; `auto` = #CPUs; `0` = never build locally (remote builders only)
- `--cores <n>` — sets `NIX_BUILD_CORES` for builders (nixpkgs passes `-jN` to make when `enableParallelBuilding`); `0` = all cores
- `--max-silent-time <secs>` / `--timeout <secs>` — builder timeouts; `0` = no limit
- `--keep-going` / `-k` — continue other builds after a failure; `--keep-failed` / `-K` — keep build temp dir on failure
- `--no-build-output` / `-Q` — don't echo builder output (still logged under `prefix/nix/var/log/nix`)
- `--fallback` — if substituting fails, build the derivation instead (cache down → build from source)
- `--repair` — fix corrupted/missing paths by redownloading/rebuilding; slow (hashes whole closure); same caveat as `--repair-path`
- `--readonly-mode` — don't open the Nix DB (most operations then fail)
- `--option <name> <value>` — override a nix.conf setting for this invocation
- `-I` / `--include <path>` — search-path entry (beats `nix-path` setting and `$NIX_PATH`); `--impure` — allow mutable paths

Diagnostics go to **stderr**; stdout is the well-defined result stream. Env vars:
`NIX_STORE_DIR`, `NIX_LOG_DIR` (default `/nix/var/log/nix`), `NIX_STATE_DIR`,
`NIX_REMOTE` (overrides `store` setting), `TMPDIR` (build dirs), `NIX_PATH`,
`NIX_CONF_DIR`/`NIX_USER_CONF_FILES`/`NIX_CONFIG`, `NIX_IGNORE_SYMLINK_STORE=1` (permit
symlinked store; prefer bind mounts), `IN_NIX_SHELL` (`pure`/`impure`).

## `--realise` / `-r` — build or fetch store objects

```
nix-store {--realise | -r} paths... [--dry-run]
```

Per path: a **store derivation** substitutes the `.drv` itself if invalid, then realises
outputs — try substituters for the outputs' closure (for content-addressing derivations,
experimental: query content-addressed realisation entries in the DB); for anything not
substitutable, realise dependencies' outputs and run the `builder` executable. A
**non-derivation** path not already valid: fetch its closure from substituters; no
substitutes and no `.drv` ⇒ **fails**. Result paths print on stdout; non-derivation args
print the argument itself. Options:

- `--dry-run` — print on stderr what would be built/downloaded; do nothing.
- `--ignore-unknown` — silently ignore non-derivation paths that have no substitute.
- `--check` — determinism check: rebuild and compare outputs **bitwise** with existing
  ones (outputs must already exist); with `-K`, a differing new output is left at
  `/nix/store/name.check`.
- Also honoured from common options: `--repair`, `-j`, `-K`, `-k`, `--fallback`,
  `--timeout`, `--max-silent-time`, `--no-build-output`, `--add-root`.

### Exit codes for build failure

`100` generic build failure (builder exited non-zero) · `101` build timeout (exceeded
`timeout`) · `102` hash mismatch (output doesn't match the derivation's `outputHash`) ·
`104` not deterministic (`--check` build succeeded but output not binary reproducible).
With `--keep-going`, multiple failures are **OR'd bitwise**, e.g. `0b1100100` with bits
MSB→LSB: not-deterministic | build-failure | hash-mismatch | timeout.

```
$ nix-store --realise $(nix-instantiate ./test.nix)   # essentially what nix-build does
/nix/store/6gwmy5jcnwdlz6aqqhksz863f1l8xc2w-aterm-2.3.1
$ nix-store --read-log $(nix-instantiate ./test.nix)  # see build stdout/stderr
```

## `--query` / `-q` — display information about store paths

```
nix-store {--query | -q} {--outputs | --requisites | -R | --references | --referrers |
  --referrers-closure | --deriver | -d | --valid-derivers | --graph | --tree | --graphml |
  --binding name | -b name | --hash | --size | --roots} [--use-output] [-u] [--force-realise] [-f] paths...
```

**At most one query**; default is `--outputs`. Arguments may be symlinks from outside the
store — the query applies to the target. Modifiers:

- `--use-output` / `-u` — for store-derivation arguments, query the output path instead.
- `--force-realise` / `-f` — realise each argument first (see `--realise`).

Queries:

- `--outputs` — output paths the derivation will produce when built (default query).
- `--references` — immediate dependencies of the paths; for *all* deps use `--requisites`.
- `--requisites` / `-R` — the **closure** (all transitive dependencies) of the paths.
  - `--include-outputs` — also include existing output paths of store derivations + closures.
  - Deployment patterns: *source* = closure of the `.drv`; *binary* = closure of an output
    path; *cache* (both, incl. build-time-only deps) = closure of `.drv` + `--include-outputs`.
- `--referrers` — store paths currently referring to the given paths (reverse deps).
  **Caveat:** not constant — changes as paths are added/removed.
- `--referrers-closure` — all paths directly/indirectly dependent on the given paths.
- `--deriver` / `-d` — recorded deriver `.drv`; prints `unknown-deriver` if none/unknown.
  **Caveat:** may not exist locally (binary-cache substitution) — use `--valid-derivers`.
- `--valid-derivers` — `.drv` files supposed to produce the paths; may print nothing.
- `--graph` — references graph in Graphviz **dot** format (`.drv` ⇒ build-time graph,
  output path ⇒ runtime graph).
- `--tree` — references graph as nested ASCII tree; refs ordered by **descending closure
  size**; recurses into a path only on first encounter (prevents blowup).
- `--graphml` — references graph in GraphML format (same .drv-vs-output notes as `--graph`).
- `--binding <name>` / `-b <name>` — value of attribute/env var `name` of store derivations;
  error if the derivation lacks the attribute.
- `--hash` — SHA-256 hash of the NAR dump of the paths; stored in DB, so fast.
- `--size` — size in bytes of the `--dump` output; real disk usage may be higher.
- `--roots` — GC roots pointing directly/indirectly at the given paths.

Docs examples:

```
$ nix-store --query --requisites $(which svn)                    # runtime closure
$ nix-store --query --requisites $(nix-store -q --deriver $(which svn))  # build-time closure
$ nix-store --query --referrers $(nix-store -q --binding openssl $(nix-store -q -d $(which svn)))
$ nix-store --query --referrers-closure $(ldd $(which svn) | grep /libc.so | awk '{print $3}')
$ nix-store --query --graph ~/.nix-profile | dot -Tps > graph.ps # runtime graph of user env
$ nix-store --query --roots $(which svn)                         # GC roots reaching svn
```

## `--add` — add paths to the Nix store

```
nix-store --add paths...
```

Copies the given paths into the store and prints the resulting store paths on stdout
(`nix-store --add ./foo.c` → `/nix/store/m7lrha58ph6rcnv109yzx1nk1cj7k7zf-foo.c`).
**Caveat:** symlinks are **not dereferenced** — added as symlinks with the same target.

## `--add-fixed` — add paths using a given hashing algorithm

```
nix-store --add-fixed [--recursive] algorithm paths...
```

Like `--add`, but registers paths with the specified hash algorithm so the store path is
**identical to a fixed-output derivation's** — for sources gone from their public URL or
broken since the download expression was written. `--recursive` — recursive instead of
flat hashing mode, **required for directories**. Same symlink caveat as `--add`.

```
$ nix-store --add-fixed sha256 ./hello-2.10.tar.gz
/nix/store/8alrpdaasjd1x6g1fczchmzbpqm936a3-hello-2.10.tar.gz
```

## `--delete` — delete store paths

```
nix-store --delete [--ignore-liveness] paths...
```

Deletes paths **only if safe** — only when not reachable from any GC root, i.e. only what
`nix-store --gc` would also delete (`--delete` is a targeted `--gc`).

- `--ignore-liveness` — ignore reachability from roots; **still refuses** to delete if
  other store paths refer to (depend on) it. Failure looks like: `error: cannot delete
  path '/nix/store/…-mesa-6.4' since it is still alive`.

## `--dump` / `--restore` — NAR archives

```
nix-store --dump path        # path -> NAR on stdout
nix-store --restore path     # NAR on stdin -> path (must NOT already exist)
```

A NAR is like tar/zip but keeps only what Nix considers important: timestamps elided,
permissions dropped except the **execute bit** (store files are 444/555). NAR is
**canonical** (sorted dir entries; equal paths ⇒ identical archive), so its hash is a
content fingerprint — DB hashes (`--query --hash`) are SHA-256 of NAR dumps. Unlimited
filename lengths, 64-bit sizes; only regular files, dirs, symlinks (no device nodes).

## `--export` / `--import` — transfer store objects

```
nix-store --export paths...   # serialisation of store objects on stdout
```

`--import` reads the `--export` format on stdin and adds the objects to the store; paths
already present are ignored, and it **fails** if an imported path refers to a missing path.

- **Warning:** `--export` does **not** compute a closure — pass all closure paths
  yourself (`--query --requisites`) or import fails.
- Differs from `--dump`: a NAR does **not** contain the reference set of the path.
- For efficient closure transfer over SSH, use **`nix-copy-closure`**.

```
# airgapped deploy via USB stick
$ storePath=$(nix-build '' -I nixpkgs=channel:nixpkgs-unstable -A hello --no-out-link)
$ nix-store --export $(nix-store --query --requisites $storePath) | sudo dd of=/dev/usb
$ hello=$(sudo dd if=/dev/usb | nix-store --import | tail -1)   # on the offline machine
# import a closure file into a remote SSH store (--store selects the target)
$ nix-store --export $(nix-store --query --requisites $storePath) > hello.closure
$ nix-store --import --store ssh://alice@itchy.example.org < hello.closure
```

## `--gc` — garbage collection

```
nix-store --gc [--print-roots | --print-live | --print-dead] [--max-freed bytes]
```

Deletes all store paths **not reachable via filesystem references from a set of
"roots"**. Suboperations (print to stdout, delete nothing):

- `--print-roots` — the root set used by the collector.
- `--print-live` — all paths reachable from roots; deleting them would break consistency
  (installed apps could reference removed paths).
- `--print-dead` — everything not live.
- `--max-freed <bytes>` — keep deleting until at least `bytes` freed, then stop. Suffixes
  `K`, `M`, `G`, `T` = KiB/MiB/GiB/TiB.

Also influenced by nix.conf `keep-outputs` / `keep-derivations`. Prints total bytes freed
at completion or interruption.

```
$ nix-store --gc
8825586 bytes freed (8.42 MiB)
$ nix-store --gc --max-freed $((100 * 1024 * 1024))    # free at least 100 MiB
```

## `--optimise` — deduplicate via hard links

```
nix-store --optimise
```

Hard-links identical files across the store; typically frees **25–35%** of store size.
Only regular files and symlinks; "identical" = same **NAR serialisation** (same contents +
same executable-ness for files; same target for symlinks). Savings report on stderr at
completion/interruption; `-vv`/`-vvv` for progress.

```
$ nix-store --optimise
541838819 bytes (516.74 MiB) freed by hard-linking 54143 files;
114486 of 215894 files had equal contents
```

## `--read-log` / `-l` — print build log

```
nix-store {--read-log | -l} paths...
```

Prints what the builder wrote to stdout/stderr; for non-derivation paths the **deriver**
is used. Logs live in `/nix/var/log/nix/drvs`, but availability is **not guaranteed** —
substituted paths have no local log.

```
$ nix-store --read-log $(which ktorrent)
building /nix/store/dhc73...-ktorrent-2.2.1
...
```

## `--print-env` — dump a derivation's build environment

```
nix-store --print-env drvpath
```

Prints the derivation's environment in shell-evaluable form; the builder's command-line
arguments land in the variable `_args`.

```
$ nix-store --print-env $(nix-instantiate '' -A firefox)
export src; src='/nix/store/plpj...-firefox-12.0.source.tar.bz2'
export _args; _args='-e /nix/store/9krl...-default-builder.sh'
```

## `--dump-db` / `--load-db` — back up / migrate the Nix database

```
nix-store --dump-db [paths...]    # full DB dump to stdout (or only the subset for paths)
nix-store --load-db               # read a --dump-db dump on stdin, load into DB
```

Useful for backups and migrating database schemas. `--load-db` expects an **empty** Nix
store. Like `--export`, pass **all closure paths yourself** when dumping a subset.

## `--verify` — check database/store consistency

```
nix-store --verify [--check-contents] [--repair]
```

Verifies internal consistency of the Nix DB and DB↔store consistency; inconsistencies are
**automatically repaired** (they usually come from non-Nix tools touching store/DB, or
Nix bugs). Options:

- `--check-contents` — SHA-256 every valid path vs the hash stored at build time; prints
  modified paths. **Quite slow on large stores.**
- `--repair` — redownload valid paths missing from the store, or (with `--check-contents`)
  modified; see `--repair-path` caveats.

## `--verify-path` — check specific paths' contents

```
nix-store --verify-path paths...
```

Compares the given paths' contents against their hashes in the DB; prints a warning per
changed path. **Exit status: 0 = unchanged, 1 = something changed.**

```
$ nix-store --verify-path $(nix-store --query --requisites $(which svn))  # svn + deps
```

## `--repair-path` — re-download paths from substituters

```
nix-store --repair-path paths...
```

Repairs by **redownloading** from substituters; no substitutes ⇒ no repair. **Warning:**
a small window exists where the old path is moved aside before the new one is in place;
interrupting mid-repair can leave the system **broken** (e.g. glibc). The common
`--repair` flag carries the same warning.

```
$ nix-store --verify-path /nix/store/dj7a...-glibc-2.13
path `/nix/store/dj7a...-glibc-2.13' was modified!  expected hash `2db57...', got `481c5...'
$ nix-store --repair-path /nix/store/dj7a...-glibc-2.13   # fetching path ...
```

## `--register-validity` — mark existing paths valid in the DB

```
nix-store --register-validity [--reregister] [--hash-given]
```

Reads serialised metadata for store objects from **stdin** and registers them valid —
catches the DB up with the file system when the paths already exist. **Low-level /
internal use**; main case: registering a closure inside a NixOS install image or chroot.
Input — one record per store object:

```
path
nar-hash            (only with --hash-given; base-16 SHA-256 of the NAR serialisation)
nar-size            (only with --hash-given; NAR size in bytes)
deriver             (empty line if unknown)
number-of-references
reference-1
...
reference-n
```

Without `--hash-given` the hash/size lines are omitted and Nix computes them.

- `--reregister` — register even if already marked valid (else already-valid objects are
  skipped).
- `--hash-given` — expect hash+size in the input instead of computing them.
- **Caveats:** input typically generated by `exportReferencesGraph`; only the textual
  format is understood (**structured-attrs JSON is not accepted**). Builder export files
  contain no hashes ⇒ use *without* `--hash-given`. Caller must provide a **complete
  closure**.

## `--serve` — serve the store over stdin/stdout (SSH)

```
nix-store --serve [--write]
```

Gives Nix store access over stdin/stdout; intended for a **restricted SSH user**.

- `--write` — allow the client to request realisation of derivations: the host acts as a
  **remote builder**.

```
# authorized_keys line turning a host into a build server
command="nice -n20 nix-store --serve --write" ssh-rsa AAAAB3NzaC1yc2EAAAA...
```

## `--generate-binary-cache-key` — signing key pair

```
nix-store --generate-binary-cache-key key-name secret-key-file public-key-file
```

Generates an **Ed25519** key pair for a signed binary cache. Three mandatory args: key
name (e.g. `cache.example.org-1`; clients look keys up by it — convention: cache hostname
+ incrementing suffix, bumped on revocation), secret key file, public key file.

## Flags gone from the Nix 2.36 pages (present in older manuals)

The 2.36 pages no longer document: `--backup` (use `--dump`/`--restore` or
`--export`/`--import`), `--query --registered` / `--owner` / `--log-file` / `--file` /
`--depth` / `--valid-path`, `--use-query-graph`, `--optimise --print-booleans`,
`--register-validity --trusted`.

- **Gotchas:** needs exactly one operation flag; at most one `--query` subquery. stdout =
  results, stderr = diagnostics. `--export` needs an explicit closure (`--query
  --requisites`). `--delete` refuses live paths. `--deriver` may be bogus; prefer
  `--valid-derivers`. Build failure exits 100/101/102/104 (OR'd with `-k`);
  `--verify-path` exits 1 on change.
