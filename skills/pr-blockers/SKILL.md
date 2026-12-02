---
name: pr-blockers
description: Check the status and blockers on your recent pull requests from the local activity log. Use when the user asks "what's blocking me", "what are we waiting for", "what status are my pull requests on", "check my PR blockers", or wants to know which PRs have failing CI, unaddressed review comments, merge conflicts, or are ready to merge.
---

# PR Blockers

Check the live status of your recent pull requests tracked by the `activity-log` skill, classify every blocker, cache results back to the log, and summarize what needs your attention.

## 1. Find PRs from the log

Read `${ACTIVITY_LOG_PATH:-$HOME/.copilot/activity-log.jsonl}` (see the `activity-log` skill for the schema). The default window is the last 7 days unless the user specifies another timeframe.

Match both `pr` and `git` events (`git.commit` and `git.push` use `area: "git"`, while `pr.create` and `pr.check` use `area: "pr"`):

```bash
LOG="${ACTIVITY_LOG_PATH:-$HOME/.copilot/activity-log.jsonl}"
since=$( (date -v-7d +%Y-%m-%dT%H:%M:%S%z 2>/dev/null || date -d '7 days ago' +%Y-%m-%dT%H:%M:%S%z) | sed 's/\(..\)$/:\1/' )
jq -c --arg since "$since" 'select((.area == "pr" or .area == "git") and .ts >= $since and (.repo != null))' "$LOG"
```

Group matching events by `repo` + `pr` in chronological order. If an entry has `repo` and `branch` but no `pr` number, resolve the PR from the branch:

```bash
gh pr list --repo <owner>/<repo> --head <branch> --state all --json number --jq '.[0].number'
```

Skip `git` entries whose branch has no associated pull request. If the log file does not exist or no PRs are found in the window, say so and stop.

## 2. Skip unchanged PRs (use cached `pr.check`)

Unless the user asks for a fresh or forced recheck, inspect the latest event for each PR:

- **Skip GitHub query** if the latest event is `pr.check` (no newer `pr.create`, `git.commit`, or `git.push` after it) **and** its `status` is `needs_me`, `merged`, or `closed`. Reuse its `title`, `url`, `status`, and `summary`, and mark the entry `(cached)` in the report.
- **Query GitHub** if there is no `pr.check`, a `pr.create`, `git.commit`, or `git.push` happened after the last `pr.check`, or the last `pr.check` had `status` `waiting`, `ready`, or `unknown`.

## 3. Check remaining PRs on GitHub

Query one PR at a time (a single large search query can time out):

```bash
gh api graphql -F owner=<owner> -F name=<repo> -F number=<n> -f query='
query($owner:String!,$name:String!,$number:Int!){ repository(owner:$owner,name:$name){ pullRequest(number:$number){
  title url state isDraft mergeable mergeStateStatus reviewDecision isInMergeQueue
  commits(last:1){ nodes { commit { statusCheckRollup { state } } } }
  reviewRequests(first:20){ nodes { requestedReviewer { ... on User { login } ... on Team { slug } } } }
  reviewThreads(first:100){ nodes { isResolved isOutdated path comments(last:1){ nodes { author { login } url } } } }
} } }'
```

For failing or pending CI, fetch check names and links:

```bash
gh pr checks <n> --repo <owner>/<repo> --json name,bucket,link --jq '.[] | select(.bucket=="fail" or .bucket=="pending")'
```

Use `gh api user --jq .login` if needed to determine whether the latest comment on an unresolved thread was posted by you.

Exclude PRs that are `MERGED` or `CLOSED` from the active groups, and list them in one summary line at the end.

## 4. Classify and log

A PR can have multiple blockers; list all of them.

| State | Signal | Who acts |
|---|---|---|
| CI failing | rollup `FAILURE`/`ERROR`, or `fail` checks | Me |
| CI running | rollup `PENDING`, or `pending` checks | Wait |
| Unaddressed comments | unresolved, non-outdated thread whose last comment is not yours | Me |
| Changes requested | `reviewDecision: CHANGES_REQUESTED` | Me |
| Merge conflict | `mergeable: CONFLICTING` or `mergeStateStatus: DIRTY` | Me |
| Behind base | `mergeStateStatus: BEHIND` | Me |
| Draft | `isDraft: true` | Me |
| Waiting for review | `reviewDecision: REVIEW_REQUIRED`; name requested reviewers | Others |
| In merge queue | `isInMergeQueue: true` | Wait |
| Ready to merge | approved, CI passing, `mergeStateStatus: CLEAN` | Me (merge) |
| Unknown | a field is missing or `UNKNOWN` | Recheck |

Additional classification rules:

- An unresolved thread whose last comment is yours is waiting on the reviewer, not you.
- `BLOCKED` with approval and green CI usually indicates a missing required check or branch protection rule; note that explicitly.
- Never classify a PR as ready if any required field is unknown.

For every PR queried live on GitHub, append a `pr.check` entry to `${ACTIVITY_LOG_PATH:-$HOME/.copilot/activity-log.jsonl}` using `jq -nc` (matching the `activity-log` schema):

- Set `status` to `merged` or `closed` if no longer open; otherwise `needs_me` if any blocker is **Me**, `waiting` if only **Wait**/**Others**, `ready` if ready to merge, or `unknown`.
- Include `repo`, `pr`, `title`, `url`, `status`, and `summary` (concise blockers and links).

```bash
LOG="${ACTIVITY_LOG_PATH:-$HOME/.copilot/activity-log.jsonl}"
mkdir -p "$(dirname "$LOG")"
TS="$(date +%Y-%m-%dT%H:%M:%S%z | sed 's/\(..\)$/:\1/')"

jq -nc \
  --arg ts "$TS" \
  --arg area pr \
  --arg type pr.check \
  --arg repo owner/repo \
  --argjson pr 123 \
  --arg title "Fix retry loop backoff" \
  --arg url "https://github.com/owner/repo/pull/123" \
  --arg status needs_me \
  --arg summary "CI failing (lint), 1 unaddressed comment" \
  '$ARGS.named' >> "$LOG"
```

## 5. Report

Group active PRs into **Needs me**, **Waiting on others**, and **Ready to merge**. Use one line per PR:

[owner/repo#123](https://github.com/owner/repo/pull/123) Title: blocker(s), with links to failing checks or comments

Use plain Markdown links, never inline code formatting on links. If any PRs in the window were merged or closed, list them on a single line at the end.
