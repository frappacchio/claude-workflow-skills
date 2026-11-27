# GitHub API recipes

All calls go through `gh api` (REST). `R` is `owner/repo`. Write long bodies to a temp file (`mktemp`) and pass them with `-F body=@<file>`, which reads the file content.

Use `-f` for string fields and `-F` for typed fields (numbers, booleans, `@file`).

## Repository

```bash
# Current folder's repo
git remote get-url origin   # parse git@github.com:o/r.git or https://github.com/o/r(.git)

# Recently pushed repos of the user
gh api 'user/repos?sort=pushed&per_page=3' --jq '.[].full_name'

# Default branch and auto-delete setting
gh api repos/$R --jq '{default_branch, delete_branch_on_merge}'

# Enable "Automatically delete head branches" (needs admin rights on the repo)
gh api repos/$R -X PATCH -F delete_branch_on_merge=true
```

## Labels

```bash
gh api repos/$R/labels --paginate --jq '.[].name'          # existing labels
gh api repos/$R/labels -f name=epic -f color=5319E7 -f description='Parent issue grouping a set of tickets'
gh api repos/$R/labels -f name=wave:1 -f color=0E8A16 -f description='Parallel wave 1 of an epic'
```

Wave colours, by wave number: 1 `0E8A16`, 2 `1D76DB`, 3 `FBCA04`, 4 `D93F0B`, 5+ `BFD4F2`. Create only the labels missing from the list.

## Issues

```bash
# Create; keep both the number (for humans and #refs) and the id (for sub-issues and dependencies)
gh api repos/$R/issues -f title='<title>' -F body=@"$BODY" -f 'labels[]=wave:1' --jq '{number, id, html_url}'

# Rewrite a body
gh api repos/$R/issues/<number> -X PATCH -F body=@"$BODY"
```

## Sub-issues

```bash
# Attach ticket to epic; sub_issue_id is the ticket's id, not its number
gh api repos/$R/issues/<epic-number>/sub_issues -X POST -F sub_issue_id=<ticket-id>

# List an epic's sub-issues
gh api repos/$R/issues/<epic-number>/sub_issues --paginate --jq '.[] | {number, title, state}'
```

## Dependencies

```bash
# Mark <blocked-number> as blocked by the issue whose id is <blocker-id>
gh api repos/$R/issues/<blocked-number>/dependencies/blocked_by -X POST -F issue_id=<blocker-id>
```

A `404` or `422` on sub-issue or dependency calls means the feature isn't available on that repo or account: record the edge as missing and continue.
