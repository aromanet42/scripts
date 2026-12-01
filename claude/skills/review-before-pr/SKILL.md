---
name: review-before-pr
description: Use when the user asks to review their own changes or branch before opening a pull request, across one repository or several related repositories.
---

# Review Before PR

## Overview

Review the user's own work before a pull request is opened. The review is only as good as the rules it was done against, so **project and user rules are loaded before any code is read**, and the review never rests on an assumption about a rule, a convention or an API that was not verified.

## Invocation

```
/review-before-pr [repository names]
```

Repository names are optional. When given, they replace the automatic repository selection of Step 1.

## Step 1 — Choose what to review

For the current repository, run each command on its own, never chained with `&&` or `;`:

```bash
git branch --show-current
git status --short
git log --oneline master..HEAD
```

Use `main` instead of `master` if the repository has no `master`. If neither exists, ask the user which branch is the base.

- **Current branch is not the base branch and has commits ahead of it**: this branch is the one to review.
  - If the user named repositories, review those, each on the branch of the same name.
  - Otherwise follow "Find the ecosystem" below.
- **No such branch, only uncommitted changes**: the uncommitted changes of the current repository are to be reviewed.
  - If the user named repositories, review the uncommitted changes of those.
  - Otherwise follow "Find the ecosystem" below.
- **Neither**: if the user named repositories or the current repository belongs to an ecosystem, check those too before concluding. If there is still nothing, tell the user there is nothing to review and stop.

### Find the ecosystem

Read `AGENTS.md` and `CLAUDE.md` of the current repository in full and look for any mention of an ecosystem, a platform, or related repositories. The wording is free text and differs between projects: interpret it, do not look for a fixed format.

- Related repositories are looked up as siblings of the current repository (same parent directory).
- Check every related repository that exists locally. Run `git status --short` and `git branch --show-current` in each, one command per call.
  - Current repository reviewed by branch: review every related repository that has a local branch with the same name as the current branch.
  - Current repository reviewed by uncommitted changes: review every related repository that also has uncommitted changes.
  - Skip the others and say which ones were skipped and why, including related repositories that are not available locally.
- No mention of an ecosystem: review only the current repository.
- A mention that is unclear or contradictory (a repository name that matches no sibling directory, a vague "see the other services"): ask the user. Never guess which repositories are related.

### Find the Jira ticket

Decide which ticket, if any, the code will be checked against. This is part of the plan the user approves in the next step, not a separate question.

- The current branch name looks like it contains a Jira ticket number (a project key made of letters and possibly digits, a dash, then digits, for example `ABC-123` or `FOO2-123`, possibly with a prefix or a suffix around it in the branch name): the plan includes checking the code against that ticket. Do not ask whether to do it.
- The branch name does not resemble a ticket number, or there is no such branch (uncommitted changes only): the plan cannot include a ticket yet. Ask: "Which Jira ticket number should I check the code against? Reply 'none' to skip the ticket check."
- The branch name is ambiguous (several candidate numbers): ask which one, never pick one.

Remember the final ticket (or "no ticket") for Step 4.

### Confirm before reviewing

**Stop** and show the plan as a single message, in this form:

> I will review:
> - [repository] — branch `[branch]` (or "uncommitted changes")
> - ...
>
> I will check the code against ticket **[KEY-123]** (or: no ticket check).
>
> Reply **"go"** to start with exactly this plan. Otherwise tell me what to change (repositories, ticket number, or "no ticket").

Rules for the answer:

- A plain "go" (or "yes", "ok") confirms the whole plan, including the proposed ticket. Never ask again about the ticket, and never treat a ticket as unconfirmed after a "go".
- The ticket is only skipped if the user says so ("no ticket", "skip the ticket").
- If a ticket was still missing from the plan (no ticket in the branch name, or several), the question about it must be answered before starting. "Go" alone does not settle it.
- Any change from the user replaces the matching part of the plan. Show the updated plan only if the change is ambiguous.

## Step 2 — Load the rules (before reading any code)

For each repository under review, load the rules exactly as Claude would if it were asked to modify the changed files of that repository: read in full

- `AGENTS.md` and `CLAUDE.md` at the repository root
- the rules in `<repository>/.claude/rules/` that apply to the changed files
- the user-level rules that apply: `~/.claude/CLAUDE.md` and the rules in `~/.claude/rules/`

A rule that is scoped to other kinds of files than the changed ones (for example a rule about another language) is not loaded. Rules referenced from those files with an import or an explicit "read X" instruction are loaded too.

Claude only loads these automatically for the repository it was started in, and only for files it reads, so do it explicitly for every repository under review, including the current one. Do not rely on a rule having been loaded implicitly.

