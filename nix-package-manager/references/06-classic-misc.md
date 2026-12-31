# Nix Classic Commands — Misc Utilities (Nix 2.36 manual)

From official Nix 2.36 command-ref (bundle 04c): nix-build, nix-shell, nix-instantiate,
nix-channel, nix-collect-garbage, nix-copy-closure, nix-hash, nix-prefetch-url, nix-daemon,
shared common options (opt-common), and channels/profiles/manifest file formats.
*Classic* (pre-flake) commands, distinct from the experimental unified `nix` CLI
(`nix-build` ≠ `nix build`, `nix-shell` ≠ `nix shell`). Manual "Utilities" index = these
utilities (+ nix-env, nix-store); "Main Commands" = new `nix` CLI; "Experimental Commands"
may change/be removed.

## Shared common options (opt-common)

Accepted by most classic commands:
- `--verbose`/`-v` (repeatable) verbosity 1 default, 2 talkative, 3 chatty, 4 debug, 5 vomit — diagnostics only ever on stderr; `--quiet` (repeatable) inverse, 0 = errors only. `--help`/`--version` self-explanatory.
- `--log-format` *fmt* — `raw`|`internal-json` (msg field may change across releases)|`bar`|`bar-with-logs`.
- `--print-build-logs`/`-L` — full build logs on stderr (listed under new-CLI common options; accepted broadly).
- `--no-build-output`/`-Q` — don't echo builder stdout/stderr (always logged under `prefix/nix/var/log/nix` anyway). `--max-jobs`/`-j` *n* — parallel jobs; `auto`=#CPUs; default 1 via `max-jobs` setting; `0` = build only on remote builders.
- `--cores` — sets `NIX_BUILD_CORES` for builders; 0 = all cores.
- `--max-silent-time` *s* — kill silent builder; 0 = none. `--timeout` *s* — max build time; 0 = unlimited.
- `--keep-going`/`-k` — keep building independent outputs after a failure. `--keep-failed`/`-K` — keep failed build's temp dir (path printed).
- `--fallback` — if substituting from a binary cache fails, build from source. `--readonly-mode` — don't open the Nix DB; most ops fail.
- `--arg` *name* *value* — call functions met during eval with a Nix-expression value (nix-env/instantiate/shell/build); string values are Nix literals, escape the quotes. `--argstr` *name* *value* — same but plain string (`--argstr system i686-linux`). `--arg-from-file` *name* *path* / `--arg-from-stdin` *name* — pass file/stdin contents as arg.
- `--attr`/`-A` *attrPath* — dotted attr path of the top-level expr (`xorg.xorgserver`); array indices allowed (`foo.3.bar`).
- `--eval-store` *url* — store where eval artifacts (`.drv` + inputs) go. `--expr`/`-E` — args are Nix expressions, not files (instantiate/build/shell).
- `-I`/`--include` *path* — add lookup-path entry; beats `nix-path` config and `NIX_PATH`; repeatable. `--impure` — allow mutable paths/repos. `--option` *name* *value* — override one nix.conf setting. `--repair` — redownload/rebuild corrupted store paths (slow: hashes whole closure). `--store` *url* — operate on another store (daemon, ssh://, https cache…).

Shared env (abridged): `NIX_CONF_DIR`, `NIX_USER_CONF_FILES`, `NIX_CONFIG` (config);
`NIX_STORE_DIR`, `NIX_STATE_DIR`, `NIX_LOG_DIR`, `NIX_REMOTE` (overrides `store`),
`NIX_DAEMON_SOCKET_PATH`, `NIX_IGNORE_SYMLINK_STORE=1` (allow symlinked /nix/store; prefer bind
mount), `TMPDIR`; `NIX_SHOW_STATS=1`, `NIX_COUNT_CALLS=1`, `GC_INITIAL_HEAP_SIZE` (384 MiB);
`NIX_PATH` — colon search path, overrides `nix-path` config, extended by `-I`, empty ⇒ lookups
always fail; `IN_NIX_SHELL=pure|impure`. Legacy commands keep `$HOME` dotfiles
(`~/.nix-profile`, `~/.nix-defexpr`, `~/.nix-channels`) unless `use-xdg-base-directories=true`
(new CLI always XDG); overrides `NIX_CONFIG_HOME`/`NIX_STATE_HOME`/`NIX_CACHE_HOME`.

## nix-build — build a Nix expression

`nix-build [paths…] [--arg n v] [--argstr n v] [-A attrPath] [--no-out-link] [--dry-run] [-o outlink]`
- Builds derivations from *paths* (default `./default.nix`); symlinks result(s) into cwd as `result`, `result-2`, … ; `http(s)://` path = tarball URL with one top-level dir holding `default.nix`.
- Wrapper around `nix-instantiate` + `nix-store --realise`: unlisted options go to the latter, `--arg`/`-A` to the former.
- **Caveat**: the result is a GC root only while its symlink exists; deleting/renaming `result` unroots it.

Options:
- `--no-out-link` — no symlink; output NOT a GC root (collectable by `nix-store --gc`). `--dry-run` — show what would be built/fetched. `--out-link`/`-o` *outlink* — rename the `result` symlink.

Build-failure exit codes (1xx; with `-k`, OR-combined bits: 0 timeout, 1 hash mismatch,
2 build failure, 3 not-deterministic): `100` generic, `101` timeout, `102` hash mismatch
(`outputHash`), `104` not deterministic (check mode).

```
$ nix-build '<nixpkgs>' -A firefox             # ./result
$ nix-build '<nixpkgs>' -A openssl.all         # result, result-bin, result-man (no suffix for out)
$ nix-build --expr 'with import <nixpkgs> { }; runCommand "foo" {} "echo bar > $out"'
```

## nix-shell — interactive shell from a Nix expression

`nix-shell [--arg n v] [--argstr n v] [-A attrPath] [--command cmd] [--run cmd] [--exclude re] [--pure] [--keep name] {--packages|-p pkgs… | path}`
- Builds the *dependencies* of the derivation, not the derivation; starts shell with the derivation's env vars set and `$stdenv/setup` sourced.
- Default *path*: `shell.nix` if present else `default.nix`; `http(s)://` = tarball with top-level `default.nix`. `shellHook` attr runs after `$stdenv/setup` (never in regular builds) — shell-only init, e.g. export tokens.
- Unlisted options → `nix-store --realise`; `--arg`/`-A` → `nix-instantiate`.

Options:
- `--command` *cmd* — run in **interactive** shell; implicit `exit` appended (end with `return` to stay in). `--run` *cmd* — same but **non-interactive** (Ctrl-C kills shell).
- `--exclude` *regexp* — skip deps whose store path matches; repeatable.
- `--pure` — nearly cleared env (keeps `HOME`, `USER`, `DISPLAY`, …); `--keep` *name* re-adds vars. Caveat: the shell binary comes from `NIX_BUILD_SHELL` / bashInteractive via NIX_PATH, so even `--pure` isn't fully reproducible.
- `--packages`/`-p` *pkgs…* — env containing Nixpkgs attrs (`nix-shell -p libjpeg openjdk`); also accepts full Nix expressions (`-p 'git.override { withManual = false; }'`); honors `-I`/`NIX_PATH` for the Nixpkgs revision.
- `-i` *interpreter* — chained interpreter; `#!` scripts only. Env: `NIX_BUILD_SHELL` — interactive shell; default bashInteractive from NIX_PATH, else `PATH` bash.

```
$ nix-shell '<nixpkgs>' -A pan          # inside: eval ${configurePhase:-configurePhase} runs (overridable) phases
$ nix-shell -p pan -I nixpkgs=https://github.com/NixOS/nixpkgs/archive/<rev>.tar.gz
```

As `#!`-interpreter (self-contained scripts):
```
#! /usr/bin/env nix-shell
#! nix-shell -i python3 --packages python3 python3Packages.prettytable
```
- Later `#! nix-shell` lines add options (merged); `-i` can't ride on the `/usr/bin/env` line (most OSes allow one `#!` arg). Quote embedded Nix: `--packages 'terraform.withPlugins (p: [ p.openstack ])'`. Pin Nixpkgs with `-I nixpkgs=https://…/<rev>.tar.gz`.
- Own deps via expression: `#! nix-shell deps.nix -i python` (deps.nix = `runCommand "dummy" { buildInputs = [ … ]; } ""`).
- Script filename is passed as first arg to the `-i` interpreter. `#! nix-shell` lines may sit inside block comments where `#` isn't a comment (JS, PHP, Erlang).

## nix-instantiate — expressions → .drv / eval / parse

`nix-instantiate [--parse | --eval [--strict] [--raw|--json|--xml]] [--read-write-mode] [--arg n v] [-A attrPath] [--add-root path] [-E] files…`
`nix-instantiate --find-file files…`
- Evaluates each *file* (default `./default.nix`; `-` = stdin); top-level must be derivation/list/set of derivations; prints `.drv` paths.
- `--parse` — print AST as a Nix expression. `--eval` — print the value; `.drv`s hashed and discarded (not written). **Caveat**: printed Nix can re-evaluate differently (printing ambiguity); `--xml` is unambiguous; experimental `nix eval` is nicer for humans.
- `--strict` (with `--eval`) — recursively force nested list elements/attrs (normally lazy). **Caveat**: can non-terminate on infinite structures.
- `--raw` — result must be string; print verbatim (no quotes/newline). `--json` / `--xml` — print value as JSON / XML AST (schema = `toXML` builtin).
- `--find-file` — resolve names in the Nix search path (`NIX_PATH`) to absolute paths (`nixpkgs/default.nix` → `/home/alice/nixpkgs/default.nix`).
- `--add-root` *path* — create symlink GC root (per nix-store's option; old companion `--indirect` no longer documented in 2.36).
- `--read-write-mode` — eval in read/write mode so features needing instantiation work (slower; otherwise output may contain uninstantiated store paths).

```
$ nix-instantiate test.nix; nix-store --realise $(nix-instantiate test.nix)
$ nix-instantiate -E 'with import <nixpkgs> { }; hello'   # == nix-instantiate '<nixpkgs>' -A hello
$ nix-instantiate --eval --strict --xml -E '{ x = {}; }'  # forces x
```

## nix-channel — manage channels
`nix-channel {--add url [name] | --remove name | --list | --update [names…] | --list-generations | --rollback [gen]}`
Channels = remote Nix expressions with easy "latest version": official channels
(channels.nixos.org), subscribed list, contents, search path (`-I`/`NIX_PATH`). **Caveat**: channel
state is external to expressions ⇒ hurts reproducibility; pin with `fetchurl`/`fetchTarball`/`fetchGit` or `-I`.

- `--add` *url* [*name*] — subscribe; *name* = URL's last component minus `-stable`/`-unstable`. **Caveat**: does NOT download — run `--update`. URL must be a dir with `nixexprs.tar.gz`; tarball's top dir must have `default.nix`.
- `--remove` *name* / `--list` — unsubscribe / show subscribed name+URL.
- `--update` [*names*…] — download expressions, new profile generation. **Caveat**: downloads cached; tune `--tarball-ttl`/`tarball-ttl`.
- `--list-generations` — like `nix-env --profile …/per-user/$USER/channels --list-generations`. `--rollback` [*gen*] — undo last update (or restore a generation).

```
$ nix-channel --add https://channels.nixos.org/nixpkgs-unstable   # name: nixpkgs
$ nix-channel --update && nix-shell -p hello --run hello
$ nix-channel --rollback    # generation 483 → 482
```

## nix-collect-garbage — delete unreachable store objects

`nix-collect-garbage [--delete-old|-d] [--delete-older-than period] [--max-freed bytes] [--dry-run]`
- Mostly an alias of `nix-store --gc` (delete unreachable store objects); `--dry-run` inherited from it (show, don't delete).
- `--delete-old`/`-d` — first delete all old profile generations (= `nix-env --delete-generations old` per profile), then GC.
- `--delete-older-than` *period* — like above but only generations older than e.g. `30d`, except those active then. `--max-freed` *bytes* — stop after freeing ≥ *bytes* (`K`/`M`/`G`/`T` = KiB…TiB).
- **Caveats**: deleting generations kills rollback; may affect other users' profiles. Profiles searched: default profile dirs + legacy `$NIX_STATE_DIR/profiles[/per-user]` (unstable, migration-only). Example: `nix-collect-garbage -d`.

## nix-copy-closure — copy closures over SSH

`nix-copy-closure [--to|--from] [--gzip] [--include-outputs] [--use-substitutes|-s] [-v] [user@]machine[:port] paths…`
- Computes closure of *paths*, copies only paths missing on target, via SSH.
- `--to` (default) local→remote; `--from` remote→local. `--gzip` — compress stream. `--include-outputs` — also copy outputs of store derivations in the closure.
- `--use-substitutes`/`-s` — target fetches what it can from its substituters (e.g. cache.nixos.org); rest copied over SSH (good when source↔target slow, target↔cache fast).
- Env: `NIX_SSHOPTS` — extra `ssh` options.
- **Caveats**: connects twice (query missing paths, then dump) ⇒ may prompt auth twice — use `ssh-agent`. Remote store is configured statically on the remote; local `--store` only picks the local store. Old `--sign`/`--trusted-user` (and `--include-contents`) no longer appear in the 2.36 manual.

```
$ sp="$(nix-build '<nixpkgs>' -A hello --no-out-link)"; nix-copy-closure --to alice@host "$sp"
$ sp="$(nix-instantiate --eval --raw '<nixpkgs>' -A hello.outPath)"
nix-copy-closure --from alice@host "$sp" && "$sp"/bin/hello
```

## nix-hash — hash a path / convert hash bases

`nix-hash [--flat] [--base32] [--truncate] [--type algo] path…`
`nix-hash [--to-base16|--to-base32|--to-base64|--to-sri] [--type algo] hash…`
- Hashes the NAR serialisation of a path (dirs/symlinks OK): `nix-hash path` ≡ `nix-store --dump path | md5sum`. Default md5, hex output. `--flat` — hash raw file contents instead (regular files only; matches md5sum/sha1sum).
- Output encodings: `--base16` (default), `--base32` (Nix32 — usable in Nix expressions), `--base64`, `--sri` (`algo-base64`).
- `--truncate` — truncate hashes >160 bits to 160 bits.
- `--type` *algo* — `blake3`|`md5`|`sha1`|`sha256`|`sha512`.
- `--to-base16`/`--to-base32`/`--to-base64`/`--to-sri` — convert existing hash (no hashing).

```
$ nix-hash --type sha1 --to-sri e4fd8ba5…  # sha1-5P2Lpfe76upazon+ECVVNs1g2rY=
```

## nix-prefetch-url — download, print hash, add to store

`nix-prefetch-url url [hash] [--type algo] [--print-path] [--unpack] [--name name]`
- Downloads *url*, prints its hash, stores it as `hash-baseName` (baseName = last URL component);
  `fetchurl` uses the same store name, so its download isn't redundant. With *hash*: no download if
  the store already has it; error on mismatch. Hash prints in Nix32 (base-16 for `--type md5`);
  `--print-path` adds the store path after the hash.

Options:
- `--type` *algo* — `blake3`|`md5`|`sha1`|`sha256`(default)|`sha512`. `--print-path` — also print store path.
- `--unpack` — unpack tarball/zip into store; hash usable with Nixpkgs `fetchzip`/`fetchFromGitHub`.
- `--executable` — set executable bit. `--name` *name* — override store name (when URL basename has invalid chars).

```
$ nix-prefetch-url ftp://ftp.gnu.org/pub/gnu/hello/hello-2.10.tar.gz   # → Nix32 sha256
$ nix-prefetch-url --unpack --print-path https://github.com/NixOS/patchelf/archive/0.8.tar.gz
```

## nix-daemon — multi-user daemon

`nix-daemon` — required for multi-user installs; runs builds/store operations for unprivileged
users. Socket: `$NIX_STATE_DIR/daemon-socket/socket` (`NIX_DAEMON_SOCKET_PATH` overrides).

## File formats

Channels:
- Channel dir (a profile managed by nix-channel): `$XDG_STATE_HOME/nix/profiles/channels` (users) / `$NIX_STATE_DIR/profiles/per-user/root/channels` (root). Subscribed list: `~/.nix-channels` (XDG: `$XDG_STATE_HOME/nix/channels`) — one `<url> <name>` per line.

Default Nix expression (`nix-env` default source): `~/.nix-defexpr` (XDG: `$XDG_STATE_HOME/nix/defexpr`).
- File → Nix expression. Dir with `default.nix` → that. Dir without → every file/subdir merged into one attrset keyed by name (dirs without default.nix recursed, their names skipped in attr paths). Result: attrset used as-is; function called with `{}`. `manifest.nix` ignored there. User channel link `~/.nix-defexpr/channels` → channel profile, exposing channels as attributes; multi-user may also have `channels_root`.

Profiles (nix-env / nix profile): `$XDG_STATE_HOME/nix/profiles` (users) / `$NIX_STATE_DIR/profiles/per-user/root` (root).
- Versioned: `profile` → `profile-N-link` → /nix/store path; **every one of these symlinks is a GC root**. Store path = symlink tree (`bin/`, `share/…`) + manifest file. User link `~/.nix-profile` (XDG: `$XDG_STATE_HOME/nix/profile`); `PATH` needs `~/.nix-profile/bin`.

manifest.nix (nix-env): Nix list, one entry per installed package carrying derivation attrs
`meta`, `name`, `out`/`outPath`, `outputs`, `system`, `type = "derivation"` (used for querying/updating).
manifest.json (nix profile, experimental): `{ "version": 1, "elements": [...] }`; per package:
`originalUrl` (flake ref as typed, used by `nix profile upgrade`), `uri` (locked ref), `attrPath`
(flake output attr after default prefixes), `storePaths`, `active` (false = kept in store, not linked).
