# Nix Release History (Milestones, 0.5 → 2.36.1)

Distilled from the Nix 2.36 manual release notes (`/tmp/nix-manual/bundles/10-release-notes.md`); bugfix noise omitted.

## 0.x (2003–2010)
- 0.6: parallel/distributed builds. 0.13: nested-attr sugar, >4GiB NARs. 0.16: evaluator 3–8× faster, `build-cores`.
- **0.11 (2007)**: secure multi-user store, `nix-copy-closure`, `''`-string indent stripping, SHA-256 default in `nix-prefetch-url`, auto chroot builds, `nix-store --optimise`.

## 1.x (2012–2017)
- **1.0**: SQLite DB, optional Boehm GC, `NIX_PATH`/`-I` + `<...>`, preliminary multiple outputs.
- **1.2**: **binary caches** (manifest substituters die), `outputs` usable, `nix-worker`→`nix-daemon`, xz NARs, immutable bit dropped.
- 1.6/1.10: `nix-shell` (was `--run-env`), integer operators; perf primops. **1.7**: experimental signed caches, `--check`, `${}` attr names, `toJSON`.
- **1.8**: `trusted-users`/`allowed-users`, HTTPS cache, `nix-store --serve`, build users as root. **1.9**: stable signed caches (breaks 1.7 format), tarball URLs in `-I`/`nix-build`, `fetchTarball`, `nix-shell` shebangs, `restrict-eval`, `passAsFile`.
- **1.11**: SHA-512 FODs, `build-repeat`, chroot→"sandbox". 1.11.10: seccomp blocks setuid binaries.

## 2.0 (2018-02) — new CLI, store URIs, security
- New **`nix` command** (build/run/search/copy/repl/verify/log/edit/eval etc.) replacing `nix-*`: consistent installables, nix.conf options as flags (`--no-foo`), pervasive `--json`.
- **Store URIs**: local/daemon/auto (no `NIX_REMOTE`), http(s)://, file://, s3://, ssh://, **ssh-ng://**; chroot stores (physical ≠ logical `/nix/store`).
- Security: signature storage/propagation, `secret-key-files`/`trusted-public-keys` (OpenSSL signing gone), signed substitutions required, sandbox `/build`, `--pure-eval`; renames `binary-caches`→`substituters` etc. (old kept), `max-jobs=auto`, HTTP/2, netrc, `min-free`/`max-free` auto-GC, `builders` in nix.conf, `diff-hook`, plugins.
- Language: **floats**, `placeholder`, eval-time `fetchGit`/`fetchMercurial`, `builtins.path`, `__structuredAttrs`; Perl dependency removed.
- **Removed**: nix-push/pull/generate-patches, bsdiff/bspatch, copy-from-other-stores, failed-build caching.

## 2.1–2.3 (2018–2019)
- 2.1: `bitAnd/Or/Xor`, `fromTOML`, `concatMap`, `mapAttrs`; S3 `endpoint`.
- 2.2: `outputChecks`, local `requiredSystemFeatures` + `system-features`, **sandbox default-on (Linux)**, `nix doctor`, **SRI hashes**.
- 2.3: BSD file locks, `max-jobs`=1, `isPath`/`hashFile`, `-L`, `--no-net`, `post-build-hook`.

## 2.4 (2021-11) — flakes
- **`experimental-features`** gate introduced: `nix-command`, **flakes**, experimental **content-addressed store**, recursive-nix, `no-url-literals`. Old `nixpkgs.hello` syntax dropped; no more source tarballs.
- Commands: `nix develop`/`print-dev-env`, `shell` (old `run` renamed; new `run` = apps), `nix flake *`, `registry`, **`nix profile`** (replaces nix-env; one-way manifest upgrade), `store make-content-addressable|diff-closures`, `daemon`; `--eval-store`, `dummy://`, flake **eval-cache**.
- Builtins: `fetchTree` (git/hg/github/gitlab/tarball/path fetchers), `getFlake`, `floor`/`ceil`; `./${x}` paths.
- 2.5: GC no longer blocks builds; `groupBy`. 2.6: `zipAttrsWith`; `nix store copy-log`. 2.7: flake outputs → `packages.<sys>.default` renames. 2.8: `nix fmt`, `fetchClosure`, **impure derivations** (`__impure`). 2.9: **`--debugger`**/`builtins.break`, `installable^outputs` (`^dev`/`^*`), `--print-out-paths`.

