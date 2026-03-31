# tc-agent

A self-contained AI agent workspace for general-purpose automation. Skills and agents live as markdown files that improve over time through use and feedback.

## Structure

| Directory | Purpose |
|-----------|---------|
| `skills/` | Reusable, single-task prompt definitions |
| `agents/` | Multi-step workflows that compose skills |
| `scripts/` | Executable scripts for CLI, cron, and webhooks |
| `logs/` | Execution logs and improvement proposals |
| `.mcp.json` | MCP server configuration (project-local) |

## How It Works

**Skills** are focused prompts that handle one type of task. **Agents** compose skills into larger workflows. Both are markdown files with frontmatter — easy to read, version, and improve.

When something goes wrong or feedback is given, it gets logged. Logged issues become proposed edits to skill/agent definitions, applied only after review. This is how the system gets better over time.

## Skills

*No skills defined yet.*

## Agents

*No agents defined yet.*

## Scripts

*No scripts defined yet.*

## MCP Servers

Configured in [.mcp.json](.mcp.json). Secrets are referenced via environment variables.

| Server | Purpose | Required Env Vars |
|--------|---------|-------------------|
| `figma-console` | Figma design read/write | `FIGMA_ACCESS_TOKEN` |
