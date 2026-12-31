# Nix 2.36 — nix.conf settings, environment variables, file locations

Source: Nix 2.36 manual bundle `06-config-env.md` (`conf-file.md`, `env-common.md`,
`files/*.md`); proxy/`NIX_SSL_CERT_FILE` install flow from bundle 01, `NIX_BUILD_CORES`
math from bundle 07. All 134 settings captured. `(E:x)` = needs experimental feature
`x`; `(d:old)` = deprecated alias. Integer settings accept `K M G T` suffixes
(×2^10…2^40): `min-free = 1M` = `1048576`.

## nix.conf loading order (later wins)
1. System `nix.conf` in config dir `${sysconfdir}/nix` (usually `/etc/nix`; Windows
   `%PROGRAMDATA%\nix\conf`), dir overridden by `NIX_CONF_DIR`. NOT forwarded to the
   daemon (assumed already loaded there).
2. `NIX_USER_CONF_FILES` (`:`-sep Unix / `;` Windows): paths loaded in **reverse** order.
   Else user config dir `nix.conf` + (Unix) `nix/nix.conf` under each `XDG_CONFIG_DIRS`.
3. `NIX_CONFIG` contents act as an extra config file (newline-separated settings).

Format: `name = value` lines, `#` comments, `include <path>` relative to current file
(missing = error; `!include` ok). Unknown options = warning, ignored. List settings:
`extra-` prefix appends (`substituters = a b` + `extra-substituters = c d` ⇒ `a b c d`).
CLI: every setting has a flag (`--max-jobs 16`; bools `--keep-failed`/`--no-keep-failed`;
unknown flag = error); `--option name value` = file form (unknown = warning). With the
daemon, `store`, `diff-hook`, `run-diff-hook` work only in nix.conf.

## All nix.conf settings (134, alphabetical)

