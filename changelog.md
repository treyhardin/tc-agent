# Changelog

Structural changes to the tc-agent repo.

## 2026-03-30 — Initial Setup

- Created directory structure: `skills/`, `agents/`, `scripts/`, `logs/`
- Added `CLAUDE.md` with conventions, self-improvement protocol, and tech stack preferences
- Added `skills/_template.md` and `agents/_template.md` as starter formats
- Created this changelog
- Added `.mcp.json` with project-local MCP server config (figma-console)
- Added MCP tracking conventions to `CLAUDE.md` and `README.md`

## 2026-03-30 — Repo Improvements

- Added `.claude/rules/` with domain-specific instruction files: `general.md`, `css-conventions.md`, `solidjs-patterns.md`, `sanity-patterns.md`
- Added `contexts/` directory with `_template.md` for external project context
- Added `prompts/` directory with `_template.md` for reusable prompt fragments
- Added `.gitignore` for secrets, OS files, and archived logs
- Added Improvement Notes section and `prompts_used` field to `skills/_template.md`
- Added `prompts_used` field to `agents/_template.md`
- Added naming and composition conventions to `CLAUDE.md`
- Added log rotation convention (90-day active, then archive by quarter)
- Updated `CLAUDE.md` directory structure and all section references
- Updated `README.md` with new directory and rules inventory
