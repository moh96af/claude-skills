---
name: check-pr-comments
description: Use when checking if a PR author resolved your review comments, following up on a previously reviewed PR, or verifying comment resolution on Bitbucket pull requests. Triggers on "did he fix my comments", "check if resolved", "follow up on PR".
---

# Check PR Comment Resolution

Fetches your review comments from a Bitbucket PR, checks the latest code locally, and reports which comments were resolved.

## Trigger

`/check-pr-comments <bitbucket-pr-url>`

---

## Workflow

### Step 1: Fetch Your Comments Only

Use Bitbucket MCP to get PR comments. Filter to only the user's comments (skip bots like CodeRabbit).

```
# Get PR metadata
bb_get /repositories/{workspace}/{repo}/pullrequests/{id}
  jq: {title, author: author.display_name, state, source_branch: source.branch.name}

# Get comment index (skip content to save tokens)
bb_get /repositories/{workspace}/{repo}/pullrequests/{id}/comments
  pagelen: 50
  jq: values[*].{id, author: user.display_name, file: inline.path, line: inline.to, resolved, parent_id: parent.id}

# Fetch full content of each user comment individually
bb_get /repositories/{workspace}/{repo}/pullrequests/{id}/comments/{comment_id}
  jq: {id, content: content.raw, file: inline.path, line: inline.to}
```

**Token optimization:** Page 1 often contains huge bot comments. Fetch the index first (no content), identify human comment IDs, then fetch each individually.

### Step 2: Check Code Locally

```bash
git fetch origin <source-branch>
git show origin/<source-branch>:<file-path>
```

For each comment, read the relevant file from the branch and check if the issue was addressed.

### Step 3: Report Resolution Table

Present a summary table:

| # | Comment | File | Status |
|---|---------|------|--------|
| 1 | Brief description | `file:line` | Fixed / Not fixed / Discussion |

- **Fixed** = code change directly addresses the comment
- **Not fixed** = no change or issue remains
- **Discussion** = author replied with reasoning, judgment call for reviewer

### Step 4: Resolve Comments (if supported)

```
# Resolve via API (requires OAuth - not supported with API tokens currently)
bb_put /repositories/{workspace}/{repo}/pullrequests/{id}/comments/{comment_id}/resolve
```

**Known limitation:** Bitbucket's `/resolve` endpoint does not support token-based auth (returns 403). Requires OAuth or session auth. If this fails, inform the user they need to resolve manually in the browser.

---

## Key Behaviors

- **Only fetch user's comments** - skip CodeRabbit, bots, and PR description comments
- **Check code locally** - use `git show origin/<branch>:<file>` instead of fetching diffs via API (saves tokens)
- **Include author replies** - note when the author pushed back with reasoning (these are discussion points, not failures)
- **Paginate carefully** - Bitbucket comments API paginates at 50; bot comments can be massive