| setting | default | meaning |
|---|---|---|
| `abort-on-warn` | `false` | `builtins.warn` throws instead of logging (stack trace); env `NIX_ABORT_ON_WARN=1` |
| `accept-flake-config` | `false` | accept flake-supplied settings w/o prompt (E:flakes) |
| `access-tokens` | empty | space-sep `host=token` (host may carry path prefix, `github.com/org=t`); GitLab: `PAT:…`/`OAuth2:…` |
| `allow-dirty` | `true` | allow dirty Git/Hg trees as inputs |
| `allow-dirty-locks` | `false` | lock dirty inputs by NAR hash — local testing only (E:flakes) |
| `allow-import-from-derivation` | `true` | allow IFD; `false` ⇒ eval errors even if path already built |
| `allow-new-privileges` | `false` | Linux: builders may gain privs (setuid/file-caps: sudo, ping) |
| `allow-symlinked-store` | `false` | stop complaining about symlink components in store path |
| `allow-unsafe-native-code-during-evaluation` | `false` | enable `builtins.importNative`, `builtins.exec` |
| `allowed-impure-host-deps` | empty | host prefixes derivations may access (primarily Darwin) |
| `allowed-uris` | empty | URI prefixes allowed under `restrict-eval` (equal/subpath/same-scheme) |
| `always-allow-substitutes` | `false` | ignore `allowSubstitutes` derivation attr |
| `allowed-users` | `*` | users allowed to connect to daemon; `@group`; trusted-users always |
| `auto-allocate-uids` | `false` | allocate build UIDs (from 872415232 Linux/56930 macOS) vs build-users-group (E:auto-allocate-uids) |
| `auto-optimise-store` | `false` | auto-hardlink identical store files (else `nix-store --optimise`) |
| `bash-prompt` | empty | PS1 in `nix develop` shells |
| `bash-prompt-prefix` | empty | prefix prepended to PS1 in `nix develop` |
| `bash-prompt-suffix` | empty | suffix appended to PS1 in `nix develop` |
| `build-dir` | empty | override per-store `build-dir` for all stores |
| `build-hook` | `nix __build-remote` | remote-build helper, custom stdio protocol over stdio; don't change lightly |
| `build-hook-kill-timeout` | `500` | ms to wait for build hooks on interrupt before SIGKILL |
| `build-poll-interval` | `5` | seconds between lock polls |
| `build-users-group` | machine-specific | group of nixbld build accounts (`nixbld` as root; empty = build under caller/daemon uid — unsafe w/ untrusted daemon); one build per account; store mode 1775 |
| `builders` | machine-specific | remote machines, `;`/newline-sep; `@/etc/nix/machines` = read file. Per line (1st required, `-` = default): ssh-uri, systems, ssh-key, max-par, speed-factor, supported-feats, required-feats, base64-hostkey. `max-jobs=0` ⇒ remote only; remote needs SSH + nix in PATH |
| `builders-use-substitutes` | `false` | remote builders use their own substituters (saves uploads) |
| `commit-lock-file-summary` | empty | commit summary for lockfile updates (E:flakes) (d:commit-lockfile-summary) |
| `compress-build-log` | `true` | bzip2 logs in `/nix/var/log/nix/drvs` (d:build-compress-log) |
| `connect-timeout` | `15` | curl connect timeout s; 0 = no limit |
| `cores` | `0` | sets builder env `NIX_BUILD_CORES`; 0 = detect all cores; job count separate (`max-jobs`) (d:build-cores) |
| `debugger-on-trace` | `false` | w/ `--debugger`: `trace`/`traceVerbose` (if `trace-verbose`)/`warn` enter debugger |
| `debugger-on-warn` | `false` | w/ `--debugger`: `builtins.warn` enters debugger |
| `diff-hook` | empty | absolute path to diff program; args: prev-result, current-result, drv, scratch (only w/ `--keep-failed`); output → daemon log; needs `run-diff-hook`; daemon: nix.conf only |
| `download-buffer-size` | `1048576` | internal curl download buffer bytes |
| `download-speed` | `0` | max transfer rate kB/s; 0 = unlimited |
| `eval-attrset-update-layer-rhs-threshold` | `16` | max rhs attrset size using compact linked-list rep in `//`; 0 = off; advanced tuning |
| `eval-cache` | `true` | flake eval cache (same flake version not re-evaluated; not intermediate results) |
| `eval-profile-file` | `nix.profile` | where evaluation profile is saved |
| `eval-profiler` | `disabled` | `flamegraph` = stack sampling, folded output |
| `eval-profiler-frequency` | `99` | sampling Hz; 0 = sample every call |
| `eval-system` | empty | value of `builtins.currentSystem` w/o changing locally-buildable types (cross-eval) |
| `experimental-features` | empty | enabled features; list after table |
| `external-builders` | empty | JSON `[{"systems":[…],"program":…,"args":[…]}]`; program + args get JSON build-env doc appended |
| `extra-platforms` | machine-specific | extra runnable system types (i686 on x86_64; x86_64-darwin on aarch64-darwin w/ Rosetta); build systems may ignore it |
| `fallback` | `false` | build from source if substitute fails (≡ `--fallback`) (d:build-fallback) |
| `filetransfer-retry-attempts` | `5` | retries on transient errors (conn, 408/429, most 5xx; not 401/403/404/407/410) (d:download-attempts) |
| `filetransfer-retry-delay` | `100` | initial retry delay ms, doubles per attempt |
| `filetransfer-retry-delay-rate-limited` | `5000` | initial delay ms for 429/503; larger `Retry-After` honored |
| `filetransfer-retry-jitter` | `true` | random 0..delay wait ("full jitter"); off = deterministic (tests) |
| `filetransfer-retry-max-delay` | `60000` | backoff ceiling ms (not server `Retry-After`) |
| `filter-syscalls` | `true` | block setuid/setgid file creation, ACL/xattr writes in builders |
| `flake-registry` | `https://channels.nixos.org/flake-registry.json` | global registry path/URI; empty disables (E:flakes) |
| `fsync-metadata` | `true` | sync metadata writes (`/nix/var/nix/db`) |
| `fsync-store-paths` | `false` | `fsync()` store paths before registering |
| `gc-reserved-space` | `8388608` | bytes GC keeps free |
| `hashed-mirrors` | empty | try `mirror/<algo>/<hash>` before original URL for hash-addressed fetches |
| `http-connections` | `25` | max parallel TCP connections; 0 = unlimited (d:binary-caches-parallel-connections) |
| `http2` | `true` | enable HTTP/2 |
| `http3` | `false` | try HTTP/3 (QUIC), auto-fallback; needs libcurl w/ HTTP/3 |
| `id-count` | `8388608` | # UIDs/GIDs for dynamic allocation |
| `ignore-try` | `false` | w/ `--debugger`, don't break on exceptions inside `tryEval` |
| `ignored-acls` | `security.csm security.selinux system.nfs4_acl` | ACLs to ignore (unremovable even by root) |
| `impure-env` | empty | `name=value` passed to fixed-output builders (trusted + `impureEnvVars`); proxies, tokens (E:configurable-impure-env) |
| `json-log-path` | empty | file/unix socket for JSON log records (`internal-json`, no `@nix ` prefix); no concurrent writers |
| `keep-build-log` | `true` | write logs to `/nix/var/log/nix/drvs` (read: `nix-store -l`) (d:build-keep-log) |
| `keep-derivations` | `true` | GC keeps .drv of non-garbage paths; whole-store GC only (d:gc-keep-derivations) |
| `keep-env-derivations` | `false` | store drv in user env so build-time deps survive until generation deleted; sticky (d:env-keep-derivations) |
| `keep-failed` | `false` | keep scratch dirs of failed builds |
| `keep-going` | `false` | continue other builds after a failure |
| `keep-outputs` | `false` | GC keeps outputs of non-garbage derivations incl. build-time-only deps (d:gc-keep-outputs) |
| `lint-absolute-path-literals` | `ignore` | `/abs` + `~/` literals: `ignore`/`warn`/`fatal` |
| `lint-short-path-literals` | `ignore` | `foo/bar` literals (not `./`-prefixed): `ignore`/`warn`/`fatal` |
| `lint-url-literals` | `ignore` | unquoted `http://foo` literals (deprecated syntax): `ignore`/`warn`/`fatal` |
| `log-lines` | `25` | log tail lines shown on build failure |
| `max-build-log-size` | `0` | builder stdout/stderr byte cap (killed above); 0 = unlimited (d:build-max-log-size) |
| `max-call-depth` | `10000` | function call depth limit |
| `max-free` | `9223372036854775807` | `min-free`-triggered GC stops at this much free (default = all garbage) |
| `max-jobs` | `1` | parallel local builds (`-j`); `auto` = nproc; 0 = remote only; `preferLocalBuild` always local (d:build-max-jobs) |
| `max-silent-time` | `0` | max s builder emits no output; 0 = none; `--max-silent-time` (d:build-max-silent-time) |
| `max-substitution-jobs` | `16` | parallel substitutions; <1 ⇒ 1 (d:substitution-max-jobs) |
| `min-free` | `0` | GC during build until this many bytes free in /nix/store; 0 disables |
| `min-free-check-interval` | `5` | seconds between free-space checks |
| `nar-buffer-size` | `33554432` | max in-memory NAR size before disk spill |
| `narinfo-cache-meta-ttl` | `604800` | TTL s for cache metadata (`/nix-cache-info`) |
| `narinfo-cache-negative-ttl` | `3600` | TTL s for not-found queries; 0 = force refresh; wipe `~/.cache/nix/binary-cache-v*.sqlite*` |
| `narinfo-cache-positive-ttl` | `2592000` | TTL s for found-path queries; lower for caches that GC often |
| `netrc-file` | `/dummy/netrc` | curl netrc (`machine`/`login`/`password`); default `$NIX_CONF_DIR/netrc`; absolute only, `~` not resolved |
| `nix-path` | machine-specific | lookup paths (`builtins.nixPath`/`findFile`); overridden by `NIX_PATH` then `--nix-path`, extended by `-I`/`--extra-nix-path`; defaults: `$HOME/.nix-defexpr/channels`, `nixpkgs=$NIX_STATE_DIR/profiles/per-user/root/channels/nixpkgs`, root channels dir; empty if restricted, `[ ]` if pure |
| `nix-shell-always-looks-for-shell-nix` | `true` | false = pre-2.24 behavior (shell.nix only in cwd); to be removed |
| `nix-shell-shebang-arguments-relative-to-script` | `true` | false = pre-2.24 (shebang paths relative to cwd not script dir); to be removed |
| `plugin-files` | empty | dlopen'd plugins (`nix_plugin_entry()` / static init) registering primops/stores/commands/settings; dir = load files non-recursively; ABI must match Nix |
| `post-build-hook` | empty | program after each build (not substitutes); sync, runs as root via daemon; env `DRV_PATH`, `OUT_PATHS`; hook fail = halt further builds; trusted-only |
| `pre-build-hook` | empty | program w/ drv (+sandbox dir) that may print `extra-sandbox-paths` lines |
| `preallocate-contents` | `false` | preallocate files when writing objects of known size |
| `print-missing` | `true` | print what needs building/downloading |
| `pure-eval` | `false` | block `currentSystem`/`currentTime`/`nixPath`/`storePath` + undeclared fs/net; every fetch needs locked rev or hash |
| `require-drop-supplementary-groups` | `false` | fail if supplementary groups can't be dropped (true when root); false = weaker sandbox |
| `require-sigs` | `true` | non-content-addressed paths need trusted-key signature |
| `restrict-eval` | `false` | eval confined to `builtins.nixPath` files + `allowed-uris` |
| `run-diff-hook` | `false` | enable `diff-hook` execution; daemon: nix.conf only |
| `sandbox` | `true` (false off Linux) | isolated builds (Linux private PID/mount/network/IPC/UTS ns; fixed-output keeps net); `relaxed` = skip sandbox for fixed-output/`__noChroot`; needs root; Linux+macOS (d:build-use-chroot, build-use-sandbox) |
| `sandbox-build-dir` | `/build` | Linux: build dir inside sandbox, backed by host `build-dir` |
| `sandbox-dev-shm-size` | `50%` | Linux: tmpfs size for `/dev/shm` in sandbox (mount(8) size format) |
| `sandbox-fallback` | `true` | disable sandboxing when kernel refuses |
| `sandbox-paths` | empty | extra bind-mounts; `target=source`; trailing `?` = skip if absent; store sources drag closure (d:build-chroot-dirs, build-sandbox-paths) |
| `secret-key-files` | empty | private keys signing local paths (`nix-store --generate-binary-cache-key`) |
| `show-trace` | `false` | stack trace on eval errors |
| `ssl-cert-file` | machine-specific | CA bundle for https; default first existing of `/etc/ssl/certs/ca-certificates.crt`, `/nix/var/nix/profiles/default/etc/ssl/certs/ca-bundle.crt`; env overrides |
| `stalled-download-timeout` | `300` | s without data ⇒ cancel download |
| `start-id` | `872415232` | first UID/GID for dynamic allocation |
| `store` | `auto` | store URL for most ops; env `NIX_REMOTE` overrides |
| `substitute` | `true` | use binary substitutes at all (d:build-use-substitutes) |
| `substituters` | `https://cache.nixos.org/` | stores to fetch instead of build; priority lower-wins (cache.nixos.org = 40); non-trusted callers limited to `trusted-substituters` (d:binary-caches) |
| `sync-before-registering` | `false` | `sync()` before registering a path as valid |
| `system` | `x86_64-linux` | host platform; with `extra-platforms` gates local builds; compile-time default; common: x86_64/aarch64/i686/armv6l/armv7l-linux, x86_64/aarch64-darwin |
| `system-features` | machine-specific | matched vs `requiredSystemFeatures`; auto: `kvm`, `apple-virt`; always: `nixos-test`, `benchmark`, `big-parallel`; `ca-derivations`/`recursive-nix` if feature on; `uid-range` Linux + auto-allocate-uids |
| `tarball-ttl` | `3600` | s fresh before ETag recheck (`fetchurl`/`fetchTarball`/`fetchGit`/`fetchMercurial`/NIX_PATH); cache `$XDG_CACHE_HOME/nix/tarballs`; 0 = always recheck |
| `timeout` | `0` | max builder s; 0 = none; `--timeout` (d:build-timeout) |
| `trace-function-calls` | `false` | vomit-level enter/exit trace per call; `contrib/stack-collapse.py` → flamegraph |
| `trace-import-from-derivation` | `false` | log warning when Nix performs an IFD |
| `trace-verbose` | `false` | `builtins.traceVerbose` traces its first argument |
| `trust-tarballs-from-git-forges` | `true` | rev-pinned forge tarballs locked w/o `narHash` |
| `trusted-public-keys` | `cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=` | trusted signing keys; path accepted if signed / `require-sigs=false` / store `trusted=true` / content-addressed (d:binary-cache-public-keys) |
| `trusted-substituters` | empty | stores unprivileged users may enable via `substituters` (d:trusted-binary-caches) |
| `trusted-users` | `root` | extra daemon rights (custom substituters, unsigned imports); `@group`; ≈ root access (warning) |
| `upgrade-nix-store-path-url` | `https://github.com/NixOS/nixpkgs/raw/master/nixos/modules/installer/tools/nix-fallback-paths.nix` | latest-Nix store paths file for `nix upgrade-nix` |
| `use-case-hack` | `false` | macOS hack for filename case collisions |
| `use-cgroups` | `false` | Linux: builds in cgroups (auto-required for `uid-range` feature) |
| `use-registries` | `true` | resolve flake refs via registries (E:flakes) |
| `use-sqlite-wal` | `true` | SQLite WAL mode |
| `use-xdg-base-directories` | `false` | XDG layout: `~/.nix-profile`→`$XDG_STATE_HOME/nix/profile`, `~/.nix-defexpr`→`…/defexpr`, `~/.nix-channels`→`…/channels`; migrate with `mv`; may break tools |
| `user-agent-suffix` | empty | appended to HTTP User-Agent |
| `warn-dirty` | `true` | warn about dirty Git/Hg trees |
| `warn-large-path-threshold` | `0` | warn copying path whose NAR > this bytes; 0 off, 1 = all |
| `warn-short-path-literals` | `false` | deprecated — use `lint-short-path-literals = warn` |

