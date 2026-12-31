# GitHub MCP Tool Reference for PR Workflow (github_app group)

MCP only, via `tools.github_app.<function>` inside `run_typescript`. `owner` and `repo` required everywhere unless noted. Board-side tools (issue status, comments) are shared with the github-issues-kanban skill; see its tools.md for those.

## Session start

```ts
await tools.github_app.get_me({});

// Assigned issue: spec, type, labels, then comments
await tools.github_app.issue_read({ owner, repo, issue_number: 42, method: "get" });
await tools.github_app.issue_read({ owner, repo, issue_number: 42, method: "get_comments" });

// PR template search (check each path until one exists)
await tools.github_app.get_file_contents({ owner, repo, path: ".github/PULL_REQUEST_TEMPLATE.md" });
await tools.github_app.get_file_contents({ owner, repo, path: "pull_request_template.md" });
```

## Read files (also yields the blob SHA needed for updates)

```ts
// Single file on a branch; first text result reports the blob SHA
await tools.github_app.get_file_contents({
  owner, repo,
  path: "src/auth/tokens.ts",
  ref: "agent/42-expired-tokens",   // or refs/heads/agent/42-expired-tokens
});

// Directory listing, reduced payload
await tools.github_app.get_file_contents({
  owner, repo,
  path: "src/auth",
  fields: ["name", "type", "sha"],
});
```

## Branch

```ts
// Check existence and protected branches
await tools.github_app.list_branches({ owner, repo, perPage: 100 });

// Create from an up-to-date base
await tools.github_app.create_branch({
  owner, repo,
  branch: "agent/42-expired-tokens",
  from_branch: "main",
});
```

## Commit changes

```ts
// Single file. Existing file: sha required, read it first with ref set to the branch.
await tools.github_app.create_or_update_file({
  owner, repo,
  path: "src/auth/tokens.ts",
  branch: "agent/42-expired-tokens",
  content: "...full new file content, not base64...",
  sha: "<blob sha from get_file_contents>",   // omit only for new files
  message: "fix(auth): reject refresh tokens after password change",
});

// Multiple files in one commit
await tools.github_app.push_files({
  owner, repo,
  branch: "agent/42-expired-tokens",
  files: [
    { path: "src/auth/tokens.ts", content: "..." },
    { path: "src/auth/tokens.test.ts", content: "..." },
  ],
  message: "fix(auth): reject refresh tokens after password change",
});

// Review your own diff before opening the PR
await tools.github_app.get_commit({
  owner, repo,
  sha: "agent/42-expired-tokens",
  detail: "full_patch",   // none | stats | full_patch
});
```

## Pull request

```ts
await tools.github_app.create_pull_request({
  owner, repo,
  title: "fix(auth): handle expired tokens",
  head: "agent/42-expired-tokens",
  base: "main",
  body: "Closes #42.\n\n## Summary\n...\n## Tests\n...",
  draft: false,
  reviewers: ["leader-login"],
  maintainer_can_modify: true,
});

// Mark ready after a draft, edit title/body, request reviewers
await tools.github_app.update_pull_request({
  owner, repo,
  pullNumber: 57,
  draft: false,
  reviewers: ["leader-login"],
});
```

## CI and review inputs

```ts
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_check_runs" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_status" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_diff" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_files" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_reviews" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_review_comments" });
```

## Review (leader)

```ts
// Optional automated pass first
await tools.github_app.request_copilot_review({
  owner, repo, pullNumber: 57,
  _confirmationReason: "Request an automated Copilot review on PR #57 before the leader review.",
});

// Simple verdict, submitted immediately
await tools.github_app.pull_request_review_write({
  owner, repo,
  method: "create",
  pullNumber: 57,
  event: "APPROVE",               // APPROVE | COMMENT | REQUEST_CHANGES
  body: "LGTM, acceptance criteria covered.",
});

// Complex review: pending, line comments, submit
await tools.github_app.pull_request_review_write({ owner, repo, method: "create", pullNumber: 57 });
await tools.github_app.add_comment_to_pending_review({
  owner, repo,
  pullNumber: 57,
  path: "src/auth/tokens.ts",
  line: 42,                       // last line of the range
  side: "RIGHT",                  // LEFT = old state, RIGHT = new state
  startLine: 40,                  // optional, multi-line range
  startSide: "RIGHT",
  subjectType: "LINE",            // LINE | FILE
  body: "This check runs before the expiry validation, so expired tokens pass.",
});
await tools.github_app.pull_request_review_write({
  owner, repo,
  method: "submit_pending",
  pullNumber: 57,
  event: "REQUEST_CHANGES",
  body: "One blocking issue, see line comment.",
});
```

## Merge (leader, after explicit user authorization)

```ts
// If the branch is behind base
await tools.github_app.update_pull_request_branch({
  owner, repo,
  pullNumber: 57,
  _confirmationReason: "Update PR #57 branch with latest main before merging.",
});
// then re-check get_check_runs

await tools.github_app.merge_pull_request({
  owner, repo,
  pullNumber: 57,
  merge_method: "squash",         // merge | squash | rebase
  commit_title: "fix(auth): handle expired tokens (#57)",
  commit_message: "Closes #42.",
});
```

## Board sync calls (shared with the kanban skill)

```ts
await tools.github_app.add_issue_comment({ owner, repo, issue_number: 42, body: "PR #57 open. Tests: <evidence>." });

await tools.github_app.update_issue_status({
  owner, repo,
  issue_number: 42,
  status: "In review",            // In progress | In review | Done
  _confirmationReason: "Move issue #42 to In review now that PR #57 is open.",
});
```
