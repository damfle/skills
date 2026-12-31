# Nix Store Model (2.36 manual, distilled)

## 1. Architecture

A store = **store objects** (immutable FSO data + references) + **derivations** (`*.drv`
build specs) + **build trace**. Store derivations are the build tasks: inputs double as
instructions, results feed other tasks. No package concept — data only.

## 2. File-system objects (FSO)

Three kinds: regular file (bytes + exec bit), directory (name→child), symlink (target
string). No hard links/permissions/timestamps/xattrs. On exposure Nix *normalizes*:
timestamps → epoch 1, mode → 0444/0555, default group, setuid/setgid cleared (unsupported).
FSO hashing: `flat` = raw bytes (matches sha256sum; single non-exec file); `nar` = hash of
the canonical, metadata-free **Nix Archive** serialization (one FSO ⇒ one serialization);
`git` (exp. `git-hashing`) = blobs/trees Merkle DAG (bare root = non-exec file).

## 3. Store objects

= root FSO + **references** (store paths; self-refs allowed; other refs form a DAG).
requisites = transitive closure, referrers = reverse closure; references intrinsic,
requisites almost, referrers extrinsic. Immutable; closure property (object only in store
with all refs). Sizes: NAR (intrinsic), closure NAR (store-dependent). CA yields a **store
path**; digest = f(FSO graph, references, store dir, name).
Methods: `flat` (no refs at all); `text` (flat hash, refs yes, no self-refs — legacy
format of `.drv` files, avoid); `nar` (refs+self-refs only with SHA-256); `git` (exp.: no
refs, SHA-1 only).
Self-refs: `digest=hash(..||digest||..)` ≈ collision search → hashing replaces the object's
*provisional scratch path* occurrences with a sentinel; sentinel→real rewrite is invertible
(verification works); the scratch-path choice must not leak into normalized bytes.

## 4. Store path / store directory

- Store dir: absolute, lexically canonical, default `/nix/store` (setting `store`,
  `NIX_STORE_DIR`).
- Base name = `<20-byte digest>-<name>`, digest rendered in **Nix32** (base32 variant:
  20 bytes → 32 chars, alphabet `0123456789abcdfghijklmnpqrsvwxyz`, little-endian bit
  order). Ex: `q06x3jll2yfzckz2bzqak089p43ixkkq-firefox-33.1`. Path = dir + `/` + base.
- **SRI** = standard textual hash rendering (JSON/narinfo/locks): `<algo>-<base64>`, e.g.
  `sha256-ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=`; algos blake3|md5|sha1|sha256|sha512.
- FS exposure: store dir symlink-free at every prefix (`allow-symlinked-store` relaxes);
  objects at their base names with normalized metadata.
- Relocation: store dir is in every digest and paths are embedded in data ⇒ copying to a
  different store dir only works **reference-free**; string-substitution breaks binary
  offsets/checksums — rebuild.

## 5. Derivations, .drv, deriving paths

