# Templates

Placeholders are in `<angle brackets>`. Keep the headings exactly as written: `open-epic-pr` reads them.

## Epic body

````markdown
## Goal

<one paragraph: the outcome and why it matters>

## Scope

**In scope**
- <item>

**Out of scope**
- <item>

## Decisions

Settled while grilling the plan.

| # | Question | Decision |
|---|----------|----------|
| 1 | <question> | <chosen answer> |

## Tickets

Tickets in the same wave can be developed in parallel. A ticket starts when all its blockers are done.

### Wave 1
- [ ] #<n> <title>

### Wave 2
- [ ] #<n> <title> — blocked by #<a>, #<b>

## Dependency graph

```mermaid
graph LR
  T<a>["#<a> <short title>"] --> T<n>["#<n> <short title>"]
```

## Pull request

All tickets of this epic ship in **one PR**.

- **Branch:** `epic/<epic-number>-<slug>`, created from `<default-branch>`
- **Target:** `<default-branch>`
- **Open it with:** `/epic-workflow:open-epic-pr <epic-number>`. It opens a draft PR whose body has one `Closes #N` line per ticket included, plus `Closes #<epic-number>` when every ticket is included.
- **On merge:** the referenced tickets close automatically and the branch is deleted (repo setting "Automatically delete head branches").

<!-- epic-workflow: branch=epic/<epic-number>-<slug> base=<default-branch> -->
````

While the tickets don't exist yet (step 6.2), use the provisional body: Goal, Scope and Decisions only.

In the Mermaid graph, draw one node per ticket and one edge per blocker (`blocker --> blocked`). Tickets without edges still get a node.

## Ticket body

```markdown
> Part of #<epic-number> · Wave <w> · Blocked by: <#a, #b | none>

## Context

<why this ticket exists and how it fits the epic>

## Acceptance criteria

- [ ] Given <state>, when <action>, then <observable result>

## Technical notes

<files or modules involved, approach, risks>

## Test plan

- <test to add or update, and what it proves>

## Out of scope

- <what this ticket explicitly does not cover, and which ticket does, if any>
```
