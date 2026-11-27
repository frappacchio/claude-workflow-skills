---
name: open-epic-pr
description: Open the single draft PR for an epic made by grill-to-epic, with Closes lines for the tickets it ships.
disable-model-invocation: true
argument-hint: "[epic issue number]"
---

Open the one **draft** PR that ships an epic created by `/epic-workflow:grill-to-epic`. Its body carries a `Closes #N` line for every ticket the user includes, so merging closes them, and the repo's auto-delete setting removes the branch.

Talk to the user in their language; write the PR in English. Every question goes through the `AskUserQuestion` **form**: at most 4 questions per call, 2–4 options each, recommended option first with `(Recommended)` in its label, `header` of 12 characters at most.

GitHub calls use `gh api` (REST), as in [../grill-to-epic/references/github-api.md](../grill-to-epic/references/github-api.md).

## 1. Preflight and repository

Run `gh auth status`; if it fails, stop and tell the user to run `gh auth login`.

Take `owner/repo` from `git remote get-url origin`. If the folder has no GitHub remote, ask with a form, offering the 3 most recently pushed repos.

## 2. Find the epic

If `$ARGUMENTS` holds a number, that is the epic. Otherwise list open epics, `gh api 'repos/$R/issues?labels=epic&state=open&per_page=4' --jq '.[] | {number, title}'`, and ask with a form.

Read the epic body. Take `branch` and `base` from its marker comment `<!-- epic-workflow: branch=... base=... -->`. Without a marker, use the branch starting with `epic/<n>-` (from `gh api repos/$R/branches --paginate --jq '.[].name'`) and the repo's `default_branch`.

## 3. Check the branch and the base

- If the branch is not on the remote, stop. Tell the user to create it, `git switch -c <branch> origin/<base> && git push -u origin <branch>`, and to run this command again once the work is pushed.
- If an open PR already exists for it (`gh api "repos/$R/pulls?head=<owner>:<branch>&state=open"`), ask with a form: `Update its body (Recommended)` / `Cancel`. On update, run steps 4–5 and PATCH the existing PR body instead of creating one.
- If `base` is not the repo's `default_branch`, closing keywords won't fire on merge. Say so, and ask with a form: `Install the close-issues workflow (Recommended)` / `Continue without it`. Installing means committing [references/close-issues-workflow.yml](references/close-issues-workflow.yml) as `.github/workflows/close-epic-issues.yml` on the epic branch and pushing it.

## 4. Choose the tickets

List the epic's sub-issues: `gh api repos/$R/issues/<epic>/sub_issues --paginate --jq '.[] | {number, title, state}'`. If the call fails, take the ticket numbers from the epic's `## Tickets` section and read each one's state.

Closed tickets need no `Closes` line: list them as already closed.

For the open tickets, find which ones have work on the branch: a commit in `gh api repos/$R/compare/<base>...<branch> --jq '.commits[].commit.message'` mentioning `#<n>`. Ask which to include:

- If every open ticket has work on the branch, one question: `Include all <k> tickets (Recommended)` / `Choose tickets`.
- Otherwise, or on `Choose tickets`, show the open tickets as `multiSelect` questions, grouped 4 options per question and up to 4 questions per call, in wave order. Name each option `#<n> <title>`; mark the ones with work on the branch `(has commits)`. When a group would hold a single ticket, move it into the previous group or ask it as `Include #<n>` / `Leave it open`.

Done when every open ticket is either included or explicitly left open.

## 5. Build the body

```markdown
Implements epic #<epic>: <epic title>

## Tickets

- #<n> <title>
- …

<only if some are left open:>
**Left open by this PR:** #<x>, #<y>

<only if some were already closed:>
**Already closed:** #<z>

Closes #<n>
Closes #<m>
Closes #<epic>   <only when every open ticket is included>
```

One `Closes` keyword per line, one issue per keyword.

## 6. Open the draft PR

```bash
gh api repos/$R/pulls -f title='Epic #<epic>: <epic title>' -f head='<branch>' -f base='<base>' -F body=@"$BODY" -F draft=true --jq .html_url
```

Then check `gh api repos/$R --jq .delete_branch_on_merge`. If it is false, tell the user the branch won't be deleted on merge and that `/epic-workflow:grill-to-epic` offers to enable the setting, or they can turn on "Automatically delete head branches" in the repo settings.

## 7. Report

Give the user the PR URL, the tickets it will close on merge, the ones left open, and a reminder to mark the PR "Ready for review" when the work is done.
