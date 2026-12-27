# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Target repository

**`adityatejamokkapati/social-shortfilm-roots-of-resistance`** — https://github.com/adityatejamokkapati/social-shortfilm-roots-of-resistance

> **Always pass `--repo adityatejamokkapati/social-shortfilm-roots-of-resistance` explicitly.**
>
> This clone was originally a copy of `storytold/filmcraft`. If `origin` still points
> there, `gh` infers the target from `git remote -v` and would file your issues into
> **another organisation's public tracker**. Before the first `gh` write of any session,
> confirm the target with:
>
> ```
> gh repo view --json nameWithOwner
> ```
>
> If it prints anything other than `adityatejamokkapati/social-shortfilm-roots-of-resistance`,
> **stop** and fix it before writing.
>
> The repair is `gh repo set-default adityatejamokkapati/social-shortfilm-roots-of-resistance`.
> gh does not infer from `origin` alone — it reads a `remote.<name>.gh-resolved` marker in
> `.git/config`, which only that command writes. Renaming or re-adding remotes does **not**
> set it, so verify with `gh repo view` after any remote change rather than assuming.

The local remotes are set up as:

| Remote | Points at | Used for |
|---|---|---|
| `origin` | `adityatejamokkapati/social-shortfilm-roots-of-resistance` | your work — default for `gh` and `git push` |
| `upstream` | `storytold/filmcraft` | reading/merging upstream changes only |

**Never push to `upstream`.** This account has read-only access there
(`push: false`), and it is not this project's tracker.

## Conventions

- **Create an issue**: `gh issue create --repo adityatejamokkapati/social-shortfilm-roots-of-resistance --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --repo adityatejamokkapati/social-shortfilm-roots-of-resistance --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --repo adityatejamokkapati/social-shortfilm-roots-of-resistance --state open --json number,title,body,labels,comments` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`. Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>` (the blocker's numeric **database id**: `gh api repos/<owner>/<repo>/issues/<n> --jq .id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

**File issues only into `adityatejamokkapati/social-shortfilm-roots-of-resistance`.** Never file into `storytold/filmcraft` — it is an upstream project this repo was copied from, not this project's tracker.

## Pull requests as a triage surface

**PRs as a request surface: no.**

`/triage` reads this flag; it is deliberately off. This repo has no external-PR workflow, so PRs are not part of the triage queue.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue in `adityatejamokkapati/social-shortfilm-roots-of-resistance`.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length == 0) and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then add a context pointer (gist + link) under the map's `## Decisions so far` heading.

> **Note:** the `wayfinder:map` and `wayfinder:<type>` labels are not yet created on
> this repo. Create them before the first `/wayfinder` run.
