# Agent Skills

A collection of reusable procedural knowledge for AI coding agents. Each skill is a self-contained directory with a `SKILL.md` file: YAML frontmatter describing when the skill applies, plus a structured body of steps, pitfalls, and verification criteria.

## What these are

Skills are **procedural memory** — they capture *how* to do something, not just what happened. They encode workflows distilled from real experience: the trial-and-error paths, the failure modes, the shortcuts that actually work. An agent loads a skill when a task matches its description, so the knowledge is applied exactly when it matters and nowhere else.

## Structure

Each skill directory contains a single `SKILL.md` with:

- **Frontmatter** — `name` (unique identifier), `description` (the trigger signal used for discovery), optional metadata like license and version.
- **Body** — structured sections such as *When to Use*, *Procedure*, *Pitfalls*, and *Verification*. Prefer structured fields over free-form prose so the content renders consistently.

## Design principles

- **Scoped deliberately** — skills tied to a specific repo's paths and conventions are scoped as `project`; portable workflows are scoped as `global`.
- **Description-driven discovery** — the `description` field is the only field used for indexing, so trigger phrases a user would actually type belong there, not buried in the body.
- **One concern per skill** — overlapping skills are split rather than merged, so an agent can load exactly what it needs.
- **Battle-tested content** — skills capture what was learned from doing the work, including corrections and tool quirks, not idealized theory.

## License

ISC. See [LICENSE](LICENSE).
