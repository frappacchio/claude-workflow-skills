---
name: grill-to-epic
description: Grill an idea through forms, then turn it into a GitHub epic with sequenced sub-issues, blockers and parallel waves.
disable-model-invocation: true
argument-hint: "<idea or feature to plan>"
---

Turn the idea in `$ARGUMENTS` into a GitHub **epic**: one parent issue, vertical-slice **tickets** as native sub-issues, native "blocked by" dependencies, tickets grouped into parallel **waves**, and instructions for the single PR that will close them all.

Talk to the user in their language. Write every GitHub artifact (titles, bodies, labels) in English.

Every question to the user goes through the `AskUserQuestion` **form**, never as plain text. Form rules:

- At most 4 questions per call, 2–4 options per question. The user can always type a custom answer via "Other", so open questions still get 2–4 plausible options.
- Your recommended option comes first, its label ending with `(Recommended)`.
- `header` is a chip of 12 characters at most.
- Use `multiSelect: true` only when choices are not mutually exclusive.

## 1. Preflight

Run `gh auth status`. If it fails, stop and tell the user to run `gh auth login`.

Use `gh api` (REST) for every GitHub call, as in [references/github-api.md](references/github-api.md).

## 2. Grill

Find the grilling skill among the available skills (Matt Pocock's, named `grilling` or `grill-me`, usually prefixed like `mattpocock-skills:grilling`) and invoke it with `$ARGUMENTS`. Its process holds in full (design tree, frontier rounds, your recommendation on each question, facts looked up by you and decisions left to the user) with one override: **each round is asked as forms**, splitting the frontier into `AskUserQuestion` calls of up to 4 questions.

If no grilling skill is installed, grill by the same process yourself: map the plan as a design tree, ask the whole frontier each round as forms, recompute the frontier from the answers, repeat.

While grilling, keep a **decision log**: one line per settled question, `question → chosen answer`. It goes into the epic.

Done when the frontier is empty and the user confirms, via a form question, that you share an understanding (options: `Yes, plan the epic (Recommended)` / `Keep grilling`).

## 3. Pick the repository

Build the options, then ask with one form question:

1. The repo of the current folder, from `git remote get-url origin` (parsed to `owner/repo`), marked `(Recommended)`, if there is one.
2. Up to 3 repos the user pushed to most recently (see the API reference).

Then read the repo's `default_branch` and `delete_branch_on_merge`.

## 4. Plan the tickets

Split the work into **vertical slices**: each ticket delivers end-to-end, testable behaviour, roughly one focused commit or a few hours of work. Split by behaviour across layers (DB, API, UI together), so every ticket is shippable and verifiable on its own.

For each ticket fix:

- a title in imperative form;
- the body sections from [references/templates.md](references/templates.md): Context, Acceptance criteria (Given/When/Then), Technical notes, Test plan, Out of scope;
- its blockers: the tickets that must land first because this one builds on their code or behaviour.

Compute **waves**: a ticket with no blockers is wave 1; otherwise its wave is 1 + the highest wave among its blockers. Tickets in the same wave are parallelizable. The blocker graph must be acyclic; if you find a cycle, re-slice.

Pick a short kebab-case `slug` for the epic (3–5 words). The branch will be `epic/<epic-number>-<slug>`.

Done when every decision in the log is covered by at least one ticket or by the epic's Out of scope.

## 5. Preview and approve

Show the user the full plan in a message: epic title and goal, then a table per wave (ticket title, blockers, one-line summary), then the Mermaid dependency graph. Then ask with a form: `Create it on GitHub (Recommended)` / `Change something` / `Cancel`.

On `Change something`, ask what to change, apply it, recompute waves and show the preview again. Nothing is written to GitHub until the user approves.

## 6. Create on GitHub

Follow [references/github-api.md](references/github-api.md) in this order:

1. Create missing labels: `epic` and one `wave:N` per wave (idempotent).
2. Create the epic issue with label `epic` and a provisional body (goal, scope, decisions).
3. Create the tickets in wave order, so every blocker already has a number. Each gets label `wave:N` and a body from the ticket template, with `Part of #<epic>` and `Blocked by` filled in.
4. Attach every ticket to the epic as a sub-issue.
5. Add a native "blocked by" dependency for every blocker edge.
6. Rewrite the epic body with the full epic template: tickets by wave, dependency graph, Pull request section and the `epic-workflow` marker.
7. If `delete_branch_on_merge` is false, ask with a form whether to enable "Automatically delete head branches" on the repo (`Enable it (Recommended)` / `Leave it off`), and apply the answer.

If step 4 or 5 fails because the feature is unavailable on that repo, keep going: the text references in the bodies still carry the structure. Tell the user which links are missing.

Done when every ticket exists, is a sub-issue of the epic, every blocker edge is either a native dependency or reported as missing, and the epic body lists every ticket number.

## 7. Report

Give the user:

- the epic URL;
- the waves with ticket numbers;
- the next steps: create the branch with `git switch -c epic/<n>-<slug> origin/<default-branch> && git push -u origin epic/<n>-<slug>`, develop the tickets on it, then run `/epic-workflow:open-epic-pr <n>`.
