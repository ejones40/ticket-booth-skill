# Azure DevOps Provider — `az` CLI

<prerequisites>
**CLI**: `az` (Azure CLI) with `azure-devops` extension
**Install check**: `az extension show --name azure-devops`
**Auth check**: `az account show`
**Install instructions**:
- macOS: `brew install azure-cli && az extension add --name azure-devops`
- Linux: `curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash && az extension add --name azure-devops`
- Windows: `winget install Microsoft.AzureCLI && az extension add --name azure-devops`

**Context**: Requires organization and project defaults:
```bash
az devops configure --defaults organization=https://dev.azure.com/ORG project=PROJECT
```

Or pass `--org` and `--project` with each command.
</prerequisites>

<ticket_operations>

## Create Work Item

```bash
az boards work-item create --type "TYPE" --title "TITLE" [--description "DESC"] [--assigned-to "USER"] [--area "AREA PATH"] [--iteration "ITERATION PATH"] [--fields "key=value"]
```

**Work item types**: Bug, Task, User Story, Feature, Epic, Issue

**Examples**:
```bash
az boards work-item create --type "Bug" --title "Login fails on Safari" --assigned-to "user@org.com"
az boards work-item create --type "User Story" --title "As a user, I want to reset my password" --description "Acceptance criteria: ..."
```

## View Work Item

```bash
az boards work-item show --id NUMBER [--fields all] [--expand relations]
```

**With relations** (linked items, PRs):
```bash
az boards work-item show --id NUMBER --expand relations --output json
```

## Update Work Item

```bash
az boards work-item update --id NUMBER [--title "NEW TITLE"] [--description "DESC"] [--assigned-to "USER"] [--state "STATE"] [--fields "key=value"]
```

**State transitions**: New -> Active -> Resolved -> Closed (varies by work item type and process template)

```bash
az boards work-item update --id NUMBER --state "Active"
az boards work-item update --id NUMBER --state "Closed" --fields "Reason=Fixed"
```

## List / Query Work Items (WIQL)

```bash
az boards query --wiql "SELECT [System.Id], [System.Title], [System.State] FROM workitems WHERE [System.AssignedTo] = @Me AND [System.State] <> 'Closed' ORDER BY [System.ChangedDate] DESC"
```

**Common queries**:
```bash
# My active items
az boards query --wiql "SELECT [System.Id], [System.Title], [System.State], [System.WorkItemType] FROM workitems WHERE [System.AssignedTo] = @Me AND [System.State] = 'Active'"

# Open bugs in current iteration
az boards query --wiql "SELECT [System.Id], [System.Title] FROM workitems WHERE [System.WorkItemType] = 'Bug' AND [System.State] <> 'Closed' AND [System.IterationPath] = @CurrentIteration"

# Recently updated items
az boards query --wiql "SELECT [System.Id], [System.Title], [System.ChangedDate] FROM workitems WHERE [System.ChangedDate] > @Today - 7 ORDER BY [System.ChangedDate] DESC"
```

## Comment on Work Item

```bash
az boards work-item update --id NUMBER --discussion "COMMENT TEXT"
```

## Close Work Item

```bash
az boards work-item update --id NUMBER --state "Closed"
```

> **Destructive** — confirm with user before closing.

</ticket_operations>

<pr_operations>

## Create PR

```bash
az repos pr create --title "TITLE" --description "DESCRIPTION" [--source-branch BRANCH] [--target-branch BRANCH] [--draft] [--reviewers "USER1 USER2"] [--work-items NUMBER]
```

**Common patterns**:
```bash
# Create PR linking to work item
az repos pr create --title "Fix login bug" --description "Fixes AB#1234" --work-items 1234 --target-branch main

# Create draft PR
az repos pr create --title "WIP: New feature" --draft true
```

## View PR

```bash
az repos pr show --id NUMBER [--output json]
```

## List PRs

```bash
az repos pr list [--status active|completed|abandoned|all] [--creator USER] [--reviewer USER] [--target-branch BRANCH] [--top N] [--output json]
```

**Common filters**:
```bash
# My active PRs
az repos pr list --creator "user@org.com" --status active

# PRs I need to review
az repos pr list --reviewer "user@org.com" --status active

# PRs targeting main
az repos pr list --target-branch main --status active
```

## Update PR

```bash
az repos pr update --id NUMBER [--title "NEW TITLE"] [--description "DESC"] [--status active|completed|abandoned] [--auto-complete true] [--squash true]
```

## Add Reviewers

```bash
az repos pr reviewer add --id NUMBER --reviewers "user1@org.com user2@org.com"
```

## PR Policies / Checks

```bash
az repos pr policy list --id NUMBER
```

## Set Auto-Complete

```bash
az repos pr update --id NUMBER --auto-complete true --squash true --delete-source-branch true
```

## Complete (Merge) PR

```bash
az repos pr update --id NUMBER --status completed [--squash true] [--delete-source-branch true]
```

> **Destructive** — confirm with user before merging. Clarify merge strategy (merge, squash, rebase).

## Abandon PR

```bash
az repos pr update --id NUMBER --status abandoned
```

> **Destructive** — confirm with user before abandoning.

</pr_operations>

<advanced>

## Work Item Relations

```bash
# Link work item to PR
az boards work-item relation add --id WORK_ITEM_ID --relation-type "ArtifactLink" --target-url "vstfs:///Git/PullRequestId/PROJECT_ID%2fREPO_ID%2fPR_ID"
```

## Work Item Tags

```bash
az boards work-item update --id NUMBER --fields "System.Tags=tag1; tag2; tag3"
```

## Area and Iteration Paths

```bash
az boards area project list
az boards iteration project list
```

## Configure Defaults

```bash
az devops configure --defaults organization=https://dev.azure.com/ORG project=PROJECT
az devops configure --list  # show current defaults
```

</advanced>

<output_formatting>
Azure DevOps CLI supports `--output json`, `--output table`, and `--output yaml`. Prefer `--output json` for parsing, then format results readably.

```bash
# Get work item as JSON and extract key fields
az boards work-item show --id NUMBER --output json --query "{id:id, title:fields.\"System.Title\", state:fields.\"System.State\", assignedTo:fields.\"System.AssignedTo\".displayName}"
```
</output_formatting>
