# Plane Provider — MCP Server

<prerequisites>
**Interface**: MCP (Model Context Protocol) — no CLI available
**Connection check**: Verify the Plane MCP server is available by checking for Plane-related MCP tools (e.g., tools prefixed with `mcp__plane__`)
**Install instructions**:
- Add the Plane MCP server to your Claude Code MCP configuration (`.claude/mcp.json` or project settings)
- The Plane MCP server connects to your Plane instance via API key

**MCP server configuration example** (in `.claude/mcp.json`):
```json
{
  "mcpServers": {
    "plane": {
      "command": "npx",
      "args": ["-y", "@anthropic/plane-mcp-server"],
      "env": {
        "PLANE_API_KEY": "your-api-key",
        "PLANE_BASE_URL": "https://app.plane.so"
      }
    }
  }
}
```

**Context**: Plane is detected via `plane.so` URLs or self-hosted Plane instance URLs. Unlike CLI-based providers, all operations use MCP tool calls instead of Bash commands.
</prerequisites>

<mcp_pattern>
## MCP-Only Provider Pattern

Plane is an **MCP-only provider** — it has no CLI tool. All operations are performed via MCP tool calls instead of Bash commands.

**How to invoke Plane operations**:
1. Verify the Plane MCP server is connected (check for `mcp__plane__*` tools)
2. Call the appropriate MCP tool directly — do NOT wrap in Bash
3. MCP tools return structured data that can be formatted for the user

**If the MCP server is not available**:
- Inform the user that Plane requires the Plane MCP server
- Provide setup instructions from the prerequisites section
- Suggest checking their MCP configuration

**General MCP tool pattern**:
```
Tool: mcp__plane__<operation>
Parameters: { workspace: "WORKSPACE", project: "PROJECT", ... }
```
</mcp_pattern>

<ticket_operations>

## Create Issue

```
Tool: mcp__plane__create_issue
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  title: "TITLE"
  description: "DESCRIPTION"
  priority: "urgent|high|medium|low|none"
  state: "STATE_ID"
  assignees: ["USER_ID"]
  labels: ["LABEL_ID"]
```

**Fields**: title (required), description, priority, state, assignees, labels, module, cycle

## View Issue

```
Tool: mcp__plane__get_issue
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  issue_id: "ISSUE_ID"
```

**Display**: Show title, state, priority, assignees, labels, description, comments, and activity.

## Update Issue

```
Tool: mcp__plane__update_issue
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  issue_id: "ISSUE_ID"
  title: "NEW TITLE"        # optional
  description: "NEW DESC"    # optional
  priority: "PRIORITY"       # optional
  state: "STATE_ID"          # optional
  assignees: ["USER_ID"]     # optional
  labels: ["LABEL_ID"]       # optional
```

## List Issues

```
Tool: mcp__plane__list_issues
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  state: "STATE_NAME"        # optional filter
  assignee: "USER_ID"        # optional filter
  priority: "PRIORITY"       # optional filter
  label: "LABEL_ID"          # optional filter
  limit: N                   # optional
```

**Common filters**:
- Filter by state: "Backlog", "Todo", "In Progress", "Done", "Cancelled"
- Filter by assignee: pass user ID
- Filter by priority: "urgent", "high", "medium", "low", "none"

## Comment on Issue

```
Tool: mcp__plane__create_comment
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  issue_id: "ISSUE_ID"
  body: "COMMENT TEXT"
```

## Transition Issue (Change State)

```
Tool: mcp__plane__update_issue
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  issue_id: "ISSUE_ID"
  state: "STATE_ID"
```

**Common states**: Backlog, Todo, In Progress, Done, Cancelled

> **Destructive** (for "Done"/"Cancelled") — confirm with user before completing or canceling.

## Close Issue

```
Tool: mcp__plane__update_issue
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  issue_id: "ISSUE_ID"
  state: "DONE_STATE_ID"
```

> **Destructive** — confirm with user before closing.

## Assign Issue

```
Tool: mcp__plane__update_issue
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  issue_id: "ISSUE_ID"
  assignees: ["USER_ID"]
```

</ticket_operations>

<pr_note>
## Pull Request Operations

**Plane does not manage pull requests.** PRs are handled by the linked code hosting provider (GitHub, GitLab).

When a user asks for PR operations in a Plane context:

1. **Check for linked provider** — ask the user which code hosting provider they use if not obvious from git remote
2. **Route to the appropriate provider skill**:
   - GitHub → `providers/github.md`
   - GitLab → `providers/gitlab.md`
3. **Smart linking** — include the Plane issue identifier in PR titles or branch names so any configured integrations can auto-link

**Helpful message template**:
> Plane doesn't manage PRs directly. Your project appears to use [PROVIDER] for code hosting. I'll use the [PROVIDER] provider for PR operations.
</pr_note>

<advanced>

## Project Operations

```
Tool: mcp__plane__list_projects
Parameters:
  workspace: "WORKSPACE_SLUG"

Tool: mcp__plane__get_project
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
```

## Cycle Operations (Sprints)

```
Tool: mcp__plane__list_cycles
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"

Tool: mcp__plane__get_cycle
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  cycle_id: "CYCLE_ID"

Tool: mcp__plane__add_issue_to_cycle
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  cycle_id: "CYCLE_ID"
  issue_ids: ["ISSUE_ID"]
```

## Module Operations

```
Tool: mcp__plane__list_modules
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"

Tool: mcp__plane__add_issue_to_module
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  module_id: "MODULE_ID"
  issue_ids: ["ISSUE_ID"]
```

## Labels

```
Tool: mcp__plane__list_labels
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"

Tool: mcp__plane__create_label
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
  name: "LABEL_NAME"
  color: "#HEX"
```

## States

```
Tool: mcp__plane__list_states
Parameters:
  workspace: "WORKSPACE_SLUG"
  project: "PROJECT_ID"
```

Use this to discover available states and their IDs for issue transitions.

## Workspace Members

```
Tool: mcp__plane__list_members
Parameters:
  workspace: "WORKSPACE_SLUG"
```

Use this to discover user IDs for assignment operations.

</advanced>

<output_formatting>
MCP tools return structured JSON data. Format the results readably for the user.

When displaying Plane issues, always show: Issue ID, Title, State, Priority, Assignees.

**Note**: Since Plane uses MCP tool calls, there are no shell formatting tricks. Parse the returned JSON and present it in a clean, readable format using markdown tables or bullet lists.
</output_formatting>
