# Nix 2.36 — Protocols: binary cache, NAR, store paths, JSON formats

Distilled from `/tmp/nix-manual/bundles/08-protocols-json-capi.md` +
binary-cache store types and `nix key generate-secret`: binary cache layout,
derivation ATerm, the 2.36 JSON schemas (store-path, hash, signature,
content-address, deriving-path, file-system-object, store-object-info v3,
derivation v4 + resolved + options, build-trace-entry v3, build-result,
store), NAR, Nix32, store-path calculation, lockable HTTP tarball. No C API
reference or math-notation appendix exists in this bundle (see §14; math
notation lives in the store chapter).

---

## 1. Binary cache layout (HTTP / local dir / S3)

The binary cache format exposes a store over HTTP(S); used by the HTTP
(`http(s)://…`), local-directory, and S3 (`s3://bucket`) cache stores.

| Object | Path/URL |
|---|---|
| Cache metadata | `/nix-cache-info` (root) |
| Store object metadata | `<hash-part-of-store-path>.narinfo` |
| Compressed NAR | `nar/<nix32-narhash>.nar.<ext>` — relative URL from the `.narinfo` `URL:` field, e.g. `nar/1w1fff338fvdw53…i5p3.nar.xz` |
| Build log | `log/<drv base name>` |
| Build trace entry | JSON at `build-trace-v2/<key>.doi`: path encodes the key (drv + output), contents are the value (old layout `realisations/<drv>!<output>.doi`) |

NAR compression methods (`Compression` / store settings): `xz`, `bzip2`,
`gzip`, `zstd`, `none`, `br`, `compress`, `grzip`, `lrzip`, `lz4`, `lzip`,
`lzma`, `lzop` (libarchive must support the method).

### 1.1 `nix-cache-info`

MIME `text/x-nix-cache-info`; line-based `Key: value`; values trimmed;
lines without a colon ignored; **unknown keys silently ignored**; Nix
caches it with a **7-day TTL**.

| Field | Meaning |
|---|---|
| `StoreDir` | store dir the cache serves (`/nix/store`); client must match or Nix errors (`binary cache '…' is for Nix stores with prefix '/nix/store', not '…'`) |
| `WantMassQuery` | `1`/`0` → default of store setting `want-mass-query` |
| `Priority` | integer → default of `priority` (lower = higher priority) |

### 1.2 `.narinfo`

File `<hash>.narinfo`, `<hash>` = hash part of the store object's path.
Line-oriented `Key: Value`; `Sig` may repeat. Fields correspond to the
store-object-info JSON (v3):

| `.narinfo` field | JSON field | Difference |
|---|---|---|
| `StorePath` | `path` | full store path, not base name |
| `URL` | `url` | may carry a `?sha256=<nix32>` query |
| `Compression` | `compression` | **defaults to `bzip2` if omitted** |
| `FileHash` | `downloadHash` | string-encoded hash `sha256:<nix32>` |
| `FileSize` | `downloadSize` | — |
| `NarHash` | `narHash` | string-encoded hash |
| `NarSize` | `narSize` | — |
| `References` | `references` | space-separated base names |
| `Deriver` | `deriver` | base name; `unknown-deriver` instead of `null` |
| `Sig` | `signatures` | repeated lines; v1 string form `keyName:base64sig` |
| `CA` | `ca` | string form, e.g. `fixed:r:sha256:1lr187v6…` |

## 2. Nix Archive (NAR) serialization

Binary serialization of a file-system object tree (EBNF-ish). `str(s)` =
`int(|s|), pad(s)`; `int(n)` = **64-bit little-endian** length;
`pad(s)` = bytes padded with NULs to a multiple of **8**.

