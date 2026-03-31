# CLAUDE.md

## What This Repo Is

This is Trey's general-purpose AI agent workspace — a self-contained repo where skills, agents, and learnings all live together. Everything here is designed to improve over time through use.

## Directory Structure

```
tc-agent/
├── CLAUDE.md          # You are here. Central instructions for all agent work.
├── .mcp.json          # Project-local MCP server configuration
├── skills/            # Reusable skill definitions (prompt markdown files)
├── agents/            # Agent definitions for multi-step workflows
├── scripts/           # Executable scripts (CLI, cron, webhooks)
├── logs/              # Execution logs and improvement proposals
└── changelog.md       # Running log of structural changes to this repo
```

## Conventions

### Skills (`skills/`)
A skill is a focused, reusable prompt that handles one type of task. Each skill is a markdown file with frontmatter defining its name, description, and any parameters. Skills are invoked by agents or directly in conversation.

See `skills/_template.md` for the format.

### Agents (`agents/`)
An agent is a multi-step workflow that composes skills and tools to accomplish a larger goal. Each agent is a markdown file describing its purpose, the steps it follows, and which skills/tools it uses.

See `agents/_template.md` for the format.

### Scripts (`scripts/`)
Executable scripts for CLI invocation, cron jobs, or webhook handlers. These are the runtime glue — they invoke Claude Code or agents programmatically.

### Logs (`logs/`)
Execution logs, error reports, and improvement proposals. When an agent encounters an issue or the user gives corrective feedback, a log entry should be written here. These logs are reviewed to propose improvements to skills and agents.

## Self-Improvement Protocol

This is the core loop that makes the system get better over time:

1. **Observe**: When a skill or agent produces a suboptimal result, or the user gives feedback, note it.
2. **Log**: Write a brief entry in `logs/` describing what happened, what went wrong (or right), and what should change. Use the format: `YYYY-MM-DD-<topic>.md`.
3. **Propose**: At the end of a session where issues were logged, propose specific edits to the relevant skill/agent files. Present these as diffs for the user to review.
4. **Apply**: Only apply changes after user approval. Never silently modify skill or agent definitions.

When proposing improvements, bias toward:
- Making instructions more specific (not more verbose)
- Adding guardrails for observed failure modes
- Removing steps that consistently don't help

## Tech Stack Preferences

These are defaults — not every project uses all of them:
- **CSS**: Vanilla CSS with Trey's variable system (no Tailwind, no CSS-in-JS)
- **Reactivity**: Solid.js
- **CMS**: Sanity
- **Backend/DB**: Supabase (self-hosted on homelab)
- **General**: Prefer simple, minimal tooling. Don't introduce frameworks or libraries without asking.

## MCP Servers

MCP servers are configured in `.mcp.json` at the repo root. This file is the source of truth for which external tools are available to agents in this workspace.

- Secrets must use environment variable references (`${VAR_NAME}`), never hardcoded values.
- When an MCP server is added or removed, update `.mcp.json`, `README.md`, and `changelog.md`.

### Currently configured:
- **figma-console** — Figma design read/write via the Figma Console MCP. Requires `FIGMA_ACCESS_TOKEN` env var.

## Rules

- Don't over-engineer. Start simple, add complexity only when needed.
- Don't create files that aren't needed yet. Directories can stay empty until there's a reason to populate them.
- When in doubt about a design decision, ask — don't guess.
- All structural changes to this repo (new directories, new conventions, changed formats) must be logged in `changelog.md`.
- Agents must never silently modify their own definitions. Always propose and get approval.
- When skills, agents, or scripts are added/removed/renamed, update `README.md` to reflect the current inventory.