## 2.10–2.19 (2022–2023)
- 2.10: repl installables (`repl-flake` exp), `traceVerbose`.
- 2.12: `auto-allocate-uids`, `uid-range`, exp `use-cgroups`.
- 2.13: **`repeat`/`enforce-determinism` removed**; flake refs in old CLI. 2.14: `unsafeDiscardReferences` (exp; stable 2.18).
- 2.15: `.drv` installable magic **removed** (use `^`); `nix derivation add`; `show-derivation`→`nix derivation show`; `describe-stores` removed. 2.16: `max-substitution-jobs`=16. 2.17: mutable tarball flake URLs via immutable redirect.
- 2.18: `outputOf` (**`dynamic-derivations`** exp), `parseFlakeRef`/`flakeRefToString`, `--valid-derivers`.
- 2.19: `#! nix` shebangs, `flakeref#attr` root form, `convertHash`, `fetch-tree`/`verified-fetches` exp; `nix flake lock` vs `update` split (`--recreate-lock-file`/`--update-input` **removed**); `nix store add` (add-file/add-path deprecated).

## 2.20–2.29 (2024 → 2025-05)
- 2.20: `eval-system`, **`mounted-ssh-ng://`**, `nix config show|check` renames, `nix hash convert` (`hash to-*` deprecated), base32→**nix32**.
- 2.21: **CVE-2024-27297** (FD-passing sandbox escape), `--arg-from-file`/`--arg-from-stdin`, store names may start with `.`.
- 2.22: `repl-flake` removed; `nix eval` prints drvs as `.drv`.
- 2.23: **`builtins.warn`** (+`abort-on-warn`/`debugger-on-warn`), drv JSON `hashAlgo`/`method` split, `fetchTree` shallow git default.
- 2.24: CVE-2024-38531 build-dir hardening; `nix-shell $dir` prefers shell.nix; repl `:doc` doc comments; unit prefixes in settings; `pipe-operators` exp; Meson build starts.
- 2.25: `NIX_{CACHE,CONFIG,DATA,STATE}_HOME`; integer overflow = error; `fsync-store-paths`.
- 2.26: **relative path flake inputs** (`path:./foo`, lock bump); local registries ignored when locking.
- 2.27: Git LFS, **BLAKE3** (`blake3-hashes` exp).
- 2.28: backport release off 2.27 (RFC 132): C++ headers `nix/...` prefix + `NIX_*` macros; C API `nix_flake_init_global` removed.
- 2.29: pretty JSON (`--no-pretty`), C API flake lock/load, `connect-timeout`=5s, S3 STS profiles, `?secret-keys=` multi-signing, `nix formatter build|run`.

