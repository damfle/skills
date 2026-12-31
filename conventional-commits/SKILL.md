---
name: "conventional-commits"
description: "Write, validate, or fix commit messages using the Conventional Commits v1.0.0 spec. Use when asked to write a commit message, \"conventional commit\", format a commit, enforce commitlint/commitizen conventions, tag/CHANGELOG/ SemVer-bump from commit history, or fix rejected commit messages like \"subject may not be empty\", \"type may not be empty\", or husky/commitlint hook failures."
version: 2
created: "2026-12-30"
updated: "2026-12-30"
---
## When to Use
Use whenever authoring or reviewing git commit messages, setting up commitlint/husky hooks, generating CHANGELOGs or semantic version bumps from history, or converting free-form commits to the conventional format. Not needed for repos whose maintainers use a different commit style — check the repo's existing history and CONTRIBUTING guidelines first and follow those.

## Procedure
1. Inspect the staged changes (`git diff --cached --stat` and the diff itself) to understand what the commit actually does and which subsystem it touches.
2. Pick the type: `feat` for a new user-facing feature (→ SemVer MINOR), `fix` for a bug patch (→ SemVer PATCH), or one of the allowed extra types (`build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`, `revert`, ...) which have no implicit SemVer effect unless they carry a BREAKING CHANGE. If the change fits multiple types, split it into multiple commits.
3. Optionally add a scope: a noun in parentheses naming the section of the codebase, e.g. `fix(parser):`. Scope is about the code area, not the file.
4. Write the header as `<type>[optional scope][!]: <description>` — the terminal colon and ONE space after it are REQUIRED. The description is a short summary immediately after the colon; keep it imperative and lowercase-consistent (any casing is legal, but be consistent across the repo).
5. Mark breaking changes: append `!` immediately before the colon (e.g. `feat(api)!: ...`), and/or add a footer `BREAKING CHANGE: <description>` (uppercase text, colon, space). If `!` is used, the BREAKING CHANGE footer MAY be omitted and the description describes the break. Both may appear together.
6. If more context is needed, add a body: exactly one blank line after the description, then free-form paragraphs separated by blank lines.
7. Add footers after another blank line, one per `Token: value` or `Token #value` lines. Footer tokens use `-` instead of spaces (e.g. `Acked-by: Name`, `Refs: #123`, `Closes: 456`). `BREAKING CHANGE` (and hyphenated `BREAKING-CHANGE`) are the only multi-word tokens allowed. Footer values may contain spaces/newlines; a new valid token starts the next footer.
8. Commit with `git commit -m "header" -m "body paragraph" -m "Footer: value"` (each -m becomes a paragraph separated by a blank line) and, if the repo has commitlint, confirm the message passes the hook.
9. For reverts, prefer `revert: <summary>` with a `Refs: <sha1>, <sha2>` footer listing the reverted commits. To fix a wrong type before merge/release, use `git rebase -i` to reword.
10. Validate with commitlint if installed: `git log -1 --format=%B | npx commitlint` or `echo 'feat(api)!: message' | npx commitlint`. Remember units are case-insensitive EXCEPT BREAKING CHANGE, which MUST be uppercase.

## Examples
```
# Simple
feat: allow provided config object to extend other configs

# With scope
docs: correct spelling of CHANGELOG
feat(lang): add Polish language

# Breaking change via !
feat!: send an email to the customer when a product is shipped
feat(api)!: send an email to the customer when a product is shipped

# Breaking change via footer
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files

# Both ! and footer
feat!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.

# Multi-paragraph body + multiple footers
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue but are
obsolete now.

Reviewed-by: Z
Refs: #123

# Revert
revert: let us never again speak of the noodle incident

Refs: 676104e, a215868
```

## Pitfalls
- Missing space after the colon (`feat:new thing`) is invalid — the terminal colon AND one space are REQUIRED.
- Forgetting the blank line between description and body makes the body merge into the header or parse as a bogus footer.
- `BREAKING CHANGE` written as `breaking change` or `Breaking-change` in a footer is invalid — that token MUST be uppercase (`BREAKING-CHANGE` with a hyphen is the allowed synonym).
- Putting `!` anywhere other than immediately before the colon (e.g. after the description) does not mark a breaking change.
- One commit mixing a feature and a fix: the spec's answer is to split into multiple commits rather than pick one type.
- Using a typo'd type like `feet:` won't break git, but release/changelog tooling will silently skip the commit.
- commitlint's default config (@commitlint/config-conventional, from the Angular convention) enforces extra limits — header ≤100 chars, lower-case subject, closed type list. Repo config overrides the spec's permissiveness, so check commitlint.config.* before committing.
## Verification
1. Header matches `^(feat|fix|[a-z]+)(\([^)]+\))?!?: .+` — type, optional (scope), optional !, colon, space, non-empty description.
2. If breaking: either `!` before the colon or a `BREAKING CHANGE: ...` footer is present.
3. Body (if any) starts exactly one blank line after the description; footers (if any) start after one blank line following the body, each as `Token: value` or `Token #value`.
4. Running `git log -1 --format=%B | npx commitlint` (when commitlint is configured) exits 0.