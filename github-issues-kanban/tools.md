# GitHub MCP Tool Reference (github_app group)

MCP only. No gh CLI. All calls go through `tools.github_app.<function>` inside `run_typescript`. Arguments below are the exact shapes; `owner` and `repo` are required on every call unless noted.

## Session start

```ts
// Identity and permissions
await tools.github_app.get_me({});

// Valid issue type names (empty = types not enabled, use fallback labels)
await tools.github_app.list_issue_types({ owner, repo });

// Custom fields incl. single-select options (look for "Priority" with P0-P4)
await tools.github_app.list_issue_fields({ owner, repo });
```

## Read the board

```ts
// Issues in one column. Statuses: Draft, Backlog, Todo, In progress, In review, Done, Not planned, Duplicate
await tools.github_app.search_issues({
  owner, repo,
  query: 'status:"In progress"',
  fields: ["number", "title", "state", "labels", "assignees", "updated_at", "type", "field_values"],
  perPage: 30,
});

// Overview list; paginate with pageInfo.endCursor passed as 'after'
await tools.github_app.list_issues({
  owner, repo, state: "OPEN",
  fields: ["number", "title", "state", "labels", "assignees", "updated_at", "field_values"],
  perPage: 30,
});

// Single issue with planning status, or its comments or labels
await tools.github_app.issue_read({ owner, repo, issue_number: 42, method: "get" });
await tools.github_app.issue_read({ owner, repo, issue_number: 42, method: "get_comments" });
await tools.github_app.issue_read({ owner, repo, issue_number: 42, method: "get_labels" });

// Check duplicates before creating
await tools.github_app.search_issues({ owner, repo, query: "login fails after password reset" });
```

## Create issues (leader)

```ts
await tools.github_app.issue_write({
  owner, repo,
  method: "create",
  title: "Handle expired tokens",
  body: "## Context\n...\n## Acceptance criteria\n- [ ] ...",
  status: "Todo",                    // create only: Draft | Backlog | Todo | In progress | In review; default Backlog
  type: "Bug",                       // only if list_issue_types returned types; null removes on update
  labels: ["auth", "blocked"],       // scope labels, blocked overlay; full desired set
  assignees: ["worker-login"],
  milestone: 3,                      // numeric, existing milestone only
  issue_fields: [                    // native fields, names from list_issue_fields
    { field_name: "Priority", field_option_name: "P1" },
  ],
  parent_issue_number: 10,           // optional: attach to a parent epic (create only)
});
```

## Update issues

```ts
// Assign, edit body, set labels (replaces the full set), close with reason
await tools.github_app.issue_write({
  owner, repo,
  method: "update",
  issue_number: 42,
  assignees: ["worker-login"],
  labels: ["auth", "P2"],            // replace semantics: send the full desired set
  state: "closed",
  state_reason: "completed",         // completed | not_planned | duplicate
  duplicate_of: 7,                   // required when state_reason is duplicate
});
```

## Move a card (planning status)

```ts
// Statuses: Draft | Backlog | Todo | In progress | In review | Done | Not planned | Duplicate
// Done, Not planned and Duplicate close the issue; others keep it open or reopen it.
await tools.github_app.update_issue_status({
  owner, repo,
  issue_number: 42,
  status: "In progress",
  duplicate_of: 7,                   // only for Duplicate
  _confirmationReason: "Move issue #42 to In progress because worker-3 claimed it.",
});
```

## Comments

```ts
await tools.github_app.add_issue_comment({
  owner, repo,
  issue_number: 42,                  // works for pull requests too
  body: "Claimed by worker-3. Branch: agent/42-short-slug. Approach: refresh flow.",
});
```

## Sub-issues (epic breakdown)

```ts
// Needs the sub-issue's numeric ID (not its number); get it from issue_read method get
await tools.github_app.sub_issue_write({
  owner, repo,
  method: "add",                     // add | remove | reprioritize
  issue_number: 10,                  // parent issue number
  sub_issue_id: 123456,              // numeric ID of the child issue
  replace_parent: true,              // optional, add only
  after_id: 123455,                  // optional, reprioritize only (or before_id)
  _confirmationReason: "Attach issue #42 as a sub-issue of epic #10 for the release breakdown.",
});

// Progress of an epic
await tools.github_app.issue_read({ owner, repo, issue_number: 10, method: "get_sub_issues" });
```

## Pull requests

```ts
// Open a PR. Title follows conventional commits from the issue's type and scope.
await tools.github_app.create_pull_request({
  owner, repo,
  title: "fix(auth): handle expired tokens",
  head: "agent/42-short-slug",
  base: "main",
  body: "Closes #42.\n\nSummary: ...\nTests: ...",
  draft: false,
  reviewers: ["leader-login"],
});

// Review inputs: details, CI, changed files
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_check_runs" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_files" });
await tools.github_app.pull_request_read({ owner, repo, pullNumber: 57, method: "get_reviews" });

// Simple review: create with event submits immediately
await tools.github_app.pull_request_review_write({
  owner, repo,
  method: "create",
  pullNumber: 57,
  event: "APPROVE",                  // APPROVE | COMMENT | REQUEST_CHANGES
  body: "LGTM, acceptance criteria covered.",
});

// Complex review: pending review, then comments, then submit
await tools.github_app.pull_request_review_write({ owner, repo, method: "create", pullNumber: 57 });
await tools.github_app.add_comment_to_pending_review({ owner, repo, pullNumber: 57, body: "...", path: "src/auth.ts", line: 42 });
await tools.github_app.pull_request_review_write({ owner, repo, method: "submit_pending", pullNumber: 57, event: "REQUEST_CHANGES", body: "..." });

// Merge (leader only, after explicit user authorization)
await tools.github_app.merge_pull_request({
  owner, repo,
  pullNumber: 57,
  merge_method: "squash",            // merge | squash | rebase
  commit_title: "fix(auth): handle expired tokens (#57)",
});

// Close the loop on the issue
await tools.github_app.add_issue_comment({ owner, repo, issue_number: 42, body: "PR #57 merged. Verified: <results>." });
await tools.github_app.update_issue_status({
  owner, repo, issue_number: 42, status: "Done",
  _confirmationReason: "Mark issue #42 Done now that PR #57 is merged and verified.",
});
```

## Labels

```ts
// Read one label (name, color, description). No create/update label tool exists:
// label setup is a one-time human action in the GitHub UI.
await tools.github_app.get_label({ owner, repo, name: "auth" });
```

## Limits of this connector

- No project (Projects v2) tools: the board relies on native planning statuses instead.
- No milestone list/create tools: assign existing milestones by number only, ask the user otherwise.
- No label create/update and no issue field/type creation tools: one-time setup in the GitHub UI, then verify with `list_issue_types`, `list_issue_fields`, `get_label`.