## Notable 2.30–2.36 specifics
- **2.30**: `build-dir` no longer `$TMPDIR` → `$NIX_STATE_DIR/builds` (sandbox escape); `__json` structured-attrs hack deprecated; `nix profile install`→**`add`**; `--eval-profiler flamegraph` (+`--eval-profile-file`/`--eval-profiler-frequency`); `json-log-path`; `trace-import-from-derivation`; `nix flake archive --no-check-sigs`; eval value 24→16B; incomplete-closure mixed build/substitute **removed**.
- **2.31**: `build-cores=0` auto-detects; store URIs `user@host:port` + RFC6874 `%25` zone ids; eval-cache SQLite **WAL** (v6); `nix flake prefetch-inputs`; `warn-short-path-literals`; SHA-256 git hashing (exp).
- **2.32**: daemon protocol <18 (pre-2.0) **dropped**; drv JSON uses store-path basenames; C API lazy accessors (`nix_get_attr_byname_lazy`…); `narinfo-compression`/`ls-compression`/`log-compression`; **`external-builders`** (exp); `nix flake check` skips substitutable drvs.
- **2.33**: `nix registry resolve`; `nix flake clone` any input; threaded `revCount` (`shallow=true` skips); `stringLength` O(1); S3 via libcurl SigV4/aws-crt-cpp (`multipart-upload/-threshold/-chunk-size`; `?versionId`, `?storage-class`); `nix path-info --json` wants **`--json-format`** (1 legacy; 2: basenames, `storeDir`, `version`, object `ca`) — bare `--json` deprecated; drv JSON **v4** (`{version,derivations}`, `inputs.{srcs,drvs}`; v≤3 unreadable).
- **2.34**: Rust **nix-installer** beta (+ uninstall); `no-url-literals` stabilised → **lints** `lint-url-literals`, `lint-short-path-literals` (replaces deprecated `warn-short-path-literals`), `lint-absolute-path-literals` (`ignore|warn|fatal`); `nix store roots-daemon` + `use-roots-daemon` (needs `local-overlay-store` exp); `nix-nswrapper` unprivileged daemon; `ignore-gc-delete-failure`; `narinfo-cache-meta-ttl`; mTLS caches (`?tls-certificate=`, `?tls-private-key=`); S3 virtual-hosted default (`addressing-style`); C API breaking: `NIX_TYPE_FAILED`, primop errors sticky unless `NIX_ERR_RECOVERABLE`, `nix_store_copy_path`.
- **2.35**: **lazy flake sources** (hash without store copy; ~2×); FreeBSD **jail sandbox**; `http3`; mimalloc; lazy `revCount`; retry settings `filetransfer-retry-{attempts,delay,delay-rate-limited,max-delay,jitter}` (`download-attempts` alias; per-substituter `?retry-*`; `Retry-After`); **daemon socket per chroot store** (`nix daemon --socket-path`, `unix://<path>` client URL); SCP-like git URLs; `nix store delete --skip-alive/--also-referrers`; `getFlake` accepts paths; **CA rework**: realisations keyed `.drv^out`, deep entries removed, `realisations/`→`build-trace-v2/`, `nix realisation`→**`nix store build-trace`**, structured sigs (`--json-format 3`); self-ref NAR hash fix → **CA paths from 2.17–2.34 differ from 2.35+**; async `post-build-hook`; zstd multi-frame + `parallel-compression` default for zstd.
- **2.36.0**: installer + **static binaries** on releases.nixos.org (multi-user only); **daemon workers exec `nix-daemon --stdio`** instead of fork: `--force-trusted`/`--force-untrusted`/`--default-trust`/`--process-ops` + `daemon-trust-override` **stabilised**; nix.conf read without daemon restart; cgroup controllers `cpu,memory,io,pids`; build cgroups `nix-build@…`; Darwin GC roots via libproc; `nix version --json`; `nix run/search/bundle` auto-call functions; `impersonate-linux-26` **removed**; stricter `nix eval --write-to`; `.` ref in hg checkout → `hg+file:`; bare `s3?endpoint=host:port` deprecated; **`builder-rpc-v0`** (dynamic-derivations: builders create+register store objects), `nix store add --scan`, `nix store build-trace delete`; C API `nix_get_derivation`, `nix_value_auto_call_function`.
- **2.36.1**: FD-leak fixes (`--stdio`, `--serve`), libcurl 8.24 compat.

## Cross-cutting rollup
- Store types: 2.0 local/daemon/auto/http/file/s3/ssh/ssh-ng · 2.4 `dummy://` · 2.20 `mounted-ssh-ng://` · 2.35 `unix://<socket>` · 2.34 overlay stores (`local-overlay-store` exp).
- Exp features (gate since 2.4): nix-command, flakes, ca-derivations, recursive-nix (2.4) · uid-range, use-cgroups (2.12) · discard-references (2.14→2.18) · dynamic-derivations (2.18) · fetch-tree, verified-fetches (2.19) · repl-flake (2.10→gone 2.22) · pipe-operators (2.24) · blake3-hashes (2.27) · external-builders (2.32) · builder-rpc-v0 (2.36).
- Renames: nix-worker→nix-daemon (1.2) · binary-caches→substituters (2.0) · show-derivation→derivation show (2.15) · show-config→config show, base32→nix32 (2.20) · profile install→add (2.30) · realisation→build-trace (2.35).