```
nar       = str("nix-archive-1"), nar-obj ;
nar-obj   = str("("), nar-obj-inner, str(")") ;
nar-obj-inner
  = str("type"), str("regular") regular
  | str("type"), str("symlink") symlink
  | str("type"), str("directory") directory ;
regular   = [ str("executable"), str("") ], str("contents"), str(contents) ;
symlink   = str("target"), str(target) ;
directory = { directory-entry }      (* entries ordered by name *) ;
directory-entry = str("entry"), str("("), str("name"), str(name),
                  str("node"), nar-obj, str(")") ;
```

All tokens (`(`, `)`, `entry`, `name`, `node`, `type`, `executable`,
`contents`, `target`) are `str()`-encoded; root is a single node;
executable = presence of the `executable`/`""` pair. A Kaitai Struct spec
(id `nix_nar`, LE) mirrors this grammar.

## 3. Nix32 encoding

Nix's Base32 variant: store-path digests, `nix hash` output, `outputHash`.
Alphabet (32 chars): `0123456789abcdfghijklmnpqrsvwxyz` — letters
**`e`, `o`, `u`, `t` omitted**; 20 hash bytes (160 bits) → 32 ASCII chars.
Encoding processes hash bytes **from the end** (last byte first), unlike
base16 ⇒ string sort order keys off the *last* bytes.

## 4. Complete store path calculation

`store-path = store-dir "/" digest "-" name`, where

- `digest` = Nix32 of the SHA-256 hash of `fingerprint`, **compressed to
  160 bits** (compression per Nix thesis §5.1);
- `fingerprint = type ":sha256:" inner-digest ":" store ":" name` (store dir
  + name are included, so `/gnu/store` vs `/nix/store` never collide);
- `inner-digest` = **lowercase base-16** SHA-256 of `inner-fingerprint`.

`type` forms and `inner-fingerprint`:

| `type` | Used for | `inner-fingerprint` |
|---|---|---|
| `text { ":" store-path }` | “Text” CA method; trailing paths = references | the string written to the store path |
| `source { ":" store-path } [ ":self" ]` | “Nix Archive” CA with **SHA-256**; refs by path; `:self` marks self-reference | the **NAR serialization** of the FS object |
| `output:`*id* | derivation-built outputs **and** CA objects of remaining methods (Flat, Git, NAR+non-SHA-256); *id* = output name (usually `out`; always `out` for CA objects) | see below |

- **Input-addressed derivation output:** ATerm serialization of the **fully
  masked derivation** (§5). Content-addressed store path:
  `"fixed:out:" rec algo ":" hash ":"` with `rec` ∈ `""` (flat, single
  file), `"r:"` (NAR), `"git:"` (Git blob/tree Merkle); `algo` ∈
  `md5 | sha1 | sha256`; `hash` = base-16 path/flat hash of contents (for
  fixed-output derivations: the *expected* contents). NAR+SHA-256 **must**
  use the `source:` case — since 2008 (commit `64519cf…`) all SHA-256+NAR
  data does, making fixed-output fetching and fetch-then-`--add`
  interchangeable.

## 5. Derivation “ATerm” on-disk format (`.drv`)

Small ATerm fragment (constructors, strings, lists, tuples):

```
derivation = "Derive(" fields ")" | "DrvWithVersion(" version "," fields ")" ;
fields  = outputs "," input-drvs "," input-srcs "," platform "," builder "," args "," env ;
output    = "(" output-name "," output-path "," hash-algo "," hash ")" ;
input-drv = "(" drv-path "," input-drv-node ")" ;   (* node = [output-names], possibly nested *)
```

- Stable derivations: `Derive(...)`; only `DrvWithVersion` string in use:
  `"xp-dyn-drv"` (requires `dynamic-derivations`).
- **The derivation name is not in the file** — out-of-band via the store
  path. Store-object encoding: name + `.drv`, **Text** content-addressing.
