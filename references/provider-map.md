# Provider Map — Quick Reference

## URL Pattern Detection

| Pattern | Provider |
|---|---|
| `dev.azure.com/*` | Azure DevOps |
| `*.visualstudio.com/*` | Azure DevOps |
| `github.com/*` | GitHub |
| `gitlab.com/*` | GitLab |
| `*.gitlab.*/*` (self-hosted) | GitLab |
| `*.atlassian.net/*` | Jira |
| `jira.*/*` (self-hosted) | Jira |
| `linear.app/*` | Linear |
| `plane.so/*` | Plane |
| `*.plane.*/*` (self-hosted) | Plane |

## Git Remote Detection

| Remote URL contains | Provider |
|---|---|
| `dev.azure.com` or `visualstudio.com` or `vs-ssh.visualstudio.com` | Azure DevOps |
| `github.com` | GitHub |
| `gitlab.com` or `gitlab` in hostname | GitLab |

> **Note:** Jira, Linear, and Plane are not detectable from git remotes — they must be inferred from URLs, ticket ID patterns (e.g., `PROJ-123`), or explicit user input.

## CLI Tools

| Provider | CLI | Install Check | Auth Check |
|---|---|---|---|
| Azure DevOps | `az` (+`azure-devops` extension) | `az extension show --name azure-devops` | `az account show` |
| GitHub | `gh` | `gh --version` | `gh auth status` |
| GitLab | `glab` | `glab --version` | `glab auth status` |
| Jira | `jira` (go-jira-cli/jira-cli) | `jira --version` | `jira me` |
| Linear | `linear` (@linear/cli) | `linear --version` | `linear whoami` |
| Plane | MCP server (no CLI) | Check for `mcp__plane__*` tools | MCP server handles auth via API key |

## Terminology Translation

| Concept | Azure DevOps | GitHub | GitLab | Jira | Linear | Plane |
|---|---|---|---|---|---|---|
| Ticket / work item | Work Item | Issue | Issue | Issue | Issue | Issue |
| Bug report | Bug (work item type) | Issue (labeled `bug`) | Issue (labeled `bug`) | Bug (issue type) | Issue (labeled `Bug`) | Issue (labeled `Bug`) |
| Feature request | User Story / Feature | Issue (labeled `enhancement`) | Issue (labeled `feature`) | Story (issue type) | Issue (labeled `Feature`) | Issue (labeled `Feature`) |
| Task | Task (work item type) | Issue | Issue | Task (issue type) | Issue | Issue |
| Epic | Epic (work item type) | Milestone or Project | Epic | Epic (issue type) | Project | Module |
| Pull request | Pull Request | Pull Request | Merge Request | — (linked from provider) | — (linked from provider) | — (linked from provider) |
| Code review | PR reviewer | PR review | MR approval | — | — | — |
| Board / view | Boards | Projects | Boards | Board / Sprint | Views / Triage | Views / Board |
| Sprint / iteration | Iteration | — | Milestone | Sprint | Cycle | Cycle |

## Ticket ID Patterns

| Pattern | Likely Provider |
|---|---|
| `#123` (numeric only) | GitHub or GitLab (context-dependent) |
| `AB#123` or numeric with org context | Azure DevOps |
| `PROJ-123` (alpha prefix + hyphen + number) | Jira or Linear (disambiguate via URL or user context) |
| `linear.app/*/issue/TEAM-123` URL | Linear |
| `plane.so/*/issues/*` URL | Plane |
| Full URL | Parse URL using patterns above |

## Feature Parity Notes

- **Jira** has no native PR/MR support — PRs are managed by linked providers (GitHub, GitLab, Bitbucket). The Jira skill should detect the linked provider and suggest routing PR operations there.
- **Linear** has no native PR/MR support — PRs are managed via GitHub/GitLab integrations. Linear auto-links PRs when issue IDs appear in branch names or PR descriptions. Linear uses Cycles (similar to sprints) and Projects (similar to epics).
- **Plane** has no native PR/MR support and no CLI — it is an **MCP-only provider**. All operations use MCP tool calls instead of Bash commands. Plane uses Cycles (sprints) and Modules (epics).
- **Azure DevOps** work items have rich type hierarchies (Epic → Feature → User Story → Task/Bug). Other providers use flat issue types with labels.
- **GitLab** uses "Merge Request" (MR) instead of "Pull Request" (PR). The skill should translate seamlessly.
- **GitHub** and **GitLab** auto-detect repo context from the current git remote. Azure DevOps requires org/project configuration.
- **Linear** and **Plane** are not detectable from git remotes — they require URL-based detection or user confirmation.
- **Plane** establishes the pattern for **MCP-only providers** — future providers without CLIs can follow the same pattern: MCP tool calls instead of Bash commands, MCP server connection verification instead of CLI install checks.
