# Nix Language Reference (Nix 2.36 manual distillation)

Domain-specific (derivations/text), declarative, pure, functional, lazy
(call-by-need), dynamically typed (type errors at eval time).

## Data types

`int` (signed 64-bit), `float` (IEEE-754 double), `bool`, `string` (bytes + string
context), `path` (canonical POSIX absolute path, its own type; realpath-style
normalization, no symlink resolution; file need not exist until coerced/imported),
`null`, `set`, `list`, `lambda`, `external` (opaque plugin value). `true`/`false`/`null`
names are shadowable.

## Identifiers, names, keywords

- identifier ~ `[A-Za-z_][A-Za-z0-9_'-]*`, not a keyword.
- name = identifier | string literal (attrset bindings, let, inherit); `"x"=1` ≡ `x=1`.
- keywords: `assert else if in inherit let or rec then with` (`or` still parses as a
  name in places for back-compat; don't rely).

## Literals & syntax

```nix
123  3.141 .27e13                # int (64-bit; negatives = unary negation, so -2^63
                                 # is unwritable) / float
"esc: \" \\ \n \r \t \${"        # "$${" is literal $${
'' multi ''                      # indented string: strips minimum indentation of
                                 # non-empty lines (NOT tabs); blank first line after
                                 # '' dropped; escapes ''$  '''  ''\n ''\r ''\t
                                 # ''\<any>; literal ${ = ''${
http://x/f.tar.bz2               # bare URI == quoted string
/etc ./foo ~/bar                 # path literals; >=1 slash required (builder.sh alone
                                 # = attr select); ~ = $HOME (banned in pure eval);
                                 # ./a.${x}/b path, a.${x}/b division
<nixpkgs> <nixpkgs/nixos>        # lookup path
[ 1 ./a "s" (f {x=1;}) ]         # list; whitespace-separated; CALLS NEED PARENS
{ x = 1; a.b.c = 2; }            # attrset; attrpath = name{.name}; each name once
```

## Constructs

- Attrset: interpolated names `{ ${bar} = 1; }`, quoted `s."$!@#"`; interpolated `null`
  name drops the attr; selection `s.a.b or d` — missing intermediates → default.
- `rec { x = y; y = 1; }` — attrs refer to each other; non-rec: values see outer scope
  only. Cycle → `infinite recursion encountered`.
- `let x = e1; in body;` (recursive bindings). Legacy `let { x=…; body=e; }` (requires
  `body`) — avoid in new code.
- `inherit x y;` ≡ `x = x; y = y;`; `inherit (src) a b;` ≡ `a = src.a; b = src.b;`.
- `if c then a else b` — c bool. `assert c; body;` — abort w/ backtrace if false;
  idiom `assert sslSupport -> openssl != null;`.
- `with e1; e2` — adds e1 attrs as *implicit* defs; explicit defs (let/rec/params) beat
  and can't be shadowed by `with`; inner `with` shadows outer. Scoping static,
  lexical.
- Functions `pattern: body`:
  - `x: ...` any arg; `x: y: e` ≡ `x: (y: e)` (currying/partial application).
  - `{ a, b ? def, ... }: ...` — required attrs; without `...` extras error; strict in
    arg to WHNF only (`{x,...}:e` accepts `{ x = throw ""; }`).
  - `args@{...}` ≡ `{...}@args` — whole set as passed, without `?`-defaults applied.
  - Params scope over the whole function expr (usable in defaults: `{ x, y ? [x] }`).
  - Callables: lambda, builtin, or set with callable `__functor`
    (`{__functor=self:x:x+self.x;} // {x=1;}` applied to 1 → 2).
- Comments: `# line`; `/* block */` NOT nestable (escape as `*\/`).

## import, lookup paths

- `import path` — regular function; dir → its `default.nix`; imported expr must be
  CLOSED (no free variables; call-site scope invisible — pass args:
  `import ./foo.nix x` with `foo.nix = x: x + 1`); memoized.
- `scopedImport scope path` — like import; attrs of `scope` become variables (shadow
  builtins ok); NOT memoized (observable via trace).
- `<name>/suffix` ≡ `builtins.findFile builtins.nixPath "name"` (+suffix); first
  matching prefix wins; suffix searched inside `path` (may download). `nixPath` from
  `nix-path` config; overridden by `NIX_PATH`/`--nix-path`; extended by
  `-I`/`--extra-nix-path`. Entry `{prefix; path}`; path = dir/file, `http(s)` tarball
  URL (single top dir), `channel:<name>` (nixos.org channel tarball), `flake:<ref>`.

## Operators (prec 1 = tightest)

| op | assoc | prec |
|---|---|---|
| `a.b.c or d` | none | 1 |
| `f x` (juxtaposition) | left | 2 |
| `-n` | none | 3 |
| `a ? path` | none | 4 |
| `++` | right | 5 |
| `*` `/` | left | 6 |
| `+` `-` | left | 7 |
| `!` | none | 8 |
| `//` | right | 9 |
| `<` `<=` `>` `>=` | none | 10 |
| `==` `!=` | none | 11 |
| `&&` | left | 12 |
| `\|\|` | left | 13 |
| `->` | right | 14 |
| `\|>` and `<\|` (xp pipe-operators) | left/right | 15 |

- `a ? path`: false if any intermediate missing.
- `a |> f` ≡ `f a`; `f <| a` ≡ `f a`.
- `+`: numbers; strings (merge contexts); path+path→path; path+str→path (str needs
  EMPTY context); str+path→str (path copied to store). Int-only→int; any float→float.
  Division by zero, int overflow = error.
- `//` right wins; strict in both sets to WHNF, not in values.
- `>` ≡ swapped `<`; `<=` ≡ `!(b<a)`; `>=` ≡ `!(a<b)`. Comparison: arithmetic numbers,
  lexicographic strings/paths, item-wise lists.
- `==` sets: sorted names then values; lists: length then items; distinct functions
  false BUT value-identity opt (`let x={x=x;}; in x==x` → true). Strict in both args;
  partial strictness into composites.
- `&& \|\| ->` short-circuit; `&&` binds tighter (`A || B && C` ≡ `A || (B&&C)`, DNF).

## Evaluation

Call-by-need, memoized thunks (expr + closure), demand to WHNF. `let` bindings, params,
values memoize; function CALLS do not (bind to reuse). Order unspecified beyond data
deps. Lists strict in length, lazy in elements. Infinite recursion = value-level cycle;
stack overflow = calls beyond `max-call-depth`.

## Builtins

All `builtins.<name>`; ALSO global: `derivation derivationStrict abort baseNameOf break
dirOf false fetchGit fetchMercurial fetchTarball fetchTree fromTOML import isNull map
null placeholder removeAttrs scopedImport throw toString true`. Feature-detect:
`if builtins ? hasContext then … else …`. Frozen stable interface; prefer nixpkgs `lib`
for curated wrappers.

errors/debug:
- `abort s` — unrecoverable error (query cmds do NOT skip).
- `throw s` — error; `nix-env -qa`-style queries skip throwing drvs.
- `tryEval e` → `{success,value}` — shallow; catches only throw/assert; message withheld by design.
- `addErrorContext ctx v` — append ctx to errors from forcing v itself; return v.
- `warn s v` — stderr warning, return v; `abort-on-warn`, `debugger-on-warn`.
- `trace e v` — print e's AST to stderr, return v; `traceVerbose` = only with `--trace-verbose`.
- `break v` — REPL pause under `--debugger`, else v.
- `seq e1 e2` — force e1 to WHNF, return e2; `deepSeq` — force nested values.
- `unsafeGetAttrPos s set` — attr source position.

values/types:
- `builtins` set · `true` `false` `null` · `langVersion` int · `nixVersion` str · `storeDir` str.
- `currentSystem` (eval-system/system; impure only) · `currentTime` (unix secs, memoized per eval; impure only).
- `nixPath` (search-path entries) · `getEnv s` (env var or `""`).
- `typeOf e` → `"int" "bool" "string" "path" "null" "set" "list" "lambda" "float"`.
- `isInt isFloat isBool isString isPath isNull isAttrs isList isFunction e`.

math/versions:
- `add sub mul div e1 e2` · `bitAnd bitOr bitXor e1 e2` · `ceil floor n` → NixInt (error on overflow/non-number).
- `lessThan e1 e2` — two numbers, strings, or paths (same class).
- `compareVersions s1 s2` → -1/0/1 (nix-env -u order) · `splitVersion s` → components.
- `genList f len` → `[f 0 … f (len-1)]` · `foldl' op nul list` — strict, constant-stack left fold (`op acc elem`).

strings/hashing:
- `toString e` — str; path raw; set via `__toString`/`outPath`; int; list space-joined; true→"1" false/null→"".
- `stringLength e` (bytes) · `substring start len s` (bytes; start≥0; len=-1→end; clamped).
- `baseNameOf x` (one trailing `/` dropped for strings) · `dirOf s`.
- `concatStringsSep sep list` · `replaceStrings from to s` (pairwise; `to` lazy).
- `match regex str` — extended POSIX RE, FULL match → groups | null · `split regex str` — non-matches interleaved with group lists.
- `parseDrvName s` → `{name,version}` (first dash not before a letter).
- `hashFile type p` `hashString type s` — base16; md5|sha1|sha256|sha512.
- `convertHash {hash,hashAlgo?,toHashFormat}` — → base16|nix32(base32)|base64|sri; hashAlgo optional for SRI/`algo:hex`.
- `toJSON e` `fromJSON s` (set→object, drv→output str, path→copied store path) · `fromTOML s` (no toTOML) · `toXML e`.
- `toFile name s` — str → store file path; mutual refs illegal; no drv outputs (nixpkgs writeTextFile).
- `placeholder output` — build-time output placeholder.

store/paths:
- `findFile searchPath lookupPath` — lookup-path resolution.
- `path {path,name?,filter?,recursive?=true,sha256?}` — copy path to store under `name`; recursive=false = flat hash (file only); sha256 → pure-eval-safe.
- `filterSource f src` — pred `path: type: bool` (regular|directory|symlink|unknown; dir drop = subtree). ⚠ not for store paths (name churn → rebuilds).
- `readFile p` · `readDir p` → entry→type set · `readFileType p` · `pathExists p`.
- `storePath p` — ref EXISTING store path, no re-copy (plain path copies → new hash); impure only.
- `fetchurl url|{url,name?}` — no restricted eval.
- `fetchTarball url|{url,sha256}` — unpacked tree; `tarball-ttl` cache; no restricted eval.
- `fetchGit url|{url,name?,rev?,ref?,submodules?,allRefs?,shallow?,lfs?,exportIgnore?,verifyCommit?,publicKey?,keytype?,publicKeys?}` — ref default HEAD (`refs/heads/` prefix unless starts `refs/`); local dir w/o rev/ref = worktree contents; signing verify needs xp verified-fetches.
- `fetchMercurial` — legacy; prefer `fetchTree {type="hg";}`.
- `fetchTree input` (xp fetch-tree) — file|path|git|github|gitlab|sourcehut|hg|tarball|indirect → `{outPath,narHash,rev,shortRev,lastModified,…}`; idempotent; narHash → store/substituters first.
- `fetchClosure {fromStore,fromPath,toPath?|inputAddressed?}` (xp fetch-closure) — closed path from binary cache → string w/ context; toPath (CA rewrite) needs no trusted keys.
- `getFlake ref` (xp flakes; locked unless `--impure`) · `parseFlakeRef ref` · `flakeRefToString attrs`.
- `toPath s` — DEPRECATED: `/. + "/abs"`.
- `outputOf drvRef outName` (xp dynamic-derivations) — known output path else placeholder; chainable; CLI `^`.

attrsets/lists:
- `attrNames set` (sorted) · `attrValues set` · `catAttrs a list` (present values).
- `getAttr s set` (dynamic `.`, abort if missing) · `hasAttr s set` (dynamic `?`, single name).
- `removeAttrs set list` (missing OK) · `intersectAttrs keys set` (values from set).
- `listToAttrs [ {name,value} ]` — FIRST dup wins.
- `map f l` · `mapAttrs f attrs` — per-item lazy; `f` itself forced.
- `filter pred l` · `partition pred l` → `{right,wrong}` · `all any pred l` · `elem x xs` (short-circuit).
- `length l` · `head l` (O(1), aborts empty/non-list) · `tail l` (O(n) ⚠) · `elemAt l n` (0-based, OOB fatal).
- `concatLists lol` · `concatMap f l` (faster map+concat).
- `sort cmp list` — stable; cmp must be strict weak ordering else unspecified.
- `groupBy strFn l` → set of lists · `zipAttrsWith f l` (f name values).
- `functionArgs f` — names → has-default bool (plain lambda → `{}`).
- `genericClosure {startSet, operator}` — closure deduped by `key` until fixpoint.
- `derivation attrs` — see below; `derivationStrict` — strict variant (global).

string-context ops:
- `getContext s` → `{path=true}` | `{outputs=[…]}` | `{allOutputs=true}` per path · `hasContext s` · `appendContext s ctx`.
- `addDrvOutputDependencies s` — constant .drv → derivation-deep (safe) · `unsafeDiscardOutputDependency s` — inverse (⚠).
- `unsafeDiscardStringContext s` — empty-context copy (⚠ forgets deps).

## Derivations

`derivation attrs` takes a set, RETURNS a set; the `.drv` store object is an evaluation
side effect. Required: `name` (→ `<hash>-<name>.drv`, outputs `<hash>-<name>[-output]`),
`system`, `builder` (path|str executable). Optional: `args` (list str, default []),
`outputs` (default ["out"]), advanced attrs. Every other attr → builder env var:
strings unchanged; ints/floats decimal; path copied to store; derivation built first
(var = default output); lists space-joined; `true`→"1", `false`/`null`→"". Result: attr
per output + `outPath`/`drvPath`; FIRST output = default (`drv` ≡ `drv.lib` if lib
first); `out` omits the name suffix in store paths.

### Advanced attributes

Kind (only these combos valid):
- Input-addressed — default; no hash attrs (`__contentAddressed=false` allowed, xp check).
- Fixed-output — ALL of `outputHash` (hex|nix32|SRI; SRI implies algo) +
  `outputHashAlgo` (blake3|sha1|sha256|sha512|null only-with-SRI) + `outputHashMode`
  ("flat" default | "recursive" ≙ "nar" (2.21+) | "text" (xp dynamic-derivations) |
  "git" (xp git-hashing)); algo+mode are a pair, one alone errors.
- Floating CA — `__contentAddressed=true` + algo + mode, NO outputHash; xp `ca-derivations`.

Output checks (items: context strings or own output names, e.g. `"out"`):
- `allowedReferences=[]` — no runtime deps on inputs (self = `"out"`).
- `allowedRequisites=[foobar]` — whole closure ⊆ list.
- `disallowedReferences=[foo]` — no direct dep. `disallowedRequisites=[foo]` — no closure dep.
- `outputChecks.<out> = { allowedReferences | allowedRequisites | disallowedReferences
  | disallowedRequisites | maxSize | maxClosureSize | ignoreSelfRefs }`.
- `unsafeDiscardReferences.<out> = true` — structured only.

Other:
- `exportReferencesGraph = [ "graphName" path … ]` — graph → file in build dir.
- `passAsFile = [ "attr" ]` — value → temp file, builder env `attrPath`.
- `__structuredAttrs = true` — attrs as JSON; ⚠ top-level reference checks ignored →
  use `outputChecks`.
- `preferLocalBuild = true` · `allowSubstitutes = false` · `requiredSystemFeatures=[…]`
  (matches `system-features`) · `impureEnvVars = [ "http_proxy" … ]` (caller env → builder).

## Import from derivation (IFD)

Store-path expr into a filesystem builtin = IFD: `import`, `readFile`, `readFileType`,
`readDir`, `pathExists`, `filterSource`, `path {path=…}`, `hashFile`,
`scopedImport _ drv`. Evaluation pauses → store object realised → resumes. Costs: eval
finishes only after builds; paths discovered one at a time (sequential evaluator) →
realisation can't parallelize → slow. `allow-import-from-derivation = false` disables
IFD (build plan exists before realisation). Example: `"${builtins.readFile drv} world"`
builds drv during `nix-instantiate --eval --read-write-mode`.

## String contexts

String = bytes + unordered set of context elements; carries non-string values attached
by interpolation/concatenation so Nix keeps referenced paths valid. Interpolating a
derivation adds `{ drvPath = { outputs = ["out"]; }; }`. Kinds: **constant** (whole
path; `storePath`, path copies), **output** (per-output; flake inputs, placeholders),
**derivation-deep** (`allOutputs=true`: drv + all outputs + build closure; only via
`addDrvOutputDependencies`; pairs with `exportReferencesGraph`). Safe ops GROW contexts,
never shrink; context-empty ops (attr names, drv `name`, path+str) force explicit
`unsafeDiscard*`.

`${e}` accepts: string; path (→ copied store path); set with `__toString` (precedence)
or `outPath`. Else `cannot coerce … to a string`. Escapes: `"\${"` in `""`, `''${` in
`''`; `$${` literal anywhere. Paths interpolate (`./${foo}-${bar}.nix`); attr names
interpolate in definitions and selections.

## Gotchas

- `[ f x ]` = 2 elements; parenthesize calls in lists.
- `tail` O(n); `import` results carry no string context.
- Pure eval blocks currentSystem, currentTime, storePath, `~` paths, fetches, unlocked
  getFlake; restricted eval blocks fetchurl/unhashed fetchTarball.
