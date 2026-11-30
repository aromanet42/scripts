---
name: aromanet42-pr-review-walkthrough
description: Use when addressing GitHub PR review comments from one or more reviewers — deciding whether each comment is valid, fixing it, replying to the reviewer, and committing the changes per reviewer.
---

# PR Review Walkthrough (aromanet42)

## Overview

Process every review comment on a GitHub PR interactively, **one comment at a time**, grouped by author. Each comment gets its own analysis, its own discussion with the user, and its own approval gate before anything is changed. Comments are never batch-processed and the user's decision is never assumed or invented.

## When to use

- The user wants to work through PR review comments/feedback with you.
- Multiple reviewers left comments that need answers and/or fixes.

Not for: a quick "just apply all the cosmetic nits" pass with no discussion — this skill's whole point is a human-in-the-loop decision per comment, so if that loop isn't wanted, this isn't the right skill.

## Invocation

```
/aromanet42-pr-review-walkthrough [PR number or URL]
```

If omitted, auto-detect the PR from the current branch via `gh pr view`. If none is found, ask the user for the PR number or URL — do not guess.

## The rule this skill exists to enforce

**Every comment gets analyzed, discussed, and approved individually. Never fabricate the user's answer, never bundle multiple comments' fixes together, never move to the next comment without an explicit go-ahead from the user — even under time pressure.**

If the user says "hurry", "just batch it", "skip the back-and-forth": say plainly that you'll still go comment-by-comment, then proceed comment-by-comment anyway. Speed pressure is exactly the scenario this skill is guarding against, not an exception to it.

| Excuse | Reality |
|---|---|
| "User's in a hurry, I'll bundle a few comments together" | Bundling defeats the one-at-a-time review this skill exists for. Go one at a time anyway. |
| "The fix is obviously correct, I can skip the discussion" | Every comment gets the same protocol regardless of how obvious the fix looks. |
| "I'll guess a plausible answer so I don't stall" | Never invent the user's decision. Stop and wait for real input. |
| "I'll post one combined reply for all of this author's comments" | One GitHub reply per comment, always. |
| "I'll use the repo's usual JIRA-ticket commit convention" | The commit message for this skill is fixed: `fix: {author} review`, no ticket prefix, no exceptions. |
| "It's handled and the reviewer is a person, resolving saves them a click" | Human reviewers resolve their own threads after reading the reply. Never resolve one. |
| "This skill doesn't mention conventions, so its steps are the whole procedure" | The skill sits on top of the project's rules. Step 1 is mandatory and the project rules apply to every line you write. |

**Hard rule: never resolve a thread that was not started by Copilot.** Only a thread whose first comment author is `copilot-pull-request-reviewer` (after the `[bot]` normalization of Step 4) may be resolved, and only as described in Step 6. Any other author, including other bots, is reply-only.

Red flags — stop if you notice yourself about to: edit a file without having read `AGENTS.md` and the convention documents it references (symlinks followed); move to the next comment without the user having replied; write one commit spanning two authors; post one combined "fixed a few things" reply instead of per-comment replies; resolve a thread whose author is not `copilot-pull-request-reviewer`; resolve a Copilot thread before replying, or with a reason the user did not decide.

## Step 1 — Load the project conventions

Before fetching any comment, read the conventions of the repo you are about to change. Do not rely on memory or on a project file merely pointing to them.

1. Read `AGENTS.md` at the repo root if it exists.
2. Read every convention document it points to (for example the rules under `.claude/rules/`), including those for tests. Follow pointers until there are none left.
3. Also read `CLAUDE.md` and `CONTRIBUTING.md` if they exist.
4. Tell the user in one line which files you read ("conventions loaded: AGENTS.md, .claude/rules/..."). If none exist, say so.

Some projects use symlinks in `.claude/rules/` (files or whole directories). Always follow them: list with `find -L` (a plain `find` or `ls -R` does not descend into symlinked directories) and read each target.