`experimental-features` values (20): `auto-allocate-uids`, `blake3-hashes`,
`ca-derivations`, `cgroups`, `configurable-impure-env`, `dynamic-derivations`,
`external-builders`, `fetch-closure`, `fetch-tree`, `flakes`, `git-hashing`,
`impure-derivations`, `local-overlay-store`, `mounted-ssh-store`, `nix-command`,
`parse-toml-timestamps`, `pipe-operators`, `read-only-local-store`, `recursive-nix`,
`verified-fetches`.

## Environment variables

Config loading: `NIX_CONF_DIR` (system config dir), `NIX_USER_CONF_FILES` (user config
files, reverse order), `NIX_CONFIG` (inline settings, newline-sep).

Store/state:
- `NIX_REMOTE` — overrides `store` setting; `daemon` = build under daemon uid.
- `NIX_STORE_DIR` — store location; Unix default `/nix/store` (compile-time), Windows `%PROGRAMDATA%\nix\store`.
- `NIX_STATE_DIR` — state dir; Unix default `/nix/var/nix`, Windows `%PROGRAMDATA%\nix\state`; holds `db/`, `profiles/per-user/…`; local/daemon/mounted-ssh stores have per-store overrides.
- `NIX_LOG_DIR` — log dir; default `/nix/var/log/nix` Unix, `%PROGRAMDATA%\nix\log` Windows.
- `NIX_DAEMON_SOCKET_PATH` — daemon unix socket; default `daemon-socket/socket` in state dir.
- `NIX_IGNORE_SYMLINK_STORE=1` — tolerate symlink components in store path (prefer `mount -o bind` on Linux).
- `TMPDIR` — temp/build scratch root; default `/tmp`.