- Strings double-quoted; the only escapes are `"`→`\"`, `\`→`\\`, `\n`,
  `\r`, `\t`, and such chars must be escaped. Restricted leaves
  (`output-name`, `platform`, `version`, hash fields) never contain escapes.
  Unix store paths verbatim; Windows (`C:\ProgramData\nix\store`) escaped —
  one mode per whole file, not recorded in the bytes; a Unix store dir
  *rejects* escaped paths (canonical encoding).
- `hash-algo = '"' [method-prefix] algorithm '"' | '""'`; prefixes:
  *(none)=Flat*, `r:`=Nix Archive, `text:`=Text, `git:`=Git; `algorithm` ∈
  `blake3|md5|sha1|sha256|sha512`; `hash` = lowercase hex (no algorithm
  prefix), `""`, or `"impure"`.
- Output kind inferred from which fields are set (not tagged):

| `output-path` | `hash-algo` | `hash` | output kind |
|---|---|---|---|
| set | empty | empty | input-addressed |
| empty | empty | empty | deferred (input-addressed, path not yet known; from a floating-CA input) |
| set | set | set | fixed-output CA (needs `ca-derivations`; `text:` additionally `dynamic-derivations`) |
| empty | set | empty | floating CA (needs `ca-derivations`) |
| empty | set | `"impure"` | impure (needs `impure-derivations`) |

  Fixed-output `output-path` is redundant but **must agree** with the
  content address. `input-drv-node` nesting (`xp-dyn-drv`):
  `"(" output-names "," "[" child* "]" ")"`,
  `child = "(" output-name "," input-drv-node ")"` (outputs of outputs).

**Canonical form** (bytes are hashed; exactly one spelling per derivation):
outputs/inputDrvs/inputSrcs/env sorted ascending by key, no duplicates
(same for `output-names`); mandatory escapes only, always applied; restricted
leaves escape-free; canonical store paths; input-drv keys end `.drv`; no
trailing content. **Exception:** the `__json` env var's JSON (structured
attrs) is preserved **verbatim** — no settled canonical-JSON notion; not
re-serialising keeps equivalent derivations identical.

**Masked derivations** (input-addressing hashes; not buildable): *input
masking* is always applied — `input-drv = "(" drv-hash "," output-names ")"`
with `drv-hash` lowercase hex, identifying an input derivation *up to what
it produces* (changing where a fixed-output input is fetched doesn't
ripple). When computing a derivation's own output paths, outputs are
*output masked* too (`output-path` and each same-named env var emptied) ⇒
**fully masked**; when hashing it as an *input* of another, output paths
stay.

## 6. JSON formats — leaf schemas

Store paths in JSON = **base names** (`digest-name`, no store dir); all
formats experimental.

| Schema | Shape |
|---|---|
| StorePath v1 | string `${digest}-${name}`, min length 34, regex `^[0123456789abcdfghijklmnpqrsvwxyz]{32}-.+$` |
| Hash | SRI string, regex `^(blake3|md5|sha1|sha256|sha512)-[A-Za-z0-9+/]+=*$`, e.g. `sha256-ungWv48Bz+pBQUDeXa4iI7ADYaOWF3qctBD/YfIAFa0=` |
| ContentAddress | `{ method: "flat"|"nar"|"text"|"git", hash: <SRI> }` — ⚠ `hash` covers only the FS object (references **not** included); safe only where refs are otherwise known (fixed outputs have none; store-object-info carries `references`) |
| Signature v1→v2 | v1 string `keyName:base64`; v2 (`signature-v2.yaml`) `{ keyName: string, sig: <base64 raw bytes> }` |
| DerivingPath v1 | store-path string (constant), or `{ drvPath: <DerivingPath of a Derivation>, output: string }` — nesting = output-of-output |
| FileSystemObject v1 | `{type:"regular", contents: string, executable?: bool=false}` \| `{type:"directory", entries: {name: FSO}}` \| `{type:"symlink", target: string}`; recursive; no extra keys |

## 7. Store Object Info v3 (`nix path-info --json`)

History: v0 `.narinfo`; v1 JSON with `"r:sha256"` strings; v2 structured
`ca`; **v3 structured `signatures`**. Variants = base, +impure,
+narInfo(binary-cache), closure fields optional everywhere:

| Field | Variant | Meaning |
|---|---|---|
| `version` | base | const `3` |
| `path` | base (optional) | store path; omitted when it is the enclosing map key |
| `narHash` | base | SRI of the FS object serialized as NAR |
| `narSize` | base | int ≥0 |
| `references` | base | store paths, may include self |
| `ca` | base | ContentAddress or **`null`** (input-addressed) |
| `storeDir` | base | e.g. `/nix/store` |
| `deriver` | impure | drv store path or `null` |
| `registrationTime` | impure | Unix timestamp or `null` |
| `ultimate` | impure | bool: built here (trusted) vs substituted |
| `signatures` | impure | Signature v2 array; matters for input-addressed objects |
| `url` | narInfo | where to download the compressed NAR |
| `compression` | narInfo | archive compression, e.g. `xz` |
| `downloadHash` | narInfo | SRI of the **archive** (vs `narHash` of contents) |
| `downloadSize` | narInfo | compressed size |
| `closureSize`, `closureDownloadSize` | computed | totals over the closure; never stored (`nix path-info --json --closure-size`) |

## 8. Derivation JSON v4 & Resolved Derivation

History: v0 ATerm; v1 `"r:sha256"`; v2 split `method`/`hashAlgo`; v3 base
names; **v4** = nested `inputs.srcs`/`inputs.drvs` + canonical CA JSON for
floating outputs.

Top level (additional properties not allowed):

| Field | Type / notes |
|---|---|
| `name` | string — used in output store-path calculation |
| `version` | const `4` |
| `outputs` | `{ outputName → Output }` |
| `system` | string, e.g. `x86_64-linux` |
| `builder` | absolute store path of build program (typically bash) |
| `args` | [string] — argv for `builder` |
| `env` | {string: string} — env for `builder` |
| `structuredAttrs` | object?, only present with structured attrs; JSON as-is |
| `inputs` | `{ srcs: [store path], drvs: { <….drv> → outputs } }` |

`Output` variants (oneOf):

| Variant | Fields |
|---|---|
| Input-addressed | `path: <store path>` |
| Fixed content-addressed | `method: flat/nar/text/git`, `hash: <SRI>` (expected hash) |
| Floating content-addressed | `method`, `hashAlgo: blake3/md5/sha1/sha256/sha512` |
| Deferred | *(empty)* — input-addressed output whose CA input isn't realised yet |
| Impure | `impure: true`, `method`, `hashAlgo` — floating CA, unsandboxed; **not recorded in build trace** |

`inputs.drvs`: keys match `^[0123456789abcdfghijklmnpqrsvwxyz]{32}-.+\.drv$`;
values `[output-name,…]` or (exp. `dynamic-derivations`) recursive
`{ outputs: […], dynamicOutputs: {…} }`.
E.g. `"drvs": {"6lkh…-curl-7.73.0.drv": ["dev"], "fn3k…-unzip-6.0.drv": ["out"]}`.

**Resolved Derivation v4** (`Derivation::tryResolve` result): all fields
above, but `inputs` is a **flat array** of store paths (drv deps resolved).
E.g. `"inputs": ["b8nwz…-separate-debug-info.sh", "f1w7…-dep1-out"]`.
“Version 4” only mirrors the main schema; first version of this format.

## 9. Derivation Options JSON

Experimental; properties:

| Property | Type / values | Meaning |
|---|---|---|
| `outputChecks` | `{forAllOutputs: Spec}` **or** `{perOutput: {name: Spec}}` | reference constraints |
| Spec | `ignoreSelfRefs: bool`, `maxSize: int|null`, `maxClosureSize: int|null`, `allowedReferences: [drvRef]|null`, `allowedRequisites: [drvRef]|null`, `disallowedReferences: [drvRef]`, `disallowedRequisites: [drvRef]` | *references* = direct refs, *requisites* = closure. `drvRef` = store path \| `{"drvPath": "self", "output": name}` \| DerivingPath `{drvPath, output}` |
| `unsafeDiscardReferences` | {output: [string]} | unsafely drop refs (special permission) |
| `passAsFile` | [string] | env vars passed as files |
| `exportReferencesGraph` | {key: [DerivingPath]} | export refs graphs to files |
| `additionalSandboxProfile` | string | extra sandbox directives (macOS) |
| `noChroot` | bool | disable sandbox if allowed |
| `impureHostDeps` | [string] | host paths readable by the build |
| `impureEnvVars` | [string] | env passed through from caller |
| `allowLocalNetworking` | bool | local network (macOS) |
| `requiredSystemFeatures` | [string] | e.g. `kvm`, `nixos-test` |
| `preferLocalBuild` | bool | prefer local build over substitution |
| `allowSubstitutes` | bool | allow substituting outputs |

Defaults: unstructured → `outputChecks.forAllOutputs` (all null/empty,
`ignoreSelfRefs: true`), `preferLocalBuild: false`, `allowSubstitutes: true`,
`noChroot: false`, rest empty; structured attrs → `outputChecks.perOutput`
(per-output `ignoreSelfRefs: false`).

## 10. Build Result, build trace entry v3, Store JSON

**Build Result** (result of a build/substitution; success/failure union):

| Field | Notes |
|---|---|
| `success` (req) | const `true` \| `false` |
| `status` (req) | success: `Built`, `Substituted`, `AlreadyValid`, `ResolvesToAlreadyValid`; failure: `PermanentFailure`, `InputRejected`, `OutputRejected`, `TransientFailure`, `CachedFailure`, `TimedOut`, `MiscFailure`, `DependencyFailed`, `LogLimitExceeded`, `NotDeterministic`, `NoSubstituters`, `HashMismatch` |
| `builtOutputs` | success only: `{name → {outPath: store path, signatures: [Signature v2]}}` |
| `errorMsg` | failure only (required): error info |
| `isNonDeterministic` | if `timesBuilt > 1`: some builds differed; `false` ≠ proven deterministic |
| `timesBuilt` | int ≥0 |
| `startTime` / `stopTime` | Unix ts ≥0 (of one round if repeated) |
| `cpuUser` / `cpuSystem` | microseconds ≥0 |

**Build trace entry v3**: `{"key": {"drvPath": <resolved .drv path>,
"outputName": string}, "value": {"outPath": <store path>, "signatures":
[Signature v2]}}`. v2 dropped `dependentRealisations`; v3 = `drvPath` (not
`drvHash`), `key`/`value` split, Signature v2. Entries exist **only for
resolved derivations** (“deep” realisations removed).

**Store JSON** (dummy in-memory stores for tests):
`{ config: {store: "/nix/store"}, contents: {<base name> → {info:
StoreObjectInfo-impure, contents: FileSystemObject}}, derivations:
{<base name ending .drv> → Derivation v4}, buildTrace: {<key: base64
SHA-256, regex ^[A-Za-z0-9+/]{43}=$> → {outputName → BuildTraceValue}} }`.

## 11. Lockable HTTP tarball protocol (flake tarballs)

Tarballs over HTTP/`file://` are mutable unless the server implements this
protocol: to make a “latest” URL (e.g. `…/hello/latest.tar.gz`) lockable,
respond with a `Link` header with `rel="immutable"` pointing at an
immutable tarball flakeref:

```
Link: <https://example.org/hello/.706a577d…843.tar.gz?narHash=sha256-…>; rel="immutable"
```

- *flakeref* in `<…>` must be a **tarball flakeref**; may carry `narHash`,
  `rev`, `revCount`, `lastModified`.
- `narHash` (if present) = **NAR hash** of the unpacked tarball
  (`nix hash path`) — Nix verifies it; `rev`/`revCount` (Git/GitHub
  mirrors) are **not checked**.
- `lastModified` for tarball flakes = timestamp of the **newest file
  inside** the tarball.
- Supported by **Gitea ≥ 1.22.1** and **Forgejo ≥ v7.0.4/v8.0.0** via
  `https://<host>/<owner>/<repo>/archive/<ref>.tar.gz`.

## 12. Signing (store paths / binary caches)

- Keys are **Ed25519**: `nix-store --generate-binary-cache-key <key-name>
  <secret-file> <public-file>`, or `nix key generate-secret --key-name
  <name>` + `nix key convert-secret-to-public`.
- **Key name** = cache host + key number (`cache.nixos.org-1`,
  `example-nix-cache-1`), incremented on revocation; key format
  `<name>:<base64 ed25519 key>`, e.g. public
  `example-nix-cache-1:1/cKDz3QCCOmwcztD2eV6Coggp6rqc9DGjWv7C0G+rM=`.
