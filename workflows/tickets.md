# Ticket Operations — Shared Workflow Reference

<overview>
This document maps canonical ticket operations to their provider-specific commands. Use this as a quick-reference when translating user intent across providers.
</overview>

<operation name="create">
## Create Ticket

| Provider | Command |
|---|---|
| Azure DevOps | `az boards work-item create --type "TYPE" --title "TITLE"` |
| GitHub | `gh issue create --title "TITLE" --body "BODY"` |
| GitLab | `glab issue create --title "TITLE" --description "DESC"` |
| Jira | `jira issue create -t "TYPE" -s "SUMMARY"` |
| Linear | `linear issue create --title "TITLE" --team TEAM` |
| Plane | MCP: `mcp__plane__create_issue` with workspace, project, title |

**Common fields to capture**: title/summary, description/body, type (if applicable), assignee, labels/tags, priority, milestone/iteration
</operation>

<operation name="view">
## View Ticket

| Provider | Command |
|---|---|
| Azure DevOps | `az boards work-item show --id NUMBER` |
| GitHub | `gh issue view NUMBER` |
| GitLab | `glab issue view NUMBER` |
| Jira | `jira issue view ISSUE-KEY` |
| Linear | `linear issue view ISSUE-ID` |
| Plane | MCP: `mcp__plane__get_issue` with workspace, project, issue_id |

**Display**: Show title, status/state, type, assignee, labels, description, and recent comments.
</operation>

<operation name="update">
## Update Ticket

| Provider | Command |
|---|---|
| Azure DevOps | `az boards work-item update --id NUMBER --field "value"` |
| GitHub | `gh issue edit NUMBER --title/--body/--add-label` |
| GitLab | `glab issue update NUMBER --title/--description/--add-label` |
| Jira | `jira issue edit ISSUE-KEY --summary/--body/--assignee` |
| Linear | `linear issue update ISSUE-ID --title/--assignee/--state` |
| Plane | MCP: `mcp__plane__update_issue` with workspace, project, issue_id, fields |

**Updatable fields**: title, description, assignee, labels/tags, state/status, priority, milestone/iteration
</operation>

<operation name="list">
## List / Query Tickets

| Provider | Command |
|---|---|
| Azure DevOps | `az boards query --wiql "SELECT ... FROM workitems WHERE ..."` |
| GitHub | `gh issue list --state open --assignee @me` |
| GitLab | `glab issue list --opened --mine` |
| Jira | `jira issue list -q "JQL QUERY"` |
| Linear | `linear issue list --assignee me --team TEAM` |
| Plane | MCP: `mcp__plane__list_issues` with workspace, project, filters |

**Common filters**: assigned to me, open/closed state, label/type, milestone/sprint, recently updated
</operation>

<operation name="comment">
## Comment on Ticket

| Provider | Command |
|---|---|
| Azure DevOps | `az boards work-item update --id NUMBER --discussion "TEXT"` |
| GitHub | `gh issue comment NUMBER --body "TEXT"` |
| GitLab | `glab issue note NUMBER --message "TEXT"` |
| Jira | `jira issue comment add ISSUE-KEY "TEXT"` |
| Linear | `linear issue comment ISSUE-ID "TEXT"` |
| Plane | MCP: `mcp__plane__create_comment` with workspace, project, issue_id, body |
</operation>

<operation name="close">
## Close Ticket

| Provider | Command |
|---|---|
| Azure DevOps | `az boards work-item update --id NUMBER --state "Closed"` |
| GitHub | `gh issue close NUMBER` |
| GitLab | `glab issue close NUMBER` |
| Jira | `jira issue move ISSUE-KEY "Done"` |
| Linear | `linear issue update ISSUE-ID --state "Done"` |
| Plane | MCP: `mcp__plane__update_issue` with state set to Done |

> **Destructive** — always confirm with user before closing.
</operation>

<operation name="transition">
## Transition / Change Status

| Provider | Command |
|---|---|
| Azure DevOps | `az boards work-item update --id NUMBER --state "STATE"` |
| GitHub | Close/reopen (binary: open or closed) + labels for workflow |
| GitLab | Close/reopen (binary) + labels for workflow |
| Jira | `jira issue move ISSUE-KEY "STATUS"` |
| Linear | `linear issue update ISSUE-ID --state "STATE"` |
| Plane | MCP: `mcp__plane__update_issue` with state field |

**Note**: Jira, Azure DevOps, Linear, and Plane have rich workflow state machines. GitHub and GitLab use open/closed with labels to approximate workflow states.
</operation>

<intent_mapping>
## User Intent → Operation Mapping

| User says | Operation | Notes |
|---|---|---|
| "create a ticket/issue/bug/story" | create | Detect type from context |
| "show me ticket X" / "what's the status of X" | view | |
| "update/edit ticket X" | update | |
| "list my tickets" / "what am I working on" | list | Filter: assignee = me, state = open |
| "find bugs in project X" | list | Filter: type = bug, project = X |
| "comment on ticket X" | comment | |
| "close ticket X" / "mark X as done" | close/transition | Confirm before executing |
| "move X to in progress" | transition | |
| "assign X to USER" | update | Update assignee field |
| "add label Y to X" | update | Update labels field |
</intent_mapping>