Evaluator/build:
- `NIX_PATH` — `:`-sep lookup-path entries; overrides `nix-path` setting, itself overridden by `--nix-path`; extended by `-I`; empty ⇒ resolution always fails. Example `export NIX_PATH=/home/eelco/Dev:nixos-config=/etc/nixos`.
- `NIX_SHOW_STATS=1` — print eval statistics (values allocated etc.).
- `NIX_COUNT_CALLS=1` — print function call counts (profiling).
- `GC_INITIAL_HEAP_SIZE` — initial Boehm GC heap bytes; default 384 MiB; low = less RAM, more GC overhead.
- `NIX_BUILD_CORES` — set BY Nix in the builder from `cores` (0 ⇒ total cores); Nixpkgs passes `-j${NIX_BUILD_CORES}`; peak processes = `max-jobs` × `NIX_BUILD_CORES` (overselling degrades perf).
- `NIX_ABORT_ON_WARN=1` — ≡ `abort-on-warn = true`.
- `NIX_SSL_CERT_FILE` > `SSL_CERT_FILE` — CA bundle override for https (precedence over `ssl-cert-file` search locations); export before installer for MITM proxies and in shell rc; with daemon configure `/etc/nix/nix.conf` too.
- `http_proxy https_proxy ftp_proxy all_proxy no_proxy` (+ uppercase) — installer detects them and writes `/etc/systemd/system/nix-daemon.service.d/override.conf` so nix-daemon inherits; for fixed-output builds use `impure-env`/`impureEnvVars`.
- post-build-hook env: `DRV_PATH` (built drv), `OUT_PATHS` (space-sep outputs).

