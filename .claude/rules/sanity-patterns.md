# Sanity CMS Patterns

When working with Sanity:

- Use GROQ for queries, not the GraphQL API, unless explicitly requested.
- Schema files should export a single schema definition per file.
- Use descriptive `name` and `title` fields on all schema types and fields.
- Prefer `slug` type with `source: 'title'` for URL-friendly identifiers.
- Use `reference` type for relationships between documents — don't duplicate data.
- Always include a `preview` configuration on document types for studio usability.

<!-- TODO: Trey — add your specific Sanity project structure, studio conventions, or custom input components. -->
