# nix-env (classic) — manipulate/query Nix user environments

Source: Nix 2.36 manual, `nix-env(1)` + per-operation pages.

`nix-env` *operation* [*options*] [*arguments…*] — manages *user environments*: a synthesised view of programs available to a user (profile = symlinks into the Nix store). Exactly one operation per invocation. Operations: `--install`, `--upgrade`, `--uninstall`, `--set`, `--set-flag`, `--query`, `--switch-profile`, `--list-generations`, `--delete-generations`, `--switch-generation`, `--rollback`. Offline help: `man nix-env-<op>` or `nix-env --help --<op>`.

## Package sources

Attribute set of derivations from: default Nix expression (`~/.nix-defexpr`, or `$XDG_STATE_HOME/nix/defexpr` with `use-xdg-base-directories=true`); a file via `--file`; a profile via `--from-profile`; a function taking the default expression via `--from-expression`; a store path.
Default-expression loading: file → Nix expression; dir with `default.nix` → that file; dir without → each child becomes an attribute (recursed; intermediate dir names not in attribute paths); result set = expression, result function = called with `{}`. `manifest.nix` always ignored. `nix-channel` symlinks channels into `~/.nix-defexpr/channels` (multi-user: also `channels_root`).

## Profiles & files

- Profile dir: `$XDG_STATE_HOME/nix/profiles` (regular users) / `$NIX_STATE_DIR/profiles/per-user/root` (root).
- Layout: `profile` → `profile-N-link` → store path; each version is a GC root; contains `bin/` symlinks + `manifest.nix` (nix-env) / `manifest.json` (nix profile).
- User profile link: `~/.nix-profile` (or `$XDG_STATE_HOME/nix/profile` with XDG setting). `PATH` must include `~/.nix-profile/bin`; installer does this unless XDG base dirs enabled. Legacy commands use `$HOME` dotfiles unless `use-xdg-base-directories=true`.

## Selection syntax (arguments)

Derivation symbolic name splits at the first dash **not followed by a letter**: `name` = part before it, `version` = rest. `apache-httpd-2.0.48` → name `apache-httpd`, version `2.0.48`; `firefox.*` → name `firefox.*`, version ``.
Argument name parts are **case-sensitive extended regular expressions** matched against derivation `name` parts; optional `-version` suffix (omitted = any version). Patterns:
- `firefox` — any version; `firefox-32.0` — exact version.
- `gtk\\+` — `+` must be regex-escaped and shell-escaped.
- `'.*zip.*'` — substring match (`'*zip*'` is wrong: `*` is a quantifier).
- `'.*(firefox|chromium).*'` — alternation. `'.*'` matches everything (default for most commands).
Attribute selection: `--attr`/`-A` treats args as attribute paths `a.b.c` (dots; array indices allowed, e.g. `foo.3.bar`) — faster and unambiguous vs. regex names. Find paths via `nix-env --query --available --attr-path`.

## Operations

### nix-env --install | -i *args…* [{-b}] [{-A}] [--from-expression] [-E] [--from-profile *path*] [-P] [-r] [--priority *n*]
Creates a new user-environment generation: current profile generation + store paths from *args*. Arg mapping: default = names in default Nix expression; `-A` = attribute paths; `--from-profile *path*` = copy by symbolic name from another profile; `--from-expression`/`-E` = args are Nix functions called with the default expression (unambiguous when names collide); literal store paths (.drv → realised, non-.drv → realised/installed directly).
Name-conflict resolution: among derivations with the same `name` (e.g. `gcc-3.3.6` vs `gcc-4.1.1`), highest `meta.priority` wins (lower number = higher priority; default 5); ties by highest version. Force both: name them with versions (`nix-env -i gcc-3.3.6 gcc-4.1.1` — probably causes a user-env collision!). All outputs installed unless `meta.outputsToInstall` lists a subset. `--priority *n*` overrides priority (useful for store paths, which carry none).
Options:
- `--prebuilt-only` / `-b` — only derivations with a registered substitute; never build from source.
- `--preserve-installed` / `-P` — keep installed derivations whose name matches an installed one (two versions of same package usually clash on file names; not always).
- `--remove-all` / `-r` — remove everything first; equals `-e '.*'` first but in a single transaction.
Examples:
```
nix-env -iA gcc40mips ; nix-env -iA xorg.xorgserver
nix-env -i gcc-3.3.2          # installs 3.3.2, uninstalls 3.1 (no -P)
nix-env -f ~/foo.nix -i '.*'  # all derivations in foo.nix
nix-env -i --from-profile /nix/var/nix/profiles/foo gcc
nix-env -i /nix/store/…-gcc-3.4.3.drv   # store derivation
nix-env -i /nix/store/…-gcc-3.4.3       # output path
nix-env -f ./foo.nix -iE 'f: (f {system = "i686-linux";}).subversionWithJava'
nix-env -f '' -iA hello --dry-run       # shows downloads vs. builds
nix-env -f https://github.com/NixOS/nixpkgs/archive/nixos-14.12.tar.gz -iA firefox
```