User dirs: `NIX_CONFIG_HOME` / `NIX_STATE_HOME` / `NIX_CACHE_HOME` override per-user
config/state/cache dirs. Defaults: Unix XDG `$XDG_CONFIG_HOME/nix` (`~/.config`),
`$XDG_STATE_HOME/nix` (`~/.local/state`), `$XDG_CACHE_HOME/nix` (`~/.cache`); Windows
`%APPDATA%\nix\config`, `%LOCALAPPDATA%\nix\state`, `%LOCALAPPDATA%\nix\cache`. Legacy
commands (`nix-env`, `nix-channel`) keep `$HOME` dotfiles unless
`use-xdg-base-directories=true`; new (experimental) commands use proper dirs.
`XDG_CONFIG_DIRS` (default `/etc/xdg`) also searched for `nix/nix.conf`.

Misc: `IN_NIX_SHELL` = `pure`|`impure` inside `nix-shell`. NOT documented in 2.36
(pre-2.4 legacy vars, don't rely): `NIX_DATA_DIR`, `NIX_BUILD_HOOK` (setting exists, env
var not), `NIX_PREFETCHED_BUILDS`, `NIX_IGNORE_SIGHUP`, `NIX_AUTO_RUN`,
`NIX_OS_EXTRA_ENV`, `NIX_REMOTE_STORE`, `NIX_DEBUG` (appears only in a `nix-shell
--command` example, not a documented feature).

