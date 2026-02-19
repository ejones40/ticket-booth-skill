# Ticket Booth

A meta-skill for Claude Code that provides a single entry point for ticket, issue, and pull request management across 6 providers.

## Supported Providers

| Provider | Interface | Ticket Ops | PR Ops |
|---|---|---|---|
| Azure DevOps | `az` CLI | Yes | Yes |
| GitHub | `gh` CLI | Yes | Yes |
| GitLab | `glab` CLI | Yes | Yes (MR) |
| Jira | `jira` CLI | Yes | No — routes to linked code provider |
| Linear | `linear` CLI | Yes | No — routes to linked code provider |
| Plane | MCP server | Yes | No — routes to linked code provider |

## Installation

### Install the Skill

Clone this repo into your Claude Code skills directory:

```bash
git clone https://github.com/mtallentb/ticket-booth-skill.git ~/.claude/skills/ticket-booth
```

Or add it as a skill reference in your project's `.claude/settings.json`.

### Install Provider CLIs

Install the CLI for each provider you plan to use:

| Provider | Install | Auth Setup |
|---|---|---|
| Azure DevOps | `brew install azure-cli && az extension add --name azure-devops` | `az login` |
| GitHub | `brew install gh` | `gh auth login` |
| GitLab | `brew install glab` | `glab auth login` |
| Jira | `brew install ankitpokhrel/jira-cli/jira-cli` | `jira init` |
| Linear | `brew install linear` or `npm install -g @linear/cli` | `linear auth` |
| Plane | No CLI — configure MCP server (see below) | API key in MCP config |

**Linux/Windows alternatives:**

- **GitHub**: `sudo apt install gh` / `winget install GitHub.cli`
- **GitLab**: Download from [GitLab CLI releases](https://gitlab.com/gitlab-org/cli/-/releases) / `winget install GLab.GLab`
- **Azure DevOps**: `curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash` / `winget install Microsoft.AzureCLI`
- **Jira**: Download from [jira-cli releases](https://github.com/ankitpokhrel/jira-cli/releases) / `scoop install jira-cli`
- **Linear**: `npm install -g @linear/cli` (all platforms)

### Configure Plane MCP Server (Optional)

Plane requires an MCP server instead of a CLI. Add this to your `.claude/mcp.json`:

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

## How It Works

Ticket Booth operates in three stages: **detect**, **route**, and **execute**.

### 1. Detection

When invoked, the skill identifies the provider automatically:

- **URL matching** — `github.com/*` maps to GitHub, `linear.app/*` to Linear, `plane.so/*` to Plane, etc.
- **Git remote** — `git remote -v` hostname matching works for GitHub, GitLab, and Azure DevOps
- **Ticket ID patterns** — `#123` resolves to GitHub/GitLab via git remote; `PROJ-123` resolves to Jira or Linear (disambiguated via URL or user input)
- **Fallback** — asks the user directly

The detected provider is cached for the duration of the conversation.

### 2. Routing

Once detected, the skill loads the appropriate provider file from `providers/` and references shared workflow tables from `workflows/`.

### 3. Execution

Before running any command:

1. **Verifies install** — runs the CLI install check (e.g., `gh --version`) or checks for MCP tools (e.g., `mcp__plane__*`)
2. **Verifies auth** — runs the auth check (e.g., `gh auth status`) or confirms MCP API key configuration
3. **Translates intent** — maps natural language ("close that ticket", "list my bugs") to the provider-specific command
4. **Confirms destructive ops** — prompts before closing, merging, or bulk operations
5. **Executes** — runs CLI commands via Bash, or calls MCP tools directly for MCP-only providers

## Architecture

```
SKILL.md                        # Entry point — detection, routing, rules
providers/
  azure-devops.md               # az CLI commands
  github.md                     # gh CLI commands
  gitlab.md                     # glab CLI commands
  jira.md                       # jira CLI commands
  linear.md                     # linear CLI commands
  plane.md                      # MCP tool calls (no CLI)
workflows/
  tickets.md                    # Cross-provider ticket operation lookup table
  pull-requests.md              # Cross-provider PR/MR operation lookup table
references/
  provider-map.md               # URL patterns, CLI tools, terminology, feature parity
```

## Key Design Patterns

### CLI vs MCP Providers

Five providers use CLI tools executed via Bash. Plane is the first **MCP-only provider** — it has no CLI and all operations use MCP tool calls directly. This establishes the pattern for future providers without CLIs.

### PR Routing

Only GitHub, GitLab, and Azure DevOps manage PRs natively. Jira, Linear, and Plane route PR operations to the linked code hosting provider and suggest smart-linking strategies (e.g., including `ENG-123` in branch names for Linear auto-linking).

### Terminology Translation

Users can say "ticket", "issue", "work item", "bug", "PR", or "MR" interchangeably. The skill maps to the correct provider-specific term using the translation table in `references/provider-map.md`.

### Shared Workflows

The `workflows/` files act as cross-provider lookup tables for every operation (create, view, update, list, comment, close, transition, merge, review). This allows quick command lookup without loading every provider file.

## Adding a New Provider

1. Create `providers/<name>.md` following the structure of existing providers
2. Add URL patterns and CLI/MCP info to `references/provider-map.md`
3. Add detection patterns and routing entry to `SKILL.md`
4. Add rows to all operation tables in `workflows/tickets.md` and `workflows/pull-requests.md`
5. For MCP-only providers, follow the pattern established by `providers/plane.md`
