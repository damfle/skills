# Nix 2.36 new CLI — miscellaneous commands (store/hash/nar/key/registry/profile/misc)

Source: Nix 2.36 manual, `command-ref/new-cli/nix3-*` (bundle `05b-new-cli-2.md`, 50 pages).
Every page carries the banner: **"This program is experimental and its interface is subject to
change."**

Coverage = the 50 pages of this bundle. The sibling `07-new-cli-flake-profile-build.md` has the
installables syntax, `nix help-stores` / store URLs, and the main commands (`build`, `run`, `fmt`,
`path-info`, `develop`, `eval`, `repl`, `log`, `search`, `why-depends`, `bundle`, `daemon`,
`nix flake …`, `nix profile add|list|upgrade`, `nix registry add|pin`, `nix derivation show`,
`nix formatter build|run`, `nix env shell`, `nix store build-trace info`).

## Shared option blocks

- **Logging**: `--debug`, `--log-format raw|internal-json|bar|bar-with-logs`,
  `--print-build-logs`/`-L` (build logs on stderr), `--quiet`, `--verbose`/`-v`.
- **Misc global**: `--help`, `--offline` (no substituters; downloaded files up-to-date),
  `--option name value` (override one `nix.conf` setting; see `man nix.conf` for CLI overrides),
  `--refresh` (downloaded files out-of-date), `--version`.
- **Common evaluation** (profile/flake pages): `--arg name expr`, `--argstr name string`,
  `--arg-from-file name path`, `--arg-from-stdin name`, `--debugger` (interactive env on eval
  failure), `--eval-store url` (where `.drv`s + their inputs land), `--impure` (mutable
  paths/repos), `--include`/`-I path` (repeatable; beats `nix-path` and `NIX_PATH`),
  `--override-flake orig resolved`; sometimes `--repair` (rewrite missing/corrupt store paths).
- **JSON**: `--json`, `--no-pretty` (compact single line, even on TTY), `--pretty` (indented;
  default on TTY; only meaningful with `--json`). `--dry-run`, `--profile path`, `--store url`
  recur on mutating/inspecting commands.
- **Group pages** (`nix store|hash|nar|key|derivation|env|formatter|config`) list subcommands only,
  with synopsis `nix <group> [*option*…] *subcommand*` and no options of their own.

## Generic / informational

**`nix version`** — print the Nix version (like `nix --version`). `--json` adds a `libraries` object
mapping Nix's **direct** third-party deps (e.g. `libcurl`, `libgit2`) to versions: which keys appear
depends on the build (assume none), transitive deps are excluded, and a runtime-reported version is
the *loaded* one — on some platforms differing from the compile-time one.

**`nix help`** [*option*…] *subcommand*… — help for `nix` or a nested subcommand: `nix help`,
`nix help flake info`.

**`nix config show`** [*name*] — synopsis lists *name*; the page title says it shows "the Nix
configuration **or** the value of a specific setting"; `--json`.
**`nix config check`** — check the system for potential problems, printing `PASS`/`FAIL` per check
(the closest thing to a `nix doctor` in 2.36).

**`nix upgrade-nix`** — upgrade Nix to the *stable* version declared in Nixpkgs
(`nix-fallback-paths.nix`, updated manually — **not necessarily the latest tag**). Finds the
directory holding the `nix` binary on `$PATH`; if it's a Nix profile, upgrades `nix` there.
Options `--profile`/`-p profile-dir`, `--nix-store-paths-url url`, `--dry-run`. **Cannot** upgrade a
NixOS system profile (where `nix` resolves under `/run/current-system`).
`# nix upgrade-nix --profile ~alice/.local/state/nix/profiles/profile`

## `nix store …`

**`nix store add`** *path* — copy into the store, print the path
(`# nix store add ./dir` → `/nix/store/6pmjx56pm94n66n4qw1nff0y1crm8nqg-dir`). Options:
`--hash-algo`, `--mode nar|flat|text`, `--name`/`-n` (default = base name), `--dry-run`, `--scan`
(reference scanning; **only inside a `recursive-nix` derivation builder**). `--mode`: `nar`
(default) hashes the NAR serialisation, `flat` hashes one file directly, `text` is `flat` for
derivations as store objects / `builtins.toFile` (advanced only). **Manual's warning:** the new
path is *not* a GC root and may be collected before you register it. `nix store add-file` is
**deprecated → `nix store add --mode flat`**; `nix store add-path` is a **deprecated alias of
`nix store add`** (same options).