Derivation = spec to run `builder` on defined inputs → ≥1 outputs. Fields: name;
**inputs** = deriving paths — everything referenced elsewhere must be listed here (Nix
doesn't scan); outputs spec (§6); **system** (must match instance `system`/`extra-platforms`
→ heterogeneous/distributed builds); builder, `args` (after argv[0]=builder), environment.
Env *pass-as-file* → value in build-dir file, `<name>Path` → it (moot under structured
attrs). `__structuredAttrs`: attrs as JSON `.attrs.json` + Bash `.attrs.sh`
(`NIX_ATTRS_JSON_FILE`/`NIX_ATTRS_SH_FILE`).
Options: export-references-graph (closure ref-graph materialized as a file —
`nix-store --register-validity` format — or JSON key),
required-system-features, prefer-local-build, allow-substitutes (override
`always-allow-substitutes`), impure env vars (fixed-output only; daemon/build-process env;
`configurable-impure-env`), no-chroot; Darwin: sandbox profile, impure host deps, local
networking.
Encoding: ATerm (canonical `.drv` format) vs experimental JSON; stored CA via method `text`
→ **derivation path**.
**Deriving paths**: `Constant(storePath) | Output(drvPath,outputName)`; string
`<drv path>^<output>` (legacy `!`), e.g.
`/nix/store/lxrn8v5aamkikg6agxwdqd1jz7746wz4-firefox-98.0.2.drv^out`. **Dynamic
derivations** (exp. `dynamic-derivations`): drvPath is recursively a deriving path —
`...drv^foo.drv^bar.drv^out` (Monadic build system).
**Placeholders**: opaque strings in builder/args/env for not-yet-known paths: *output*
(own) / *input* (other drvs'); `builtins.placeholder` / `builtins.outputOf`; replaced at
build time.

## 6. Output addressing: input-addressed vs CA

Name = `drvName-outputSpecName`; spec `out` → plain `drvName`. Drv type == output type; all
outputs same type; ≥1; **fixed-CA drvs: exactly one output, `out`**. Matrix: IA⇒pure;
CA pure⇒floating; CA impure⇒fixed (typical) or floating (exp. `impure-derivations`);
pure+fixed unsupported.

**Input-addressed**: path = f(derivation), not content. `hashInputMaskedDerivation`
(first-order inputs; dynamic drvs resolved first): (1) *input masking*: replace
`(drvPath,output)` with what it produces — IA input → its drv hash + output name; CA input
→ that output's content hash + `"out"` (spec if fixed, trace if floating); (2) *output
masking* (only when computing own paths): blank own output paths in outputs+env (fully
masked = (1)+(2)); (3) print ATerm, SHA-256 → drv hash; output path digest = store-path
digest of that hash in the `"output:<id>"` case; one drv hash for all outputs; substituting
back completes the .drv (memoised; naive O(V^k)).
Masking = quotient: downstream paths see *what* CA inputs are, not *how* made — a fetchurl
mirror change doesn't rebuild consumers. ∼_IADrv finer than ∼_Drv. Wart: inputSrcs vs
inputDrvOutputs not identified (#9259).

**Fixed CA**: spec declares `method` (nar), `hashAlgo` (free), `hash`; mismatch ⇒ build
fails. Must have **no references** (incl. self). Purpose: controlled impurity — fixed-output
builders get **network** (+DNS/TLS) since output is hash-locked; e.g. fetchurl
`{"out":{"method":"nar","hashAlgo":"sha256","hash":"1md7jsfd8pa45z73bz1kszpp01yw6x5ljkjk2hx7wl800any6465"}}`
with `"url"` env. Only *stabilized* CA form.

**Floating CA** (exp. `ca-derivations`): address computed post-build; builder stays pure;
drv implicitly requires the `ca-derivations` *system feature* (guards old/alt builders).
Determinism: same address every run, regardless of provisional paths (scratch may be random;
builder must not leak it). Fixed vs floating = policy, not mechanism: passing fixed ≡
floating; hash assertions may subsume fixed (#11955).

**Output checks**: allowed-/disallowed-references (direct) / -requisites (closure); allowed
sets optional (absent=skip, empty=zero deps — NixOS initrds); members may be sibling output
*names*; max-size, max-closure-size (NAR); ignore-self-references; `unsafe-discard-references`
skips scanning (registers no refs — unsafe: incomplete closures on copy).

## 7. Resolution and build trace

Resolve = replace inputs with plain store paths denoting the same objects; only resolved
drvs build. Rule `(s,o) ⇝ build-trace[s][o]` (key resolved; mutually recursive) + congruence;
∼_Drv = equivalent inputs, rest equal; partial resolution confluent;
complete resolution functional but not total — static graphs terminate; dynamic derivations
may not (a trace *value* may be an unresolved drv adding deps: `foo.drv^bar.drv^baz`
expands stepwise).
**Deferred outputs**: IA drv downstream of an unbuilt floating CA output: .drv written but
output has no path, env var empty (drv path unaffected). Still IA, not a third kind;
stuckness propagates downstream; cured by *building*, then fully
resolving into a **different** drv (new path; inputDrvOutputs → inputSrcs) which builds.
**IA drvs resolve improperly**: input addressing doesn't respect ∼_Drv, so Nix keeps the
original output paths (invalid strictly-speaking).
**Build trace** (exp.): memo table resolved drv→output→objects. Base trace (resolved keys;
IA keys stay ambiguous) is trivially *coherent*; *truth* auditable only by rebuild, and
mismatch ≠ lie for nondeterministic builds — trust is policy, entries typically signed.
Derived entries (unresolved keys) need base entries kept underneath (coherence).

## 8. Building

Goal **determinism** (success once ⇒ forever); spec'd from the
process's observable side; mechanism (namespaces/VM/chroot) interchangeable.
1. **Spawn**: builder sees the input closure as store dir (per §4); outputs must appear at
   env-var paths, guaranteed absent (unsandboxed fallback rewrites paths — defeats IA).
   CWD = fresh temp dir (+`.attrs.json`/`.attrs.sh`; passAsFile
   `.attr-<Nix32 sha256 of name>`); in-sandbox path `sandbox-build-dir` (default `/build`;
   host: per-store `build-dir`); devices null/random/pty, `/proc`, minimal users,
   **loopback-only net**; fixed-output drvs also get DNS+TLS.
   Env cleared → drv attrs: output vars→paths (none for builder-rpc-v0), `NIX_BUILD_TOP`,
   `TMPDIR/TEMPDIR/TMP/TEMP`, `PATH=/path-not-set`, `HOME=/homeless-shelter`, `NIX_STORE`.
2. **Reap**: exit 0 = success; Nix detects exit by stdout/stderr closing (streams closed
   without exiting ⇒ killed+failure); logs under `/nix/var/log/nix` are informational.
3. **Process outputs** → valid objects, associated with the drv (CA also → trace); build
   dir deleted unless `--keep-failed`.

Common: normalize (§2) + **reference scan**: search outputs for each input's 32-char
digest; name part and store dir ignored; even a digest not followed by `-` or preceded by
`/` counts. Hits ⇒ references. Rewriting is sound: targets immutable + content-addressed,
refs are fixed-length digest tokens, self-ref sentinel invertible (undo to verify).
**Traditional**: IA/fixed-CA build at final paths; floating CA builds at random **scratch
paths**, then Nix rewrites them + sentinels to final paths; output-to-output refs must
form a DAG.
**IPC `builder-rpc-v0`** (opt-in: requiredSystemFeatures): limited daemon socket
(`nix store add`, `nix store submit-output`); no output paths in env; Nix returns each CA
path as objects are added so later ones embed real paths; scan set = inputs + previously
added ⇒ create foo before bar. CA-only. Pros: no Nix-side rewriting (builder applies domain
knowledge — rewrite inside compressed/signed files itself); pipelining (planned).
Con: no self-refs (they fundamentally need rewriting).

## 9. Secrets

Store is world-readable (caches may hold your data) ⇒ keep secrets out: read from the
filesystem (ACLs) at run time, or store encrypted and decrypt at activation.

## 10. Store types

URL syntax; settings as query params: `--store ssh://host?ssh-key=/path/to/key`.
Common: `store` (must match to copy paths), `priority` (lower=first), `trusted` (unsigned
substitutes OK), `want-mass-query`, `path-info-cache-size`, `system-features`; local-ish
types add `root`, `real`, `state`, `log`.
- **`auto`**: local store if `/nix/var/nix` writable → daemon socket
  `/nix/var/nix/daemon-socket/socket` → (Linux) chroot `~/.local/share/nix/root` → local.
- **`dummy://`**: in-memory, discarded on close; `read-only` true;
  `nix eval --store dummy:// --expr '1 + 2'`.
- **`local` / *root***: direct FS. root≠`/` = **local chroot store**: logical dir stays
  `/nix/store`; build/run only via chroot; Linux + mount/user namespaces.
  `nix run --store /tmp/root nixpkgs#hello` (DB at
  `/tmp/root/nix/var/nix/db`). Also `build-dir` (never world-writable; `--keep-failed`
  target), `read-only` (SQLite immutable; read-only FS only), `require-sigs` (true).
  Non-default logical `store` forfeits cache.nixos.org.
- **`daemon` / `unix://path`**: daemon socket; bare forms: `$NIX_DAEMON_SOCKET_PATH` else
  `<state>/daemon-socket/socket`; `max-connections` (1), `max-connection-age`.
- **`ssh://[user@]host[:port]`**: limited remote access (runs `nix-store` remotely);
  **`ssh-ng://…`** (exp.): full access (runs `nix-daemon`); **`mounted-ssh-ng://…`**
  (exp. `mounted-ssh-store`): ssh-ng + store also mounted locally (SSHFS/NFS, user-set):
  skips NAR transport, allows persistent GC roots. Settings: `remote-program/store`,
  `ssh-key`, `base64-ssh-public-host-key`, `compress`, `max-connections`, `log-fd`.
- **`local-overlay://`** (exp. `local-overlay-store`): OverlayFS layering: `lower-store`
  (FS-backed, append-only, frozen while mounted; read-only mount → `read-only=true`) +
  `upper-layer`, merged at `real`; upper SQLite at `${state}/db` duplicates lower metadata
  (self-contained closures); upper alone invalid (dangling refs). User must mount OverlayFS
  (workdir on upper's volume); `check-mount` (true) verifies. E.g.
  `local-overlay://?root=/mnt/example/merged-store&lower-store=/mnt/example/store-a&upper-layer=/mnt/example/store-b`;
  `remount-hook` handles stale-file-handle after dual-layer deletes.
- **`http(s)://…`** binary cache: `nix path-info --store https://cache.nixos.org/ --json
  /nix/store/…-coreutils-9.1`. Settings: `compression` (xz|zstd|gzip|bzip2|br|none…),
  `compression-level` (-1), `parallel-compression` (auto-on zstd),
  `narinfo/ls/log-compression`, `secret-key(s)`, `local-nar-cache`, `write-nar-listing`,
  `index-debug-info` (dwarffs), `tls-certificate`/`tls-private-key`, `retry-*`.
- **`file://path`** local binary cache (auto-created): `nix copy --to
  file:///tmp/binary-cache nixpkgs#hello`. Settings: compression, secret keys,
  `local-nar-cache`, `write-nar-listing`.
- **`s3://bucket`**: S3(-compatible) cache; public anonymous reads: prefer plain
  `https://bucket.s3.amazonaws.com` + Get/List bucket policy; auth = AWS default credential
  chain; uploads: IAM PutObject + multipart perms. Settings: `profile` (default),
  `region`, `endpoint` (`https://minio.example.com`; deprecated `scheme`),
  `addressing-style` (auto|path|virtual; dotted bucket→path), `storage-class`
  (STANDARD…DEEP_ARCHIVE), `multipart-upload` (false; >5GiB needs it),
  `multipart-threshold` (100MiB), `multipart-chunk-size` (5MiB min; alias `buffer-size`).
  `nix copy nixpkgs.hello --to 's3://bucket?profile=cache-upload&region=eu-west-2'`
  (+`&endpoint=…` for S3-compatible).
