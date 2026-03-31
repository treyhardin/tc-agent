# tc-agent

A self-contained AI agent workspace for general-purpose automation. Skills and agents live as markdown files that improve over time through use and feedback.

## Structure

| Directory | Purpose |
|-----------|---------|
| `.claude/rules/` | Domain-specific instructions, auto-loaded every session |
| `skills/` | Reusable, single-task prompt definitions |
| `agents/` | Multi-step workflows that compose skills |
| `prompts/` | Reusable prompt fragments included by skills/agents |
| `contexts/` | Project-specific context for external projects |
| `scripts/` | Executable scripts for CLI, cron, and webhooks |
| `logs/` | Execution logs and improvement proposals |
| `.mcp.json` | MCP server configuration (project-local) |

## How It Works

**Skills** are focused prompts that handle one type of task. **Agents** compose skills into larger workflows. **Prompt fragments** are shared instruction blocks that skills and agents include at runtime. All are markdown files with frontmatter — easy to read, version, and improve.

When something goes wrong or feedback is given, it gets logged. Logged issues become proposed edits to skill/agent definitions, applied only after review. Recurring patterns get consolidated into rules in `.claude/rules/`. This is how the system gets better over time.

## Rules

| File | Domain |
|------|--------|
| [general.md](.claude/rules/general.md) | Naming, composition, and quality conventions |
| [css-conventions.md](.claude/rules/css-conventions.md) | Vanilla CSS and variable system |
| [solidjs-patterns.md](.claude/rules/solidjs-patterns.md) | Solid.js reactivity patterns |
| [sanity-patterns.md](.claude/rules/sanity-patterns.md) | Sanity CMS conventions |

## Skills

*No skills defined yet.*

## Agents

*No agents defined yet.*

## Prompts

*No prompt fragments defined yet.*

## Contexts

*No project contexts defined yet.*

## Scripts

*No scripts defined yet.*

## MCP Servers

Configured in [.mcp.json](.mcp.json). Secrets are referenced via environment variables.

| Server | Purpose | Required Env Vars |
|--------|---------|-------------------|
| `figma-console` | Figma design read/write | `FIGMA_ACCESS_TOKEN` |
