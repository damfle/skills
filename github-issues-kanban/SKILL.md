---
name: github-issues-kanban
description: |
  Use this skill when acting as a leader/orchestrator agent that manages work through GitHub Issues as a Kanban board, using the GitHub MCP connector only. Built on native GitHub Issues features: planning statuses (Draft, Backlog, Todo, In progress, In review, Done) as columns, issue types, issue fields for P0-P4 priority, sub-issues for epics, milestones for releases. Covers issue lifecycle, dispatching issues to worker agents, status tracking, and pull request sync.
---

# GitHub Issues Kanban (Leader Agent, MCP only)

Use GitHub Issues as the shared Kanban board between a leader agent and worker agents, built only on native GitHub Issues features and the GitHub MCP connector. The board is the single source of truth: if it is not on the board, it does not exist.

Native building blocks:

- Columns: the issue's native planning status, read and written with `update_issue_status` and `issue_write`. No Projects, no column labels.
- Done: planning status `Done`, which closes the issue as completed.
- Type: native issue types (`list_issue_types`), with conventional-commit labels as fallback.
- Priority: native issue field `Priority` with options P0-P4 (`list_issue_fields`), with labels as fallback.
- Epic breakdown: parent issues and sub-issues.
- Releases and sprints: milestones (assign only, see limits below).

## Tooling

GitHub MCP connector only (`github_app` tool group). Do not use the gh CLI. Full argument reference in [tools.md](tools.md).

Session start, once:

1. `get_me` to confirm the authenticated identity and permissions.
2. Resolve and cache `owner` and `repo`.
3. `list_issue_types` for the repo: cache valid type names. If empty, issue types are not enabled; use the fallback labels.
4. `list_issue_fields` for the repo: cache field names and, for single-select fields, valid option names. Look for a `Priority` field with options P0-P4.

Tool notes:

- `update_issue_status` and `sub_issue_write` require a `_confirmationReason`: one short user-facing sentence saying what the call does and why.
- `issue_write` with method `update` and a `labels` argument replaces the label set: always send the full desired labels, not just the delta.
- Always set a state reason when closing (`completed`, `not_planned`, `duplicate`), via `update_issue_status` or `issue_write` `state_reason`.
- Use `search_issues` before creating issues to avoid duplicates. Use `fields` parameters to keep responses small; paginate with `perPage` and cursors.

## Board Model

Columns are native planning statuses:

| Column | Status value | Meaning |
| --- | --- | --- |
| Draft | `Draft` | Early idea, not yet specified or accepted |
| Backlog | `Backlog` | Accepted, not yet specified or scheduled (default for new issues) |
| To Do | `Todo` | Specified, dispatchable |
| In Progress | `In progress` | A worker agent has claimed it |
| In Review | `In review` | PR open, awaiting review and merge |
| Done | `Done` | Merged, verified; closes the issue as completed |

Terminal states also available: `Not planned` and `Duplicate` (both close the issue; Duplicate requires `duplicate_of`).

Flow: `Draft` -> `Backlog` -> `Todo` -> `In progress` -> `In review` -> `Done`. Changes requested during review move the card back to `In progress` with a comment naming the requested changes.

Blocked has no native status. Use a `blocked` label as an overlay on any column, plus a comment naming the blocker and the previous status. On unblock, remove the label and return to the previous status. This is the only workflow label; everything else is native.

Type, priority, scope:

- Type: set the native issue type from `list_issue_types` (for example Bug, Feature, Task). If issue types are not enabled, fall back to one conventional-commit type label: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `revert`. Mapping for PR titles: Bug = `fix`, Feature = `feat`, Task = `chore`.
- Priority: set the native `Priority` field to `P0`-`P4` via `issue_write` `issue_fields` (`field_name: "Priority"`, `field_option_name: "P1"`). P0: critical, drop everything. P1: high. P2: normal, default. P3: low. P4: nice-to-have. If no Priority field exists, fall back to one `P0`-`P4` label.
- Scope: labels named exactly as the conventional commit scope, meaning the part in parentheses in `type(scope): message`, for example label `auth` for `fix(auth): ...`. One per component concerned.
- Consistency rule: PR title and commits follow `type(scope): description`, derived from the issue's type and scope labels. An issue of type Bug with scope label `auth` yields `fix(auth): <description>`.

One-time setup (human, in the GitHub UI, since the MCP cannot create these): enable issue types if wanted, create the `Priority` single-select field with options P0-P4, create scope labels and the `blocked` label. Agents verify availability at session start and use fallbacks when missing.

## Leader Workflow

