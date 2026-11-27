# claude-workflow-skills

A Claude Code plugin marketplace with workflow skills that work in any project.

## Install

```bash
claude plugin marketplace add frappacchio/claude-workflow-skills
claude plugin install epic-workflow@claude-workflow-skills
```

Or, inside a session: `/plugin marketplace add frappacchio/claude-workflow-skills`, then `/plugin install epic-workflow@claude-workflow-skills`.

**Requirements:** the [GitHub CLI](https://cli.github.com) (`gh`), authenticated with `gh auth login`. Recommended: Matt Pocock's skills plugin, for its `grilling` skill. Without it, `grill-to-epic` falls back to a built-in grilling process.

## `epic-workflow`

### `/epic-workflow:grill-to-epic <idea>`

1. **Grill.** Stress-tests the idea with Matt Pocock's grilling process, asking every round as forms.
2. **Repository.** Asks which GitHub repo to work on, proposing the current folder's repo first.
3. **Plan.** Splits the work into vertical-slice tickets, each with Context, Acceptance criteria, Technical notes, Test plan and Out of scope. It computes blockers and parallel **waves**.
4. **Preview.** Shows the full plan and waits for your approval.
5. **Create.** Creates on GitHub:
   - an issue labelled `epic`, with goal, scope, a decision log, tickets by wave, a Mermaid dependency graph and the instructions for the PR;
   - the tickets as native **sub-issues**, labelled `wave:N`, with native **blocked-by** dependencies.
6. **Branch auto-delete.** Offers to enable "Automatically delete head branches" on the repo.

### `/epic-workflow:open-epic-pr [epic number]`

1. Finds the epic and its branch `epic/<n>-<slug>`.
2. Asks which tickets the PR ships.
3. Opens one **draft** PR with a `Closes #N` line per ticket. It closes the epic too when every ticket is included.

On merge, GitHub closes the referenced tickets and deletes the branch.

If the PR targets a branch other than the default, GitHub's closing keywords don't fire. In that case the command offers to install a small workflow (`.github/workflows/close-epic-issues.yml`) that closes the issues.

## License

MIT