### nix-env --upgrade | -u *args* [--lt|--leq|--eq|--always] [{-b}] [{-A}] [--from-expression] [-E] [--from-profile *path*] [-P]
New generation where installed store paths with newer versions in *args* are replaced. No newer version → left untouched (not an error); *args* matching nothing installed → not an error. Same name→store-path mapping as `--install`; multiple same-symbolic-name candidates → highest version.
Version comparison: split name into package + version (first non-letter-followed dash); version split into number/letter components (`3.3.1pre5` → [3,3,1,"pre",5]), compared lexicographically; both-numeric → integer compare; empty < number; `pre` < other components; strings < numbers; else case-sensitive string compare. Examples: `2.3.1 > 2.3a`, `2.3pre1 < 2.3`, `2.3pre3 < 2.3pre12`, `2.3a < 2.3c`, `2.3pre1 < 2.3q`.
Flags:
- `--lt` — only strictly newer (default).
- `--leq` — also same-version (for "synchronising" with the expression).
- `--eq` — only same-version (rebuild against newer deps after a Nixpkgs release).
- `--always` — same or lower allowed (can effectively downgrade).
- `-b`, `-P` — as install.
Examples:
```
nix-env -uA nixpkgs.gcc                 # upgrading `gcc-3.3.1' to `gcc-3.4'
nix-env -u nixpkgs.pan                  # no updates → nothing happens
nix-env -u gcc-3.3.2 --always           # downgrade-style match on name
nix-env -u                              # upgrade everything (match name sans version)
```
NOTE: the 2.36 manual has no `--constrain`, `--update-all` or `--check-links` for nix-env (legacy/unrelated options).

### nix-env --uninstall | -e *drvnames…*
New generation with store paths named *drvnames* removed (regex names, see selection).
```
nix-env -e gcc
nix-env -e '.*'    # remove everything
```

### nix-env --query | -q *names…* [--installed|--available] [-s] [-P] [--no-name] [-c] [--system] [--drv-path] [--out-path] [--description] [--meta] [--xml] [--json] [-b] [-A *attr-path*]
Shows info about installed store paths (`--installed`, default) or derivations available in the active Nix expression (`--available`/`-a`); only those whose symbolic name matches *names*; sorted by `name`.
Source selectors: `--installed` (current generation of active profile); `--available` / `-a`.
Output selectors (combinable, printed in the order listed here; name column shown unless `--no-name`):
- `--xml` — root `<items>`, one `<item>` per derivation, fields as attributes.
- `--json` — JSON for tooling.
- `--prebuilt-only` / `-b` — only packages with a registered substitute (quick installs).
- `--status` / `-s` — 3-char status: 1st `I`=installed in current generation; 2nd `P`=present in store (else must be built); 3rd `S`=substitute available.
- `--attr-path` / `-P` — attribute path for `-A` selection; **only works with `--available`**.
- `--no-name` — suppress the `name` column.
- `--compare-versions` / `-c` — installed vs available (or reverse with `--available`); extra column: `<` newer available/installed; `=` *v* at most same; `>` *v* only older; `- ?` none.
- `--system` — `system` attribute. `--drv-path` — store-derivation path. `--out-path` — output path.
- `--description` — one-line from `meta.description`.
- `--meta` — all meta attributes; **only with `--xml` or `--json`**.
Examples:
```
nix-env -q                          # installed
nix-env -qa                         # available
nix-env -qa --status                # -P- firefox-1.0.7 / --S GConf… / IP- ORBit2…
nix-env -f ./foo.nix -qa            # available in foo.nix
nix-env -q --compare-versions
nix-env -qa '.*zip.*'
nix-env -qa '.*(firefox|chromium).*'
nix-env -f https://github.com/NixOS/nixpkgs/archive/master.tar.gz -qa
```

### nix-env --set *drvname*
Modifies the **current generation** so it contains exactly the named derivation and nothing else.
```
nix-env -p /nix/var/nix/profiles/browser --set firefox
```

### nix-env --set-flag *name* *value* *drvnames*
Changes meta attributes of installed packages; affects nix-env/user-env behaviour:
- `priority` — resolves filename clashes (user-env build script symlinks the higher-priority = lower-number package's file; e.g. gcc-vs-binutils `bin/ld`).
- `keep=true` — package is never upgraded/replaced by `nix-env -u`.
- `active=false` — disable: no symlinks generated, but package stays in profile (not GC-able); `true` re-enables.
```
nix-env --set-flag keep true firefox
nix-env --set-flag priority 5 binutils && nix-env --set-flag priority 10 gcc
# two active firefox versions collide; fix:
nix-env --set-flag active false firefox && nix-env -P -i firefox-2.0.0.11
```

### Generation management

- `nix-env --list-generations` — list generations of active profile with creation dates; marks current: `98  2004-02-06 16:24:33   (current)`. Switchable via `--switch-generation`.
- `nix-env {--switch-generation | -G} *generation*` — make generation N current: repoint `profile` → `profile-N-link`. Fails if generation doesn't exist. `nix-env -G 42` → `switching from generation 50 to 42`.
- `nix-env --rollback` — switch to "previous" generation = highest number **lower** than current, if any. Convenience wrapper over list-generations + switch-generation. `error: no generation older than the current (91) exists` when none.
- `nix-env --delete-generations *generations*` — delete generations of current profile. Spec forms:
  - explicit numbers (`3 4 8`) — deleting the current generation is not allowed;
  - `old` — all except current. **WARNING: deletes older AND newer than current** (rollbacks make "current ≠ latest" possible);
  - `Nd` (`30d`) — everything older than N days, except the most recent of those (keeps rollback within the period);
  - `+N` (`+5`) — keep last N generations plus any newer than current. With current=30 and gens 20–32, `+5` deletes 20–25.
  Periodically delete old generations: profiles are GC roots, so unreachable-from-profile deletion of old generations is what makes `nix-store --gc` effective.

### nix-env --switch-profile | -S *path*
Makes *path* the active profile: repoints `~/.nix-profile` → *path*. `nix-env -S ~/my-profile`.

## Options common to all nix-env operations (may not always have an effect)

- `--file` / `-f` *path* — active Nix expression for `-i`, `-u`, `-q --available`; default `~/.nix-defexpr`. `http(s)://` = tarball URL with a single top-level dir containing `default.nix`.
- `--profile` / `-p` *path* — active profile (sequence of generations; one current).
- `--dry-run` — for `-i`, `-u`, `-e`, `-G`, `--delete-generations`, `--rollback`: print what would be done; also lists which paths will be substituted (downloaded) vs built from source.
- `--system-filter` *system* — restrict derivations to platform *system* (default: any).