Re-read the relevant rule files after a context compaction, or when a fix touches an area (tests, API, front end) whose rules you have not read.

## Step 2 — Identify the PR

```bash
gh pr view [PR_NUMBER] --json number,title,baseRefName,headRefName,commits
```

If no PR number was given, run `gh pr view` against the current branch. If that fails, ask the user.

## Step 3 — Fetch every comment

Pull from all three sources — none should be skipped (then drop the ignorable bot comments, see below). Run each command on its own, never chained with `&&` or `;`:

**Inline review threads** (grouped by thread, with resolution status and the diff context):
```bash
gh api graphql -F owner="{owner}" -F repo="{repo}" -F pr={n} -f query='
  query($owner: String!, $repo: String!, $pr: Int!) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $pr) {
        reviewThreads(first: 100) {
          nodes {
            id
            isResolved
            comments(first: 100) {
              nodes { databaseId body author { login } path line diffHunk createdAt }
            }
          }
        }
      }
    }
  }
'
```
Skip any thread where `isResolved` is `true` — it's already handled.

Keep a mapping in your working notes: thread `id` (`PRRT_...`) ↔ first comment `databaseId` ↔ first comment author. Step 6 replies with the `databaseId` and resolves with the thread `id`.

Use the `diffHunk` field, not the `line` number, to locate the code being discussed — inline comments anchor to a commit snapshot and line numbers can drift as the branch evolves. Read the current file for up-to-date context, but identify *which* code the comment is about from `diffHunk`.

**Formal review bodies** (APPROVED/CHANGES_REQUESTED/COMMENTED with a written summary):
```bash
gh api repos/{owner}/{repo}/pulls/{n}/reviews
```
Only reviews with a non-empty `body` count as a comment to process.

To read the patch of a single file of the PR (`gh pr diff` accepts no path argument):
```bash
gh api repos/{owner}/{repo}/pulls/{n}/files --paginate --jq '.[] | select(.filename | endswith("...")) | .patch'
```

**Top-level PR conversation comments:**
```bash
gh pr view {n} --json comments
```

### Ignore global comments from bots

Ignore **global** comments (formal review bodies and top-level conversation comments) written by bots — an author whose type is `Bot` or whose login ends in `[bot]`, plus `github-actions`. They are summaries or CI results that add nothing to process. Keep **inline** threads from bots (e.g. `copilot-pull-request-reviewer`): those are real findings.

Tell the user in one line what was ignored ("ignoring 2 bot comments: ...") so they can override.

## Step 4 — Group by author

Group every comment gathered in Step 3 (inline + formal review body + top-level) by the comment author's login, after normalizing it: the sources disagree on the login of the same author (`copilot-pull-request-reviewer` in GraphQL, `copilot-pull-request-reviewer[bot]` in the REST reviews), so strip a trailing `[bot]` before grouping. Process authors in whatever order they first appear.

## Step 5 — Per author, per comment

For each author, for each of their comments in order:

1. **Display** the comment verbatim: author, location (`file:line`, or "general PR comment" / "review summary" if not inline), and the full comment text.
2. **Analyze**: is this pertinent? Classify it — bug, enhancement, nit, false positive/misunderstanding, or already fixed elsewhere — and state your reasoning.
3. **State a suggested fix**, or explicitly say no fix is needed and why.
4. **Stop.** Let the user respond: ask questions, challenge the analysis, request more detail. Keep discussing as long as they want. Do not treat your own steps 1–3 as approval, and do not proceed on a guessed answer.
5. Once the user has told you what to do, **do exactly that** (fix as suggested, fix differently, or no fix). **Before writing any code for a fix**, check it against the conventions loaded in Step 1 (method size, naming, test style, and so on). If you have not loaded them, stop and do Step 1 now.
6. **Summarize concisely** what was actually done, or confirm nothing was changed. For an inline thread started by Copilot, also state the resolution reason that will be applied, so the user can correct it at this same gate. The reason follows the user's decision, never your guess:

   | User's decision on the comment | `resolutionReason` (GitHub label) |
   |---|---|
   | Fixed (as suggested or differently) | `ADDRESSED` (Addressed) |
   | Not fixed: valid point but declined (accepted risk, out of scope, trade-off) | `WONT_FIX` (Won't fix) |
   | Not fixed: false positive, misunderstanding, wrong suggestion | `INVALID` (Incorrect) |
   | Already fixed elsewhere | Ask the user which reason applies, suggesting `ADDRESSED` |

   If the user's decision does not make the reason clear (for example "no fix" with no why), ask which reason applies.
7. **Stop again.** Wait for the user's explicit go-ahead before touching the next comment.

After all of one author's comments are resolved this way, and before moving to the next author:

- Reply on GitHub to **each of that author's comments individually** (Step 6 below).
- Make **exactly one commit** covering all of that author's approved fixes (Step 7 below).

## Step 6 — Reply on GitHub, one reply per comment

For a fixed comment: reply `Fixed` (add one short clause only if the fix meaningfully diverged from the suggestion, e.g. `Fixed — renamed to unroundedRefundAmount`). For a not-fixed comment: a concise one-line explanation of why. Never combine multiple comments' outcomes into a single reply. Never put a commit SHA in a reply: replies are posted before the user pushes, so GitHub cannot resolve it.

```bash
# Inline review comment thread:
gh api repos/{owner}/{repo}/pulls/{n}/comments/{comment_id}/replies -X POST -f body="..."
# Top-level comment or formal review body:
gh api repos/{owner}/{repo}/issues/{n}/comments -X POST -f body="..."
```

### Resolve Copilot threads

For each inline thread started by `copilot-pull-request-reviewer`: post the reply first, then resolve the thread with the reason approved in Step 5. These are two separate calls, one reply and one resolution per thread, never combined into a single GraphQL request. If the reply fails, do not resolve.

```bash
gh api graphql -f threadId="PRRT_xxx" -f reason="ADDRESSED" -f query='
  mutation($threadId: ID!, $reason: PullRequestReviewThreadResolutionReason) {
    resolveReviewThread(input: {threadId: $threadId, resolutionReason: $reason}) {
      thread { id isResolved resolutionReason }
    }
  }'
```

`threadId` is the thread's `id` from Step 3, not a comment `databaseId`. Only inline threads can be resolved: formal review bodies and top-level comments are not threads, so they only get a reply. Threads of any other author: reply only, never resolve.

## Step 7 — One commit per author

Invoke the `git-commit` skill (required before any commit) but use exactly this message, regardless of the repo's normal commit convention (no JIRA/ticket prefix):

```
fix: {author} review
```

Stage only the files touched while addressing this author's comments.

## Quick reference

| Situation | Action |
|---|---|
| Thread already resolved | Skip, don't reanalyze |
| Comment's line number looks stale | Use `diffHunk` to find the real target |
| User hasn't replied yet | Do nothing, wait |
| Copilot inline thread, reply posted | Resolve with the reason approved in Step 5 |
| Human reviewer's thread, reply posted | Do not resolve, the reviewer does it |
| Author's last comment just got approved | Reply to each of their comments (and resolve Copilot threads), then one commit, then move to next author |
| Committing | Use the `git-commit` skill, message exactly `fix: {author} review` |

## Common mistakes

- Writing a fix before reading the project's coding conventions (Step 1), or missing rules because a symlink in `.claude/rules/` was not followed.
- Skipping the discussion step because the fix "seems obvious."
- Replying to GitHub once for an author instead of once per comment.
- Using the repo's usual commit convention (e.g. a JIRA prefix) instead of the fixed `fix: {author} review` format.
- Re-analyzing a comment on an already-resolved thread.
- Moving to the next comment or author without an explicit user go-ahead.
- Resolving a thread whose first comment author is not `copilot-pull-request-reviewer`.
- Resolving a Copilot thread before replying, or with a reason the user did not decide.