**`nix store cat` / `nix store ls`** *path* — print a regular file's contents / list or stat a path.
*path* may be a top-level store path or any file inside one, in any store — binary caches included
(`# nix store ls --store https://cache.nixos.org/ --long --recursive /nix/store/…-hello-2.10`).
`ls`: `-d`/`--directory`, `-l`/`--long`, `-R`/`--recursive`, `--json`.

**`nix store info`** — test store reachability (`--store ssh://mac1`,
`--store https://cache.nixos.org`, `--store daemon`); the meaning depends on the store type (SSH ⇒
Nix can connect). On success **exits 0 with no output** (`--json` for details) — script-friendly.

**`nix store path-from-hash-part`** *hash-part* — expand the 32-char hash part to a full store path
(needs a store that knows the name: `--store https://cache.nixos.org/`). Built for binary caches
serving `/<hash-part>.narinfo`.

**`nix store prefetch-file`** *url* — download a file into the store; prints the store path and the
file's hash. `--name` (default = last URL component), `--unpack` (tar/zip), `--executable`
(**makes the hash a NAR hash rather than a flat-file hash**), `--expected-hash`, `--hash-type
blake3|md5|sha1|sha256|sha512`, `--json`.
`# nix store prefetch-file --json --hash-type sha512 …/nix-2.3.10.tar.xz | jq -r .hash`

**`nix store optimise`** — hard-link identical regular files to one instance. Set
`auto-optimise-store = true` in `nix.conf` to do it incrementally; Nix keeps a content-addressed
index of store files in `/nix/store/.links/`.

**`nix store gc`** — delete unreachable paths. `--max n` (e.g. `1G`) stops after freeing *n*
bytes and **cannot be combined with `--dry-run`**.

**`nix store submit-output`** *path* *output* — register a store object as an output of the
derivation *currently being built*. Only works in a content-addressing derivation builder with the
`builder-rpc-v0` system feature (limited daemon socket); fails elsewhere.

**`nix store roots-daemon`** — daemon serving GC roots over a Unix socket (systemd socket
activation, like `nix daemon`), needed only when the main Nix daemon isn't root and so can't scan
`/proc` for runtime roots; the GC connects when `use-roots-daemon` is enabled. Socket
`/nix/var/nix/gc-roots-socket/socket`; per connection the server sends store paths as NUL-terminated
strings, then closes. Leaks nothing new (same via `nix-store --gc --print-roots`), so restricting
clients is defence-in-depth only.

**`nix store build-trace`** → `delete` | `info`. `nix store build-trace delete` *id*… removes
build traces; IDs are derivation+output: `…-python3-minimal-3.13.12.drv^debug`.

## `nix hash …`

**`nix hash file` / `nix hash path`** *paths*… — respectively the flat hash of a regular file, and
the hash of the **NAR serialisation** of a path. Flags: `--type` (and `--algo` on `path`) =
`blake3|md5|sha1|sha256|sha512`; `--base16`, `--base32` (Nix-specific), `--base64`, `--sri`;
`path` also takes `--format base16|nix32|base64|sri` (default `sri`) and `--mode nar` (default)
`| flat`.

**`nix hash convert`** *hashes*… — convert encodings. `--from base16|nix32|base64|sri` asserts the
input format (mismatch errors and reports the detected format), `--to` same list (**default
`sri`**), `--hash-algo` (omittable for self-labelling SRI input).
```
# nix hash convert --hash-algo sha1 800d59cf…886a08df     # --to defaults to sri
sha1-gA1Zz808BekAy04hS+SPa4hqCN8=
# nix hash convert --hash-algo sha256 --from nix32 ungWv48…Fa0=
error: input hash '…' has format 'base64', but '--from nix32' was specified
```
**`nix hash to-base16` / `to-base32` / `to-base64` / `to-sri`** *strings*… — **deprecated, use
`nix hash convert`**; each takes only `--type` (omittable for SRI).

## `nix nar …` (Nix Archives; file format defined in the manual's protocols chapter)

- `nix nar pack` *path* — write the NAR of *path* to stdout; *path* must hold only regular files,
  directories and symlinks. `nix nar dump-path` duplicates it; prefer `pack`.
  `# nix nar pack ./foo > foo.nar`
