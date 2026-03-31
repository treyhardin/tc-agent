# Solid.js Patterns

When writing Solid.js code:

- Use Solid.js signals and stores for reactivity — not React patterns.
- Use `createSignal` for simple state, `createStore` for nested/complex state.
- Use `createEffect` for side effects, `createMemo` for derived values.
- Components are plain functions that run once (not on every render like React). Never write code that assumes re-execution of the component body.
- Use `<Show>`, `<For>`, `<Switch>`/`<Match>` for conditional and list rendering — not ternaries or `.map()`.
- Use `onMount` / `onCleanup` for lifecycle, not `useEffect` equivalents.
- Do not import or reference React, useState, useEffect, or any React API.

<!-- TODO: Trey — add any project-specific patterns, preferred libraries (e.g., solid-router, solid-start), or conventions. -->