## Files

Channels:
- Channel symlinks (nix-channel keeps them as a profile):
  `$XDG_STATE_HOME/nix/profiles/channels` (regular users);
  `$NIX_STATE_DIR/profiles/per-user/root/channels` (root).
- Subscriptions list (`<url> <name>` per line): `~/.nix-channels`, or
  `$XDG_STATE_HOME/nix/channels` w/ `use-xdg-base-directories=true`.

Default Nix expression (what `nix-env` uses with no expression given):
`~/.nix-defexpr` (or `$XDG_STATE_HOME/nix/defexpr` w/ XDG option). Rules:
- file → loaded as expression.
- dir with `default.nix` → that file.
- dir without → all entries combined into attrset keyed by entry name; subdirs without
  `default.nix` recurse, intermediate names skipped in attr paths.
- Result: attrset → used as-is; function → called with `{ }`.
- `manifest.nix` always ignored here.
User channel link: `~/.nix-defexpr/channels` → channels dir above (so channels appear as
attributes); multi-user installs may also have `~/.nix-defexpr/channels_root`.

Profiles:
- Dir: `$XDG_STATE_HOME/nix/profiles` (users), `$NIX_STATE_DIR/profiles/per-user/root` (root).
- Versioning: *path* → *path*`-`*N*`-link` → `/nix/store/…-profile` (symlink tree:
  `bin/`, `share/…` → package files, + manifest file). Each `-link` is a GC root.
- Manifests per generation: `manifest.nix` (`nix-env`), `manifest.json` (`nix profile`, experimental).
- User profile link: `~/.nix-profile` (or `$XDG_STATE_HOME/nix/profile` w/ XDG option) →
  `profiles/profile` (users) / `$NIX_STATE_DIR/profiles/per-user/root/profile` (root).
  `PATH` must include `<link>/bin`; installer sets it (skipped if XDG option enabled).

`manifest.nix` (nix-env): list, one attrset per installed package, copying derivation
attrs `meta` (description, license, platforms, position, broken/unfree/unsupported…),
`name`, `out.outPath`, `outPath`, `outputs`, `system`, `type = "derivation"` — used for
querying/updating the profile.

`manifest.json` (nix profile): `{version: 1, elements: […]}`; per element:
`originalUrl` (flake ref the user gave; reused by `nix profile upgrade`), `uri` (locked
ref it resolved to), `attrPath` (flake output attr after default prefixes, e.g.
`legacyPackages.x86_64-linux.zoom-us`), `storePaths`, `active` (false = kept in store but
not symlinked into profile).
