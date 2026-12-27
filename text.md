### 1. Design system (`DESIGN.md`)

```text
Audit the entire frontend and create a DESIGN.md file in the project root that establishes a consistent design system based on the existing application.

Document colors, typography, spacing, sizing, layouts, borders, shadows, icons, animations, responsive behavior, light/dark mode, component styling, interaction states, and accessibility.

Identify inconsistencies and establish preferred patterns using the best existing implementations. Include reusable components, design tokens, reference files, and design practices to avoid.

Prioritize a clean, modern, minimal, professional interface with consistent visual hierarchy and efficient use of space.

Update AGENTS.md to require reading and following DESIGN.md before making frontend changes and maintaining it when design standards change.

Do not modify the frontend yet. Report existing inconsistencies and recommended improvements.
```

### 2. Compact sources dropdown

```text
Replace the existing large sources section beneath LLM responses with a compact Sources dropdown button positioned alongside the existing response action buttons (copy, regenerate, etc.), similar to ChatGPT.

- Display a small stacked favicon group and "Sources" label.
- Only display when sources exist.
- Clicking opens a compact floating popover listing sources with favicons, titles, and domains.
- Support scrolling for numerous sources, opening links in new tabs, and closing via outside click or Escape.
- Deduplicate sources while preserving citation references.
- Preserve inline citations and existing source functionality.
- Ensure the popover stays within the viewport and does not shift surrounding content.

Follow DESIGN.md, reuse existing components, and ensure consistent styling across themes and screen sizes. Implement and test end to end.
```
