# Jira Provider — `jira` CLI

<prerequisites>
**CLI**: `jira` (jira-cli / go-jira)
**Install check**: `jira --version`
**Auth check**: `jira me`
**Install instructions**:
- macOS:
  ```bash
  brew tap ankitpokhrel/jira-cli
  brew install jira-cli
  ```
- Linux: Download from https://github.com/ankitpokhrel/jira-cli/releases
- Windows: `scoop install jira-cli`

**Initial setup**:
```bash
jira init
```
This walks through setting up the Jira server URL, authentication (API token), and default project.

**Context**: Unlike git-based providers, Jira requires explicit project configuration. The CLI stores config in `~/.config/.jira/.config.yml`.
</prerequisites>

<ticket_operations>

## Create Issue

```bash
jira issue create -t "TYPE" -s "SUMMARY" [-b "DESCRIPTION"] [-p PROJECT] [-a "ASSIGNEE"] [-l "LABEL" -l "LABEL2"] [-P PRIORITY] [--component "COMPONENT"]
```

**Issue types**: Bug, Story, Task, Epic, Sub-task (varies by project)

**Interactive**: `jira issue create` (prompts for all fields)

**Examples**:
```bash
# Create a bug
jira issue create -tBug -s "Login fails on Safari" -b "Steps to reproduce: ..." -PHIGH

# Create a story
jira issue create -tStory -s "As a user, I want to reset my password" -b "Acceptance criteria: ..."

# Create an epic
jira issue create -tEpic -s "User Authentication Overhaul" --custom epic-name="Auth V2"
```

## View Issue

```bash
jira issue view ISSUE-KEY
```

**Raw/JSON output**:
```bash
jira issue view ISSUE-KEY --raw
```

**Fields shown**: Summary, status, type, priority, assignee, reporter, labels, description, comments

## Edit Issue

```bash
jira issue edit ISSUE-KEY [--summary "NEW SUMMARY"] [--body "NEW DESCRIPTION"] [--assignee "USER"] [--label "LABEL"] [--priority "PRIORITY"] [--component "COMPONENT"]
```

**Interactive**: `jira issue edit ISSUE-KEY` (opens editor)

## List Issues (JQL)

```bash
jira issue list [--project PROJECT] [--type TYPE] [--status STATUS] [--assignee USER] [--label LABEL] [--priority PRIORITY] [--resolution RESOLUTION] [-q "JQL QUERY"] [--plain] [--columns KEY,SUMMARY,STATUS,ASSIGNEE]
```

**Common filters**:
```bash
# My open issues
jira issue list --assignee $(jira me) --resolution Unresolved

# Open bugs in project
jira issue list --project PROJ --type Bug --resolution Unresolved

# Current sprint items
jira sprint list --current

# Custom JQL
jira issue list -q "project = PROJ AND sprint in openSprints() AND assignee = currentUser() ORDER BY priority DESC"

# Issues updated recently
jira issue list -q "project = PROJ AND updated >= -7d ORDER BY updated DESC"
```

## Comment on Issue

```bash
jira issue comment add ISSUE-KEY "COMMENT TEXT"
```

**Interactive**: `jira issue comment add ISSUE-KEY` (opens editor)

## Transition Issue (Change Status)

```bash
jira issue move ISSUE-KEY "STATUS"
```

**Common transitions**:
```bash
jira issue move PROJ-123 "In Progress"
jira issue move PROJ-123 "In Review"
jira issue move PROJ-123 "Done"
```

> **Important**: Available transitions depend on the project's workflow. Use `jira issue view ISSUE-KEY` to see current status, then the appropriate transition name.

> **Destructive** (for "Done"/"Closed") — confirm with user before closing.

## Assign Issue

```bash
jira issue assign ISSUE-KEY "USER"
jira issue assign ISSUE-KEY ""  # unassign
```

## Link Issues

```bash
jira issue link ISSUE-KEY-1 ISSUE-KEY-2 "LINK-TYPE"
```

**Link types**: Blocks, is blocked by, duplicates, is duplicated by, relates to

</ticket_operations>

<sprint_operations>

## List Sprints

```bash
jira sprint list [--current] [--state active|closed|future]
```

## Add to Sprint

```bash
jira sprint add SPRINT-ID ISSUE-KEY
```

## Sprint Board

```bash
jira board list
```

</sprint_operations>

<pr_note>
## Pull Request Operations

**Jira does not manage pull requests directly.** PRs are handled by the linked code hosting provider (GitHub, GitLab, Bitbucket).

When a user asks for PR operations in a Jira context:

1. **Check for linked provider** — look at the project's development integrations or ask the user which code hosting provider they use
2. **Route to the appropriate provider skill**:
   - GitHub → `providers/github.md`
   - GitLab → `providers/gitlab.md`
   - Bitbucket → not yet supported, inform user
3. **Smart linking** — include the Jira issue key in PR/MR titles or branch names (e.g., `PROJ-123-fix-login`) so Jira's integration auto-links them

**Helpful message template**:
> Jira doesn't manage PRs directly. Your project appears to use [PROVIDER] for code hosting. I'll use the [PROVIDER] provider for PR operations. To link this PR to your Jira issue, include the issue key (e.g., PROJ-123) in the PR title or branch name.
</pr_note>

<advanced>

## Epic Operations

```bash
# List epics
jira epic list --project PROJECT [--state open|closed]

# Add issue to epic
jira epic add EPIC-KEY ISSUE-KEY
```

## Custom Fields

```bash
# Set custom field
jira issue edit ISSUE-KEY --custom "field-name=value"
```

## Bulk Operations

```bash
# Bulk transition (via JQL)
jira issue list -q "JQL" --plain --columns KEY | while read key; do jira issue move "$key" "STATUS"; done
```

> **Destructive** — always confirm bulk operations with user.

## Export

```bash
jira issue list -q "JQL" --plain --columns KEY,SUMMARY,STATUS,ASSIGNEE,PRIORITY
```

## Configuration

```bash
# Show current config
jira config

# Reconfigure
jira init
```

</advanced>

<output_formatting>
Use `--raw` for JSON-like output or `--plain` for tab-separated output suitable for parsing.

```bash
# Plain output with specific columns
jira issue list --project PROJ --plain --columns KEY,SUMMARY,STATUS,ASSIGNEE,PRIORITY

# Raw output for single issue
jira issue view ISSUE-KEY --raw
```

When displaying Jira issues, always show: Key, Summary, Status, Type, Priority, Assignee.
</output_formatting>