- Config: public keys → `trusted-public-keys`; private keys →
  `secret-key-files` (nix.conf) or per-store `secret-key(s)` — builds are
  then signed automatically; existing paths: `nix store sign --key-file
  ./secret-key --recursive ./result`; verify with `nix store verify`.
- Signatures travel as `.narinfo` `Sig:` lines (v1 `keyName:base64sig`) or
  JSON `signatures` arrays (v2); they vouch for **input-addressed** objects
  (CA self-verifies).

## 13. Binary-cache store settings & S3/HTTP specifics

Common (all binary-cache stores): `store` (URL), `compression`,
`compression-level` (`-1` = method default), `parallel-compression`
(xz/zstd only; auto-`true` when `compression=zstd`), `priority`,
`want-mass-query`, `trusted`, `system-features`, `secret-key`,
`secret-keys`, `path-info-cache-size` (65536), `local-nar-cache`
(extracted-NAR cache, used by `nix store cat`), `write-nar-listing`
(JSON file listing each NAR's files), `index-debug-info` (DWARF by
build ID for dwarffs).

HTTP store adds: `narinfo-compression`, `ls-compression` (`.ls` files),
`log-compression` (`log/*`; e.g. brotli — browser-friendly),
`tls-certificate`/`tls-private-key`, and per-store `retry-attempts`,
`retry-delay`, `retry-max-delay`, `retry-delay-rate-limited` (ms; override
`filetransfer-retry-*`).

