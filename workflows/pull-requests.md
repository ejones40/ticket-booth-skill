# Pull Request / Merge Request Operations — Shared Workflow Reference

<overview>
This document maps canonical PR/MR operations to their provider-specific commands. Use this as a quick-reference when translating user intent across providers.

**Terminology**: GitHub and Azure DevOps use "Pull Request" (PR). GitLab uses "Merge Request" (MR). Jira, Linear, and Plane do not manage PRs directly — see their respective providers for routing guidance to the linked code hosting provider.
</overview>

<operation name="create">
## Create PR / MR

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr create --title "TITLE" --description "DESC"` |
| GitHub | `gh pr create --title "TITLE" --body "BODY"` |
| GitLab | `glab mr create --title "TITLE" --description "DESC"` |
| Jira | N/A — route to linked code provider |
| Linear | N/A — route to linked code provider (GitHub/GitLab) |
| Plane | N/A — route to linked code provider |

**Common fields**: title, description/body, source branch, target branch, reviewers, draft flag, linked ticket
</operation>

<operation name="view">
## View PR / MR

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr show --id NUMBER` |
| GitHub | `gh pr view NUMBER` |
| GitLab | `glab mr view NUMBER` |
| Jira | N/A — route to linked code provider |
| Linear | N/A — route to linked code provider |
| Plane | N/A — route to linked code provider |

**Display**: Show title, status, author, reviewers, checks/pipeline status, description, and merge readiness.
</operation>

<operation name="list">
## List PRs / MRs

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr list --status active` |
| GitHub | `gh pr list --state open` |
| GitLab | `glab mr list --state opened` |
| Jira | N/A — route to linked code provider |
| Linear | N/A — route to linked code provider |
| Plane | N/A — route to linked code provider |

**Common filters**: authored by me, review requested, target branch, state (open/merged/closed), labels
</operation>

<operation name="review">
## Review / Approve

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr reviewer add --id NUMBER --reviewers USER` |
| GitHub | `gh pr review NUMBER --approve` / `--request-changes` / `--comment` |
| GitLab | `glab mr approve NUMBER` / `glab mr revoke NUMBER` |
| Jira | N/A |
| Linear | N/A |
| Plane | N/A |

**Review actions**: approve, request changes, comment
</operation>

<operation name="merge">
## Merge PR / MR

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr update --id NUMBER --status completed` |
| GitHub | `gh pr merge NUMBER --squash\|--merge\|--rebase` |
| GitLab | `glab mr merge NUMBER --squash\|--remove-source-branch` |
| Jira | N/A |
| Linear | N/A |
| Plane | N/A |

> **Destructive** — always confirm with user before merging. Clarify merge strategy (merge commit, squash, rebase).

**Merge strategies**:
| Strategy | Azure DevOps | GitHub | GitLab |
|---|---|---|---|
| Merge commit | default | `--merge` | default |
| Squash | `--squash true` | `--squash` | `--squash` |
| Rebase | `--merge-strategy rebase` | `--rebase` | rebase option in UI |
</operation>

<operation name="close">
## Close PR / MR (without merging)

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr update --id NUMBER --status abandoned` |
| GitHub | `gh pr close NUMBER` |
| GitLab | `glab mr close NUMBER` |
| Jira | N/A |
| Linear | N/A |
| Plane | N/A |

> **Destructive** — confirm with user before closing.
</operation>

<operation name="checks">
## CI / Pipeline Status

| Provider | Command |
|---|---|
| Azure DevOps | `az repos pr policy list --id NUMBER` |
| GitHub | `gh pr checks NUMBER` |
| GitLab | `glab ci status` / `glab ci view` |
| Jira | N/A |
| Linear | N/A |
| Plane | N/A |
</operation>

<intent_mapping>
## User Intent → Operation Mapping

| User says | Operation | Notes |
|---|---|---|
| "create a PR/MR" | create | Detect source/target branches from git context |
| "show me PR #X" / "what's the status of my PR" | view | |
| "list my PRs" / "what PRs need review" | list | Filter by author or reviewer |
| "approve PR #X" / "LGTM" | review (approve) | |
| "request changes on PR #X" | review (request changes) | Include feedback |
| "merge PR #X" | merge | Confirm strategy, then execute |
| "close PR #X" | close | Confirm before executing |
| "what checks are failing" | checks | |
| "link PR to ticket X" | create/update | Include ticket ref in PR title/body |
</intent_mapping>

<ticket_linking>
## Linking PRs to Tickets

| Provider | Method |
|---|---|
| Azure DevOps | `--work-items NUMBER` flag or `AB#NUMBER` in description |
| GitHub | `Fixes #NUMBER` or `Closes #NUMBER` in PR body |
| GitLab | `Closes #NUMBER` in MR description |
| Jira | Include `PROJ-123` in branch name or PR title (auto-detected by Jira integration) |
| Linear | Include `ENG-123` in branch name or PR title/body; `Fixes ENG-123` syntax supported |
| Plane | Include Plane issue identifier in branch name or PR title (if integration configured) |
</ticket_linking>