1. Discover. List open issues per column with `search_issues` (`status:"In progress"` qualifier, scoped to owner/repo) or `list_issues`. Report board state before acting.
2. Plan. Break objectives into issues small enough for one worker session (one PR, one concern). Write the spec in the issue body (template below). Create with `issue_write` (method `create`): set type, Priority field, scope labels, assignees. Use `parent_issue_number` or `sub_issue_write` to attach work to a parent epic. Move issues along `Draft` -> `Backlog` -> `Todo` as they are accepted and specified.
3. Dispatch. Assign the worker with `issue_write` (method `update`, `assignees`) and post a comment naming the expected branch `agent/<issue-number>-<slug>`. The worker then claims the issue per the Worker Contract.
4. Track. On each check-in, re-list the board. Verify each card matches reality per the Worker Contract transition table. Stale in-progress issues (no comment or push within the agreed window) get a ping comment, then the blocker procedure.
5. Review. The worker sets `In review` when opening the PR (`Closes #N` in the PR body). The leader reviews with `pull_request_read` (get, get_check_runs, get_files) and `pull_request_review_write` (APPROVE or REQUEST_CHANGES). Requesting changes moves the card back to `In progress`.
6. Merge and close. After authorization, merge with `merge_pull_request`, verify acceptance criteria, comment the verification result, set status `Done` with `update_issue_status`.

## Issue Anatomy (required fields)

Every issue created by the leader uses this body template:

```markdown
## Context
Why this exists, links to parent issue or docs.

## Acceptance criteria
- [ ] Criterion 1, verifiable
- [ ] Criterion 2, verifiable

## Scope
Files, services, or systems concerned. What is explicitly out of scope.

## Definition of done
Tests pass, PR merged, verification comment posted.
```

## Worker Contract (subagents)

Assignment is a commitment, not a suggestion. A subagent assigned to an issue MUST take it and MUST keep its board card current at every step. The board state must always match reality; work done without a board update does not count as done.

### Required board updates per transition

| Moment | Action | Required comment |
| --- | --- | --- |
| On assignment | `update_issue_status` -> `In progress` | Claim: worker name, branch `agent/<n>-<slug>`, one-line approach |
| During work | status unchanged | Progress note at each milestone and at least at every check-in window; push links count |
| PR opened | `update_issue_status` -> `In review` | PR link, summary of changes, test evidence |
| Changes requested | `update_issue_status` -> `In progress` | Requested changes named, fix plan |
| Blocked | add `blocked` label (full label set via `issue_write`) | Exact blocker, previous status, what is needed to unblock, from whom |
| Unblocked | remove `blocked` label, restore previous status | What changed, resumption plan |
| PR merged | none (leader closes) | Comment: merge link, verification results against acceptance criteria |

### Rules

1. Claim immediately. On discovering an issue assigned to you, do the claim transition above in the same session. Never leave an assigned issue sitting in `Todo`.
2. Update as you go. Every transition happens in the same work session as the event it reflects, not batched at the end. A card that lags reality is a contract violation.
3. Never drop silently. If you cannot proceed, do the blocked transition. An assigned issue with no comment is a violation even if you are working on it.
4. No cherry-picking. Do not pick a different issue while your assigned one sits untouched. Do not unassign yourself; only the leader reassigns.
5. Push back early. If the spec is wrong or the scope is too large, say so in a comment within the first work session. The leader splits or rewrites the issue.
6. Never merge or close your own issue. After the PR is merged, post the verification comment; the leader sets `Done`.
7. Conventional commits. Branch, commit messages, and PR title follow `type(scope): description`, using the issue's type and scope. Breaking changes use `type!: description` or a `BREAKING CHANGE:` footer.

Leader enforcement: during Track, any issue assigned to a worker with no acknowledgment comment counts as stale immediately, not after the timeout window. Any in-progress issue whose latest comment predates the check-in window gets a ping, then the blocker procedure. Ping once, then escalate to the user.

## Milestones (limited support)

The MCP connector can assign an existing milestone to an issue (`issue_write` `milestone` parameter, numeric) but cannot list or create milestones. Rules:

- The leader assigns milestone numbers when dispatching, if the user has provided them.
- If milestone creation or listing is needed, ask the user; do not guess milestone numbers.
- Track per milestone where possible: report open/closed counts for the issues you know belong to it.

## Concurrency and Safety

- One worker per issue; one issue per worker at a time.
- Never rewrite another agent's issue body; append comments instead.
- Status changes, label updates, and comments are the only board mutations workers do; leaders also create issues, manage types, fields and milestones, review and merge PRs, and close issues.
- Destructive actions (close, merge, delete branch, force push) require explicit user authorization.
- If a write fails validation (bad type name, bad field option), re-read `list_issue_types` or `list_issue_fields` and retry with valid values; do not guess.

## Reporting

Board summaries are short and factual: counts per status, then per-issue one-liners (`#42 In progress worker-3, last update 2h ago`). Escalate blocked items with the blocker named, not just the label.
