---
name: github-pr-workflow
description: |
  Companion skill to github-issues-kanban. Use when executing a Kanban issue as a worker agent, or reviewing and merging as the leader: branch naming, conventional commits, file edits, pull requests, CI checks, reviews, and merge, via the GitHub MCP connector only. Shares the kanban skill's conventions for branches, commit types, and board status sync.
---

# GitHub PR Workflow (companion to github-issues-kanban)

Execute the code side of a Kanban issue: branch, commits, pull request, CI, review, merge. Board management itself belongs to the `github-issues-kanban` skill; this skill handles everything between claiming an issue and closing it. GitHub MCP connector only (`github_app` tool group), no gh CLI. Exact argument shapes in [tools.md](tools.md).

## Shared conventions (must match the kanban skill)

- Branch name: `agent/<issue-number>-<slug>`, for example `agent/42-expired-tokens`.
- Conventional commits everywhere: `type(scope): description`. Type and scope come from the issue's native type and scope labels. Mapping: Bug = `fix`, Feature = `feat`, Task = `chore`. Other valid types: `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `revert`.
- Breaking changes: `type!: description` or a `BREAKING CHANGE:` footer.
- PR title follows the same conventional commit form; the PR body contains `Closes #<issue-number>`.
- Board sync: claiming sets the issue to `In progress`, opening the PR sets `In review`, review changes requested sets it back to `In progress`, and only the leader sets `Done` after merge. Every transition includes a comment on the issue.

## Session start (worker)

1. `get_me`, resolve and cache `owner` and `repo`.
2. Read the assigned issue with `issue_read` (method `get`, then `get_comments`): acceptance criteria, type, scope labels, priority, technical notes from the leader.
3. Read the target files with `get_file_contents` before editing anything. Note the blob SHA of each existing file you will modify; updates require it.
4. Check for a PR template: `get_file_contents` on `.github/PULL_REQUEST_TEMPLATE.md`, then `pull_request_template.md` at the repo root. If present, structure the PR body with it.

## Worker workflow

1. Claim. Per the kanban Worker Contract: comment on the issue, set status `In progress` with `update_issue_status`.
2. Branch. Check `list_branches` that the branch does not already exist, then `create_branch` with `from_branch` set to the up-to-date base branch (usually `main`). Never commit directly to the base branch.
3. Implement. Small, focused changes. Use `create_or_update_file` for single-file edits (pass the blob `sha` for existing files, `ref` set to your branch when reading it) and `push_files` for multi-file changes in one commit. One logical change per commit.
4. Commit messages. Conventional commits, imperative mood, describing the change not the file list. Example: `fix(auth): reject refresh tokens after password change`.
5. Self-check. Re-read modified files with `get_file_contents` on your branch, review the diff with `get_commit` (detail `full_patch` on your head commit) before opening the PR. Verify each acceptance criterion from the issue.
6. Open the PR. `create_pull_request` with the conventional title, `Closes #N` and a summary plus test evidence in the body, requesting the leader as reviewer. Use `draft: true` for early feedback, then `update_pull_request` with `draft: false` when ready.
7. Board sync. Comment the PR link on the issue and set status `In review`.
8. CI. Monitor with `pull_request_read` (method `get_check_runs` and `get_status`). Never mark ready or merge with failing checks. Fix forward with new commits; if the failure is unrelated to your change, say so on the issue.
9. Review loop. Address feedback with new commits on the same branch, reply on the issue, keep status `In review`. If the leader requests changes, the leader moves the card back to `In progress`; move it to `In review` again when the new PR state is ready.
10. Merged. Post the verification comment on the issue (merge link, acceptance criteria results). The leader sets `Done`. Never merge or close your own issue.

## Leader workflow (review and merge)

1. Review inputs: `pull_request_read` methods `get`, `get_diff`, `get_files`, `get_check_runs`. Verify the PR matches the issue's acceptance criteria and scope.
2. Optional automated pass: `request_copilot_review` before your own review.
3. Simple verdict: `pull_request_review_write` method `create` with `event` `APPROVE`, `COMMENT`, or `REQUEST_CHANGES`. Complex review: create a pending review, add line comments with `add_comment_to_pending_review`, then `submit_pending`.
4. If changes are requested, set the issue back to `In progress` with a comment naming the requested changes.
5. Before merging, if the branch is behind, `update_pull_request_branch` (requires `_confirmationReason`) and re-check CI.
6. Merge only after explicit user authorization: `merge_pull_request` with `merge_method` per repo convention (`squash` recommended) and a conventional `commit_title`, for example `fix(auth): handle expired tokens (#57)`.
7. Close the loop: verification comment on the issue, then `update_issue_status` to `Done`.

## Safety

- Never push directly to the default or protected branches; always work on `agent/<n>-<slug>` branches.
- Never merge, close issues, or update a PR branch without the required authorization; `update_pull_request_branch`, `request_copilot_review`, and `update_issue_status` need a `_confirmationReason` stating what and why.
- Never commit secrets, tokens, or credentials. If a secret lands in a commit, say so immediately; do not try to hide it.
- Updating an existing file without its current blob `sha` will fail; re-read with `get_file_contents` (`ref` set to your branch) and retry. Do not guess SHAs.
- If CI fails on an unrelated flake, report it on the issue instead of merging around it.
- Keep PRs small: one issue, one concern, one PR. If the diff grows beyond the issue scope, stop and comment on the issue.
