---
name: "semver"
description: "Apply Semantic Versioning (SemVer) rules: assigning/incrementing MAJOR.MINOR.PATCH versions, pre-release and build metadata, version precedence/comparison, validating semver strings with regex, git tags and release versioning questions. Use when asked about semver, version numbers, breaking-change version bumps, \"is 1.2.3-alpha valid\", comparing versions, how to version a release, or validating a CHANGELOG/release version."
version: 1
created: "2026-12-30"
updated: "2026-12-30"
---
## When to Use
Use when naming, bumping, comparing, or validating software version numbers under the semver.org specification (v2.0.0), deciding whether a change is major/minor/patch, working with pre-release (1.0.0-rc.1) or build metadata (1.0.0+build.5) versions, or writing regex/validation for semver strings. Not for package-manager-specific range syntaxes (caret/tilde) beyond how they relate to semver compatibility.

## Procedure
1. Declare a public API first (rule 1): SemVer only makes sense once the public API is documented or enforced by code; it must be precise and comprehensive.
2. Normal version form (rule 2): X.Y.Z where X=major, Y=minor, Z=patch — non-negative integers, NO leading zeroes, each element increments numerically (1.9.0 -> 1.10.0 -> 1.11.0, not 1.10.0 -> 1.20.0 style skipping).
3. Immutability (rule 3): once released, the contents of that version MUST NOT be modified; any modification is a NEW version.
4. Initial development (rule 4): major version zero (0.y.z) means anything MAY change; the public API is not stable. Start at 0.1.0 and increment the minor for each release.
5. 1.0.0 (rule 5): defines the public API. Release 1.0.0 when the software is used in production, users depend on a stable API, or you worry a lot about backward compatibility.
6. Bump PATCH (rule 6): x.y.Z (x>0) ONLY for backward compatible bug fixes (internal changes fixing incorrect behavior, no public API change).
7. Bump MINOR (rule 7): x.Y.z (x>0) for new backward compatible functionality in the public API, or when any public API functionality is marked deprecated. MAY be bumped for substantial private-code improvements; MAY include patch changes. Reset patch to 0.
8. Bump MAJOR (rule 8): X.y.z (X>0) for ANY backward incompatible change to the public API. MAY include minor+patch changes. Reset minor and patch to 0.
9. Deprecation workflow: (1) update docs to announce the deprecation, (2) ship a MINOR release containing the deprecation; only remove the functionality in a LATER major release — at least one minor release must carry the deprecation so users can transition.
10. Pre-release (rule 9): append a hyphen + dot-separated identifiers after patch, e.g. 1.0.0-alpha, 1.0.0-alpha.1, 1.0.0-0.3.7, 1.0.0-x.7.z.92, 1.0.0-x-y-z.--. Identifiers: ASCII alphanumerics and hyphens [0-9A-Za-z-] only, non-empty; NUMERIC identifiers MUST NOT have leading zeroes. Pre-releases are unstable and rank BELOW the associated normal version.
11. Build metadata (rule 10): append '+' + dot-separated identifiers after patch or pre-release, e.g. 1.0.0+20130313144700, 1.0.0-beta+exp.sha.5114f85. Same character rules, non-empty, but leading zeroes ARE allowed in numeric-looking build identifiers. Build metadata is IGNORED for precedence — versions differing only in build metadata have equal precedence.
12. Precedence comparison (rule 11): compare major, then minor, then patch NUMERICALLY (build metadata excluded). Example: 1.0.0 < 2.0.0 < 2.1.0 < 2.1.1. If equal, a pre-release < its normal version (1.0.0-alpha < 1.0.0). For two pre-releases with the same core, compare dot-separated identifiers left to right: (a) all-digit identifiers compare numerically, (b) identifiers with letters/hyphens compare lexically in ASCII sort order, (c) numeric identifiers always rank LOWER than non-numeric, (d) a larger set of identifiers outranks a smaller set when all preceding ones are equal. Canonical chain: 1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0.
13. Formal syntax: the complete Backus–Naur Form grammar for valid semver strings is bundled at `grammar.bnf` next to this SKILL.md — consult it when writing parsers/validators. Validate with the official regex (named groups version, regex101.com/r/Ly7O1x): ^(?P<major>0|[1-9]\d*)\.(?P<minor>0|[1-9]\d*)\.(?P<patch>0|[1-9]\d*)(?:-(?P<prerelease>(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\.(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\+(?P<buildmetadata>[0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?$  — or the numbered-group ECMA/PCRE-compatible version (regex101.com/r/vkijKf): ^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)(?:-((?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*)(?:\.(?:0|[1-9]\d*|\d*[a-zA-Z-][0-9a-zA-Z-]*))*))?(?:\+([0-9a-zA-Z-]+(?:\.[0-9a-zA-Z-]+)*))?$
14. Dependency ranges: express compatibility as >= the version introducing needed functionality, < the next major (Firetruck needing Ladder 3.1.0 features -> '>=3.1.0 <4.0.0'), avoiding version lock (too tight) and version promiscuity (too loose).
15. Correcting mistakes: if a backward incompatible change was accidentally released as a minor, fix it and release a NEW minor restoring compatibility — never modify an existing release; optionally document/inform users about the offending version. If the code accidentally broke more than the version implies (breaking change in a patch release), use judgment: a major release may be better if users are drastically affected.
16. Updating your own dependencies without changing the public API is compatible: patch bump if the dependency update fixed a bug, minor bump if it introduced new functionality (usually accompanied by new code).
17. State your compliance: link semver.org from your README so consumers know the rules.

## Pitfalls
- "v1.2.3" is NOT a semantic version — the "v" prefix (e.g. git tag v1.2.3) is a tag-name convention; the semver itself is "1.2.3".
- Leading zeroes are illegal in major/minor/patch (01.2.3 invalid) and in numeric PRE-release identifiers (1.0.0-01 invalid), but legal in build metadata (1.0.0+001 valid).
- Pre-release ordering is ASCII-lexicographic for non-numeric identifiers and numeric for digit-only ones, and numerics sort LOWER than alphanumerics — so beta.2 < beta.11 (not string-wise beta.11 < beta.2) and 1.0.0-1 < 1.0.0-alpha.
- Build metadata does NOT affect precedence: 1.0.0+a and 1.0.0+b are the same version for comparison purposes.
- Don't skip resetting lower components: minor bump must reset patch to 0; major bump must reset minor and patch to 0.
- Any deprecation of public API functionality requires a MINOR bump, and removal requires a MAJOR bump preceded by at least one minor release carrying the deprecation.
- Never edit an already-released version's contents, even to fix a spec violation — release a new version instead.
- There is no official size limit on the version string, but ~255 chars is overkill and some systems impose their own limits.
- Empty pre-release/build identifiers are invalid (1.0.0- and 1.0.0-alpha. are illegal); hyphens alone are allowed as identifiers (1.0.0-x-y-z.-- is valid).
- During 0.y.z you MAY break anything without a major bump — but at 1.0.0 the rules bind strictly; if your software is in production it should probably already be 1.0.0.

## Verification
1. Every candidate version string passes the official SemRegEx (named-group regex from semver.org) end-to-end anchored.
2. The bump type matches the change set: breaking public API change -> major; additive/back-compatible or deprecation -> minor; internal fix only -> patch.
3. Lower components are reset correctly (minor bump: patch=0; major bump: minor=0, patch=0).
4. Precedence sanity check: order released versions using rule 11 and confirm the new release sorts highest among released ones (build metadata excluded).
5. For deprecations: confirm a minor release shipped with the deprecation before any major removes it.
6. README/docs declare SemVer compliance with a link to https://semver.org/.