# GitHub Provider — `gh` CLI

<prerequisites>
**CLI**: `gh` (GitHub CLI)
**Install check**: `gh --version`
**Auth check**: `gh auth status`
**Install instructions**:
- macOS: `brew install gh`
- Linux: `sudo apt install gh` or `sudo dnf install gh`
- Windows: `winget install GitHub.cli`

**Context**: Repo is auto-detected from the current git remote. No additional configuration needed.
</prerequisites>

<ticket_operations>

## Create Issue

```bash
gh issue create --title "TITLE" --body "BODY" [--label LABEL] [--assignee USER] [--milestone NAME] [--project NAME]
```

**Interactive**: `gh issue create` (opens editor for body)

**Options**:
- `--label bug,enhancement` — comma-separated labels
- `--assignee @me` — assign to self
- `--template NAME` — use an issue template

## View Issue

```bash
gh issue view NUMBER [--json FIELDS] [--comments]
```

**Useful JSON fields**: `title,body,state,labels,assignees,milestone,comments,url,createdAt,author`

```bash
gh issue view NUMBER --json title,body,state,labels,assignees,comments
```

## Update Issue

```bash
gh issue edit NUMBER [--title "NEW TITLE"] [--body "NEW BODY"] [--add-label LABEL] [--remove-label LABEL] [--add-assignee USER] [--milestone NAME]
```

## List Issues

```bash
gh issue list [--state open|closed|all] [--label LABEL] [--assignee USER] [--milestone NAME] [--limit N] [--json FIELDS]
```

**Common filters**:
- `gh issue list --assignee @me` — my issues
- `gh issue list --label bug --state open` — open bugs
- `gh issue list --milestone "v2.0"` — issues in milestone
- `gh issue list --search "QUERY"` — search with GitHub query syntax

## Comment on Issue

```bash
gh issue comment NUMBER --body "COMMENT TEXT"
```

## Close Issue

```bash
gh issue close NUMBER [--reason "completed|not_planned"]
```

> **Destructive** — confirm with user before closing.

## Reopen Issue

```bash
gh issue reopen NUMBER
```

</ticket_operations>

<pr_operations>

## Create PR

```bash
gh pr create --title "TITLE" --body "BODY" [--base BRANCH] [--head BRANCH] [--draft] [--label LABEL] [--assignee USER] [--reviewer USER] [--milestone NAME]
```

**Common patterns**:
- `gh pr create --fill` — auto-fill title/body from commits
- `gh pr create --draft` — create as draft PR
- `gh pr create --base main` — target specific base branch

## View PR

```bash
gh pr view [NUMBER|BRANCH|URL] [--json FIELDS] [--comments]
```

**Useful JSON fields**: `title,body,state,labels,assignees,reviewers,reviews,mergeable,checks,url,additions,deletions,files`

```bash
gh pr view NUMBER --json title,body,state,reviews,checks,mergeable
```

## List PRs

```bash
gh pr list [--state open|closed|merged|all] [--label LABEL] [--assignee USER] [--base BRANCH] [--head BRANCH] [--limit N] [--json FIELDS]
```

**Common filters**:
- `gh pr list --author @me` — my PRs
- `gh pr list --review-requested @me` — PRs needing my review
- `gh pr list --state open --base main` — open PRs targeting main
- `gh pr list --search "QUERY"` — search with GitHub query syntax

## Review PR

```bash
gh pr review NUMBER --approve [--body "LGTM"]
gh pr review NUMBER --request-changes --body "FEEDBACK"
gh pr review NUMBER --comment --body "COMMENT"
```

## Merge PR

```bash
gh pr merge NUMBER [--merge|--squash|--rebase] [--auto] [--delete-branch]
```

> **Destructive** — confirm with user before merging. Clarify merge strategy.

**Common patterns**:
- `gh pr merge NUMBER --squash --delete-branch` — squash merge and clean up
- `gh pr merge NUMBER --auto --squash` — auto-merge when checks pass

## Close PR (without merging)

```bash
gh pr close NUMBER [--delete-branch]
```

> **Destructive** — confirm with user before closing.

## PR Checks

```bash
gh pr checks NUMBER [--json FIELDS]
```

## PR Diff

```bash
gh pr diff NUMBER
```

</pr_operations>

<advanced>

## Search (issues and PRs)

```bash
gh search issues "QUERY" [--repo OWNER/REPO] [--type issue|pr] [--state open|closed] [--limit N]
```

## Labels

```bash
gh label list
gh label create "NAME" --color "HEX" --description "DESC"
```

## Milestones

```bash
gh api repos/{owner}/{repo}/milestones --jq '.[].title'
```

## Link Issue to PR

Include `Fixes #NUMBER` or `Closes #NUMBER` in the PR body to auto-link.

</advanced>

<output_formatting>
When displaying results, prefer `--json` output parsed into readable format. Key patterns:

```bash
# Compact issue list
gh issue list --json number,title,state,labels --jq '.[] | "#\(.number) [\(.state)] \(.title)"'

# PR with checks status
gh pr view NUMBER --json title,state,checks --jq '{title,state,checks: [.checks[] | {name,status,conclusion}]}'
```
</output_formatting>