S3 store (`s3://bucket[?…]`) adds: `region`, `profile`, `endpoint` (full
URL, e.g. `https://minio.example.com`), `scheme`, `addressing-style`
(`auto` = virtual-hosted for AWS / path-style for custom endpoints; dotted
bucket names fall back to path-style for TLS-cert reasons; `path`
deprecated; `virtual` needs dot-free buckets), `storage-class` (unset =
bucket default; `STANDARD`, …), `multipart-upload`,
`multipart-threshold` (100 MiB; multipart required >5 GiB),
`multipart-chunk-size` (5 MiB default/minimum; deprecated alias
`buffer-size`). Auth: AWS default credential provider chain (AWS SDK
env/files, not Nix settings). Anonymous-read bucket policy:
`s3:GetObject`, `s3:GetBucketLocation`, `s3:ListBucket`; writers add
`s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListBucketMultipartUploads`,
`s3:ListMultipartUploadParts`. Upload via
`nix copy nixpkgs.hello --to 's3://example-nix-cache?profile=…&region=…'`
(or `&endpoint=…`). Local dir store adds `trusted-public-keys`.

## 14. C API

No reference in the manual: “the C API is **not yet stable**”; docs online
or via `nix build .#hydraJobs.external-api-docs` (internal:
`internal-api-docs`). Compatibility best-effort — release notes record
deliberate breaks (e.g. `nix_flake_init_global` removed).