Rule directories and the folders inside them are often symlinks (shared rules linked into several repositories). List them following symlinks (`find -L <directory> -name '*.md'`): a plain `find` or `ls -R` shows a symlinked directory as empty. Never conclude a rule directory is empty without listing it that way.

Then state in one line per repository which rule files were loaded and which were skipped as not applicable. A file that does not exist is reported as missing, not silently skipped.

## Step 3 — Review

Review the diff of the branch against the base branch, or the uncommitted changes. Read the surrounding code whenever the diff alone does not answer a question.

- **Rules**: the changes follow every loaded rule and convention. Rules also limit what the review may report: an exemption ("don't test X") or a condition ("validate when Y") applies to the reviewer exactly as it applies to the author.
- **Classic review**: obvious bugs, error handling, edge cases, security, bad patterns, naming, missing or weak tests, anything a careful reviewer flags. These bullets are generic: they never override a loaded rule on the same topic (see "Check each finding against the rules").
- **Consistency**: the changes agree with each other and with the surrounding code.
- **Documentation**: documentation that describes changed behavior (README, docs, API specifications, changelogs, comments) was updated.
- **Dead code**: code, imports, parameters, configuration or files that became unused because of the changes. Search for usages instead of guessing.
- **Backend and frontend together**: when the review covers both, every new or changed backend API (path, method, parameters, request and response shape, status codes) matches how the frontend calls and consumes it.

Anything that could not be verified (a rule that is ambiguous, a usage that could not be found, a repository that is not available locally) is reported as **not checked**, never as fine.

### Check each finding against the rules

Before a candidate finding goes into the report, confront it with the loaded rules. Reading the rules in Step 2 is not enough: they were read before the code, and nothing else makes the review come back to them.

1. Find the loaded rule that covers the topic of the finding (tests, validation, data transfer objects, error handling, naming, and so on). Reopen that rule file and quote the part that applies, with its condition.
2. Drop the finding if the rule exempts the case, or if the conditions the rule sets are not met. A rule's instruction only applies inside its scope: check the scope before using the instruction.
3. Keep the finding if the rule applies, and name the rule in the report.
4. No rule covers the topic: keep the finding and label its rule as "not in the rules" in the report. Never invent a rule to justify it.

For a "missing test" finding, name the untested logic: a condition, a transformation or a validation. If there is none (the method only forwards its arguments), it is a trivial delegation: do not report it. Likewise, a refactor is not a reason to ask for tests when existing tests already cover the behavior.

## Step 4 — Check against the ticket

Only if the approved plan includes a ticket. Otherwise skip to Step 5.

1. Fetch the ticket (summary, description, acceptance criteria, comments that change the request) with whichever skill or tool is available for reading Jira tickets. If none is available or the ticket cannot be read, say so and report the check as **not checked**. Do not infer the request from the branch name or the code.
2. List what the ticket asks for as separate points.
3. For each point, check in the changes whether it is done, partly done, or missing, with the `file:line` that shows it.
4. Report anything in the changes that the ticket does not ask for.

If the ticket is unclear or contradicts itself, say which part and do not choose an interpretation.

## Step 5 — Report and offer fixes

Give the findings as **one single numbered list**, most severe first, numbered 1, 2, 3... with no sections, no restart of the numbering and no skipped number, so the user can answer by number. For each: repository, `file:line`, what is wrong, why, and the rule it breaks. The rule is never omitted: either the rule file and the quoted part, or "not in the rules" when no loaded rule covers the topic.

A ticket point that is missing or only partly done, and a change the ticket does not ask for, are findings and go in this list. Ticket points that are fully done are summarised in one unnumbered line after the list.

Only findings are numbered. The "not checked" items come after the list, unnumbered.

Then offer to fix every finding that does not change the logic (trailing whitespace, unused imports, formatting, typos, outdated comments). Fix only what the user accepts. Findings that change the logic are never fixed without being discussed.

This skill never commits. If the user then asks for a commit, use the `git-commit` skill.

## Common mistakes

- Reading code before loading the rules, then assuming what the rules say.
- Reporting a finding without confronting it with the rule on the same topic, so an exemption (for example "don't test trivial delegation methods") is ignored.
- Applying the instruction of a rule without checking its condition or scope (for example requiring validation where none is needed).
- Reviewing sibling repositories on a different branch than the one with the same name.
- Guessing an ecosystem from repository names instead of what `AGENTS.md` and `CLAUDE.md` say.
- Skipping the confirmation of the repositories and branches.
- Using a ticket number that was never shown in the plan, or guessing the request of a ticket that could not be fetched.
- Asking again about a ticket that was shown in the plan and approved with "go".
- Reporting "no issue" for something that was not actually verified.
- Chaining shell commands with `&&` or `;`.
