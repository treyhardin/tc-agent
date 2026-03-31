# General Rules

These apply across all skills, agents, and conversations in this workspace.

## Composition
- Skills, agents, and prompts use **kebab-case** file names (e.g., `css-component.md`, `deploy-homelab.md`).
- Reference other files by their file name (without extension) in frontmatter fields like `skills_used` or `prompts_used`.
- When an agent uses a skill, read the skill file and follow its instructions — don't paraphrase or abbreviate them.
- When a skill or prompt fragment is referenced, include it by reading the file at runtime. Don't copy-paste content between files.

## Naming
- Skill names describe the **action**: `generate-component`, `query-sanity`, `lint-css`.
- Agent names describe the **goal**: `build-page`, `deploy-service`, `audit-codebase`.
- Prompt fragment names describe the **context**: `css-variables`, `solid-component-scaffold`, `sanity-schema`.

## Quality
- Every skill and agent must have an **Improvement Notes** section tracking observed issues and fixes.
- When you notice a pattern of similar feedback across multiple sessions, propose consolidating it into a new rule in `.claude/rules/`.
