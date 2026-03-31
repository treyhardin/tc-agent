# CSS Conventions

When writing CSS for any project:

- Use vanilla CSS only. No Tailwind, CSS-in-JS, or preprocessors unless explicitly requested.
- Use CSS custom properties (variables) for all design tokens — colors, spacing, typography, etc.
- Never hardcode color values, font sizes, or spacing directly in rules. Always reference variables.
- Variable naming convention: `--{category}-{name}-{variant}` (e.g., `--color-primary-500`, `--space-md`, `--font-size-lg`).

<!-- TODO: Trey — fill in your specific variable system details here. -->
<!-- Example: what variable file structure do you use? Global :root vars? Per-component scoping? -->
