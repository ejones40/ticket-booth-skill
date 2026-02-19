# Linear Provider — `linear` CLI

<prerequisites>
**CLI**: `linear` (Linear CLI)
**Install check**: `linear --version`
**Auth check**: `linear whoami`
**Install instructions**:
- macOS: `brew install linear`
- npm (any platform): `npm install -g @linear/cli`

**Initial setup**:
```bash
linear auth
```
This opens a browser for OAuth authentication. Alternatively, set a personal API key via `LINEAR_API_KEY` environment variable.

**Context**: Linear does not auto-detect from git remotes. Provider is detected via `linear.app` URLs or Linear-style issue IDs (e.g., `ENG-123`) when Linear context is established.
</prerequisites>

<ticket_operations>

## Create Issue

```bash
linear issue create --title "TITLE" --description "DESCRIPTION" [--team TEAM_KEY] [--assignee USER] [--label LABEL] [--priority urgent|high|medium|low|none] [--project PROJECT] [--cycle CYCLE] [--state STATE]
```

**Examples**:
```bash
# Create a bug
linear issue create --title "Login fails on Safari" --description "Steps to reproduce: ..." --team ENG --label Bug --priority high

# Create a feature
linear issue create --title "Add SSO support" --team ENG --label Feature --project "Auth Improvements"
```

**Interactive**: `linear issue create` (prompts for required fields)

## View Issue

```bash
linear issue view ISSUE-ID
```

**Example**: `linear issue view ENG-123`

**Fields shown**: Title, status, priority, assignee, labels, project, cycle, description, comments, relations

## Update Issue

```bash
linear issue update ISSUE-ID [--title "NEW TITLE"] [--description "DESC"] [--assignee USER] [--label LABEL] [--priority PRIORITY] [--state STATE] [--project PROJECT] [--cycle CYCLE]
```

## List Issues

```bash
linear issue list [--team TEAM] [--assignee me|USER] [--state STATE] [--label LABEL] [--project PROJECT] [--cycle current] [--priority PRIORITY] [--limit N]
```

**Common filters**:
```bash
# My open issues
linear issue list --assignee me --state "In Progress"

# Team backlog
linear issue list --team ENG --state "Backlog"

# Current cycle issues
linear issue list --team ENG --cycle current

# High priority bugs
linear issue list --label Bug --priority high
```

## Comment on Issue

```bash
linear issue comment ISSUE-ID "COMMENT TEXT"
```

## Transition Issue (Change State)

```bash
linear issue update ISSUE-ID --state "STATE"
```

**Common states**: Backlog, Todo, In Progress, In Review, Done, Canceled

```bash
linear issue update ENG-123 --state "In Progress"
linear issue update ENG-123 --state "Done"
```

> **Destructive** (for "Done"/"Canceled") — confirm with user before completing or canceling.

## Close Issue

```bash
linear issue update ISSUE-ID --state "Done"
linear issue update ISSUE-ID --state "Canceled"
```

> **Destructive** — confirm with user before closing.

## Assign Issue

```bash
linear issue update ISSUE-ID --assignee "USER"
linear issue update ISSUE-ID --assignee ""  # unassign
```

</ticket_operations>

<pr_note>
## Pull Request Operations

**Linear does not manage pull requests directly.** PRs are handled by the linked code hosting provider (GitHub, GitLab).

When a user asks for PR operations in a Linear context:

1. **Check for linked provider** — Linear integrates with GitHub and GitLab. Ask the user which code hosting provider they use if not obvious from git remote.
2. **Route to the appropriate provider skill**:
   - GitHub → `providers/github.md`
   - GitLab → `providers/gitlab.md`
3. **Smart linking** — include the Linear issue ID in PR/MR titles or branch names (e.g., `eng-123-fix-login`) so Linear's GitHub/GitLab integration auto-links them. Linear also supports `Fixes ENG-123` syntax in PR descriptions.

**Branch naming**: Linear can auto-create branch names from issues. The format is typically `team/issue-id-title-slug` (e.g., `eng/eng-123-fix-login-bug`).

**Helpful message template**:
> Linear doesn't manage PRs directly. Your project appears to use [PROVIDER] for code hosting. I'll use the [PROVIDER] provider for PR operations. To link this PR to your Linear issue, include the issue ID (e.g., ENG-123) in the PR title or branch name.
</pr_note>

<advanced>

## Project Operations

```bash
# List projects
linear project list [--team TEAM]

# View project
linear project view PROJECT_ID
```

## Cycle Operations

```bash
# List cycles
linear cycle list [--team TEAM] [--current]

# View current cycle
linear cycle view --current --team TEAM
```

## Issue Relations

```bash
# Add relation (blocks, is blocked by, related, duplicate)
linear issue relation ISSUE-ID-1 ISSUE-ID-2 --type blocks|related|duplicate
```

**Relation types**: blocks, is blocked by, related to, duplicate of

## Sub-Issues

```bash
# Create sub-issue
linear issue create --title "Sub-task" --parent ISSUE-ID --team TEAM

# List sub-issues
linear issue list --parent ISSUE-ID
```

## Labels

```bash
# List labels
linear label list [--team TEAM]

# Create label
linear label create --name "NAME" --color "#HEX" [--team TEAM]
```

## Teams

```bash
# List teams
linear team list

# View team
linear team view TEAM_KEY
```

## Search

```bash
linear search "QUERY" [--type issue|project|comment]
```

</advanced>

<output_formatting>
Use `--json` or `--output json` flags where available for structured output, then format results readably.

```bash
# JSON issue list
linear issue list --team ENG --json

# Compact issue display
linear issue list --assignee me --columns id,title,state,priority
```

When displaying Linear issues, always show: Issue ID, Title, State, Priority, Assignee.
</output_formatting>
