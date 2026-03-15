---
name: investigate-incident
description: Use when investigating a production incident, slowness, error spike, or outage. Triggers on "incident", "slow endpoint", "production issue", "error spike", "outage", "why is X slow", "what caused the issue at", "check what happened". Runs local git and Sentry checks to identify root cause.
---

# Investigate Incident

Investigate production incidents by checking local git history and optionally Sentry errors. Identifies code deployments that correlate with reported issues.

## Configuration

Add the following to your project's `CLAUDE.md` so the skill knows your setup:

```markdown
## Incident Investigation Config
- Local repo: /path/to/your/repo
- Production branch: stable
- Sentry org: your-org (optional)
- Sentry project: your-project (optional)
```

**Defaults** (if not configured):
- **Repo path**: current working directory
- **Production branch**: `main`
- **Sentry**: disabled (enable by adding org/project/token)

## How It Works

```dot
digraph investigate {
  "Parse query" -> "Identify time + endpoint + symptom";
  "Identify time + endpoint + symptom" -> "Run checks in parallel";
  "Run checks in parallel" -> "Git: commits on production branch";
  "Run checks in parallel" -> "Sentry: errors in time window (optional)";
  "Git: commits on production branch" -> "Suspicious commits found?" [shape=diamond];
  "Suspicious commits found?" -> "Inspect file diffs" [label="yes"];
  "Suspicious commits found?" -> "Report: no deploy correlation" [label="no"];
  "Inspect file diffs" -> "Correlate with symptom";
  "Sentry: errors in time window (optional)" -> "Correlate with symptom";
  "Correlate with symptom" -> "Report root cause + timeline";
}
```

## Step 1: Parse the Incident

Extract from the user's message:
- **Time**: When did it happen? Convert to UTC.
  - Look for explicit dates: "March 11", "11/03", "yesterday", "last Tuesday"
  - Look for relative dates: "2 days ago", "last week"
  - Times like "11:24 AM" without a date — check context for date clues
  - **Only assume today if no date whatsoever is mentioned or implied**
- **Endpoint/Service**: Which API or service is affected? Parse from URLs if provided.
- **Symptom**: Slowness? Errors? Timeouts? High latency?

## Step 2: Check Git History (Local)

The production branch (default: `main`, configurable via `PRODUCTION_BRANCH`) reflects what's deployed. Merges into this branch = deployments.

```bash
# Find commits on production branch around the incident time (6-8 hours before)
git log origin/$PRODUCTION_BRANCH \
  --after="TIME_START" --before="TIME_END" \
  --format="%h|%aI|%an|%s|%P"
```

If using a custom repo path:
```bash
git -C $LOCAL_REPO_PATH log origin/$PRODUCTION_BRANCH ...
```

Look for:
- **Merge commits to production branch** before the incident = deployed code
- **Revert commits** after the incident = confirms the cause
- Commits touching files related to the affected endpoint

For suspicious commits, inspect the diff:

```bash
# For merge commits, diff against first parent to see what the merge brought in
git diff HASH^1..HASH --name-only

# Get diff for a specific file
git diff HASH^1..HASH -- "path/to/file"
```

**What to look for in diffs:**
- New DB queries in loops (N+1)
- Missing eager loading
- Heavy operations added to hot paths
- New middleware on frequently-hit routes
- Changed query filters or removed indexes

## Step 3: Check Sentry (Optional)

Only if `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, and `SENTRY_PROJECT` are set (check env or project's `.env` files):

```bash
# Search errors in time window
curl -s -H "Authorization: Bearer $SENTRY_AUTH_TOKEN" \
  "https://sentry.io/api/0/projects/$SENTRY_ORG/$SENTRY_PROJECT/issues/?query=KEYWORD&start=TIME_START&end=TIME_END&sort=freq" \
  | python3 -c "import json,sys; [print(f\"{i['id']} {i['count']}x {i['title'][:80]}\") for i in json.load(sys.stdin)[:15]]"

# Get issue details (keep response small — pipe through head)
curl -s -H "Authorization: Bearer $SENTRY_AUTH_TOKEN" \
  "https://sentry.io/api/0/organizations/$SENTRY_ORG/issues/ISSUE_ID/" \
  | python3 -m json.tool | head -30
```

## Step 4: Report

Provide a structured report:

```
## Root Cause
[One sentence: what caused it]

## Timeline
- HH:MM — [commit/deploy merged to production branch]
- HH:MM — [incident reported]
- HH:MM — [revert deployed, if any]

## Code Change
- **Commit**: [hash] by [author]
- **PR**: [title]
- **What changed**: [brief description]
- **Why it caused the issue**: [explanation — e.g., N+1 query, missing index]

## Affected Files
- [file1] — [what changed]
- [file2] — [what changed]

## Resolution
- [What was done: reverted / hotfixed / still ongoing]
- [Follow-up needed]
```

## Common Patterns

| Symptom | What to check in diff |
|---------|----------------------|
| Endpoint slow | New queries in loops, missing eager loads, heavy joins |
| Error spike | New exceptions, changed validation, missing null checks |
| Timeout | External API calls added, long-running jobs on request path |
| Memory issue | Large collection loading, missing pagination |
| Queue backup | New jobs dispatched per-item instead of batched |