## Common Nix CLI options (accepted by nix-env)

`--help`; `--version`; `-v/--verbose` (repeatable: 0 errors, 1 default/informational, 2 talkative, 3 chatty, 4 debug, 5 vomit; diagnostics → stderr only); `--quiet` (inverse, repeatable); `--log-format raw|internal-json|bar|bar-with-logs`; `-Q/--no-build-output` (builder output still logged under `prefix/nix/var/log/nix`); `-j/--max-jobs *n*` (`auto`=CPUs; 0 = never build locally, force remote); `--cores` (NIX_BUILD_CORES; 0 = all); `--max-silent-time`; `--timeout`; `-k/--keep-going`; `-K/--keep-failed` (keep build dir, path printed); `--fallback` (substitute fails → build from source; off by default); `--readonly-mode` (no Nix DB; most ops fail); `--arg *name* *value*` (Nix-expr arg to functions — e.g. `nix-env -iA pkg --arg system \"i686-freebsd\"`; evaluator auto-calls functions whose args all have defaults); `--arg-from-file *name* *path*`; `--arg-from-stdin *name*`; `--argstr *name* *value*` (string variant); `-A/--attr *attrPath*`; `--eval-store *store-url*`; `-E/--expr` (nix-instantiate/nix-build/nix-shell only); `-I/--include *path*` (search-path entry; beats `nix-path` and `NIX_PATH`); `--impure` (allow mutable paths/repos); `--option *name* *value*` (override nix.conf setting); `--repair` (redownload/rebuild corrupted paths; slow, hashes whole closure).

## Environment

`NIX_PROFILE` — profile location; defaults to target of `~/.nix-profile`, else `/nix/var/nix/profiles/default`. Also honoured: `NIX_CONF_DIR`, `NIX_USER_CONF_FILES`, `NIX_CONFIG`, `NIX_STORE_DIR`, `NIX_STATE_DIR`, `NIX_LOG_DIR`, `NIX_DAEMON_SOCKET_PATH`, `NIX_REMOTE`, `NIX_IGNORE_SYMLINK_STORE`, `TMPDIR`, `NIX_PATH` (colon-separated search path; overrides `nix-path`; empty = lookups always fail), `NIX_SHOW_STATS`, `NIX_COUNT_CALLS`, `NIX_CONFIG_HOME`/`NIX_STATE_HOME`/`NIX_CACHE_HOME`, `IN_NIX_SHELL`.

## Warnings / gotchas from the docs

- `--delete-generations old` removes generations *newer* than current too — not just older.
- Deleting the current generation is not allowed by number.
- Profiles are GC roots: without deleting generations, `nix-store --gc` can't reclaim anything.
- `--attr-path` only works with `--available`; `--meta` only with `--xml`/`--json`.
- Two versions of one package in a generation usually collide (`-P` + `--set-flag active false` is the workaround).
- Regex metacharacters in names need escaping (`gtk\\+`); `*` alone is invalid — prefix with `.`.
- `--priority` matters when multiple same-name derivations match: lower `meta.priority` value wins, then higher version.
- `--repair` and `--fallback` are slow / resource-heavy; not defaults.
