# GitLab Provider — `glab` CLI

<prerequisites>
**CLI**: `glab` (GitLab CLI)
**Install check**: `glab --version`
**Auth check**: `glab auth status`
**Install instructions**:
- macOS: `brew install glab`
- Linux: `brew install glab` or download from https://gitlab.com/gitlab-org/cli/-/releases
- Windows: `winget install GLab.GLab`

**Context**: Repo is auto-detected from the current git remote. For self-hosted GitLab, authenticate with:
```bash
glab auth login --hostname gitlab.example.com
```
</prerequisites>

<ticket_operations>

## Create Issue

```bash
glab issue create --title "TITLE" --description "DESCRIPTION" [--label LABEL] [--assignee USER] [--milestone NAME] [--confidential] [--weight N]
```

**Interactive**: `glab issue create` (prompts for fields)

**Options**:
- `--label bug,feature` — comma-separated labels
- `--assignee @me` — assign to self
- `--due-date YYYY-MM-DD` — set due date
- `--weight N` — issue weight for planning

## View Issue

```bash
glab issue view NUMBER [--comments] [--system-logs]
```

**Web view**: `glab issue view NUMBER --web`

## Update Issue

```bash
glab issue update NUMBER [--title "NEW TITLE"] [--description "DESC"] [--add-label LABEL] [--remove-label LABEL] [--assignee USER] [--milestone NAME] [--confidential] [--weight N]
```

## List Issues

```bash
glab issue list [--opened|--closed|--all] [--label LABEL] [--assignee USER] [--milestone NAME] [--mine] [--per-page N] [--output json]
```

**Common filters**:
- `glab issue list --mine` — my issues
- `glab issue list --label bug --opened` — open bugs
- `glab issue list --milestone "v2.0"` — issues in milestone
- `glab issue list --search "QUERY"` — search issues
- `glab issue list --group GROUP` — issues across a group

## Comment on Issue

```bash
glab issue note NUMBER --message "COMMENT TEXT"
```

## Close Issue

```bash
glab issue close NUMBER
```

> **Destructive** — confirm with user before closing.

## Reopen Issue

```bash
glab issue reopen NUMBER
```

## Subscribe / Unsubscribe

```bash
glab issue subscribe NUMBER
glab issue unsubscribe NUMBER
```

</ticket_operations>

<mr_operations>

## Create Merge Request

```bash
glab mr create --title "TITLE" --description "DESCRIPTION" [--source-branch BRANCH] [--target-branch BRANCH] [--draft] [--label LABEL] [--assignee USER] [--reviewer USER] [--milestone NAME] [--squash-before-merge] [--remove-source-branch]
```

**Common patterns**:
- `glab mr create --fill` — auto-fill title/description from commits
- `glab mr create --draft` — create as draft MR
- `glab mr create --target-branch main` — target specific branch
- `glab mr create --related-issue NUMBER` — link to issue

**Note**: GitLab uses "Merge Request" (MR), not "Pull Request" (PR). Translate seamlessly when the user says "PR".

## View MR

```bash
glab mr view NUMBER [--comments] [--system-logs]
```

**Web view**: `glab mr view NUMBER --web`

## List MRs

```bash
glab mr list [--state opened|closed|merged|all] [--label LABEL] [--assignee USER] [--reviewer USER] [--source-branch BRANCH] [--target-branch BRANCH] [--mine] [--per-page N] [--output json]
```

**Common filters**:
- `glab mr list --mine` — my MRs
- `glab mr list --reviewer @me` — MRs I need to review
- `glab mr list --state opened --target-branch main` — open MRs targeting main
- `glab mr list --draft` — draft MRs only

## Approve MR

```bash
glab mr approve NUMBER
```

## Revoke Approval

```bash
glab mr revoke NUMBER
```

## Review / Comment on MR

```bash
glab mr note NUMBER --message "FEEDBACK"
```

## Merge MR

```bash
glab mr merge NUMBER [--squash] [--remove-source-branch] [--when-pipeline-succeeds] [--message "MERGE COMMIT MESSAGE"]
```

> **Destructive** — confirm with user before merging. Clarify merge strategy.

**Common patterns**:
- `glab mr merge NUMBER --squash --remove-source-branch` — squash merge and clean up
- `glab mr merge NUMBER --when-pipeline-succeeds` — auto-merge when CI passes

## Close MR (without merging)

```bash
glab mr close NUMBER
```

> **Destructive** — confirm with user before closing.

## Reopen MR

```bash
glab mr reopen NUMBER
```

## MR Diff

```bash
glab mr diff NUMBER
```

## MR Pipeline Status

```bash
glab ci view [BRANCH]
glab ci list
```

</mr_operations>

<advanced>

## Labels

```bash
glab label list
glab label create --name "NAME" --color "#HEX" --description "DESC"
```

## Milestones

```bash
glab milestone list
```

## CI/CD Pipelines

```bash
glab ci status
glab ci view
glab ci list
glab ci retry
```

## Repository Info

```bash
glab repo view
```

## Self-Hosted GitLab

For self-hosted instances, the hostname is detected from the git remote. Ensure authentication:
```bash
glab auth login --hostname gitlab.yourcompany.com
glab auth status --hostname gitlab.yourcompany.com
```

</advanced>

<output_formatting>
Use `--output json` for structured output where available, then format results readably.

```bash
# JSON issue list
glab issue list --output json

# MR with details
glab mr view NUMBER --output json
```

Note: Not all `glab` commands support `--output json`. For those that don't, parse the default text output.
</output_formatting>