- `nix nar cat` *nar* *path* — print a file inside a NAR:
  `nix nar cat ./hello.nar /share/man/man1/hello.1.gz | gunzip`
- `nix nar ls` *nar* *path* — `-d`, `-l`, `-R`, `--json`. JSON includes `narOffset` (byte offset of
  the entry inside the NAR): `{"type":"regular","size":38184,"executable":true,"narOffset":400}`

## `nix key …` (store-signing keys)

- `nix key generate-secret --key-name` *name* — generate an Ed25519 **secret** key on stdout.
  `--key-name` is mandatory and is what clients look up when verifying signatures; convention =
  cache hostname + key number, incremented on each revocation (`cache.example.org-1`).
- `nix key convert-secret-to-public` — secret key on stdin → public key on stdout.
- Key format (both kinds): `<key-name>:<base64 Ed25519 key>`, e.g.
  `cache.example.org-0:E7lAO+MsPwTFfPXsdPtW8GKui/5ho4KQHVcAGnX+Tti1…==`
- Flow: `nix key generate-secret … > ./secret-key` → `nix store sign --key-file ./secret-key
  --recursive ./result` → `nix store verify --trusted-public-keys $(nix key
  convert-secret-to-public …)`.

## `nix registry …` (flake registry; `add`/`pin` elsewhere)

- `nix registry list` — one line per entry, format **`type from to`**, type ∈ `flags` (from
  `--override-flake`), `user`, `system`, `global`:
  `user   flake:dwarffs github:edolstra/dwarffs/d181d714fd36eb06f4992a1997…`
- `nix registry resolve` *flake-refs*… — resolve *indirect* refs (`nixpkgs`) to *direct* ones
  (`github:NixOS/nixpkgs`) across the flag, user, system and global registries; may chain
  redirections, and errors if an indirect ref is in no registry. **Fetches nothing.** A branch/tag
  may be appended: `nix registry resolve nixpkgs/25.05` → `github:NixOS/nixpkgs/25.05`.
- `nix registry remove` *url* — remove an entry (user registry by default; `--registry
  ./custom-flake-registry.json` for another).

## `nix profile …` (`add`/`list`/`upgrade` elsewhere)

- `nix profile history` — what was added/removed/upgraded per version, **top-level packages only**
  (use `diff-closures` for dependencies). Added = `∅ -> <version>`, removed = `<version> -> ∅`.
- `nix profile diff-closures` — closure-level diffs between successive versions (delegates to
  `nix store diff-closures`): `brotli: 1.0.7 → 1.0.9, +44.2 KiB`, `aws-sdk-cpp: -6723.1 KiB`.
  Typical: `--profile /nix/var/nix/profiles/system`.
- `nix profile remove` *elements*… — by name (`hello`), by store path, `--regex '.*vim.*'`, `--all`.
- `nix profile rollback` — go to the most recent older version, or `--to` *N*; `--dry-run`.
  List versions first with `nix profile history`.
- `nix profile wipe-history` — delete **non-current** versions (rollback then impossible); all by
  default, or `--older-than` *N*`d` (days only, literal form `100d`); `--dry-run`.

## `nix flake new` / `nix derivation add`

- `nix flake new` *dest-dir* (`-t`/`--template` *template*) — create a flake from a template;
  *dest-dir* **must not exist**; equivalent to `mkdir dest-dir; cd dest-dir; nix flake init`.
  Templates: `nix flake show templates`. `# nix flake new hello -t templates#trivial`
- `nix derivation add` — read a store derivation in the manual's JSON format from stdin, add it to
  the store; `--dry-run`. (`.drv` paths are Nix's internal build-time dependency graph.)

## Caveats worth remembering

- `--executable` on `nix store prefetch-file` silently switches the digest from flat-file to NAR;
  `--mode` (content-address method) is a separate axis from `--hash-algo`/`--type` (digest).
- `nix hash path` documents the algorithm twice (`--algo`, `--type`) and overlaps `--base*`/`--sri`
  with `--format`; prefer `--format sri` or `nix hash convert`.
- Store commands honour `--store url`, so they can query remote/binary-cache stores. `nix store
  gc --max` rejects `--dry-run`; `wipe-history` permanently drops rollback targets.
- Classic tools (`nix-env`, `nix-store`, `nix-hash`, `nix-build`) have their own references; don't
  mix their flags into `nix3`.
