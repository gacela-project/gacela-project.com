---
name: conventions
description: TypeScript, CSS and prose conventions for every file
alwaysApply: true
---

- **TypeScript, ESM, `.ts` extensions in imports.** Node runs the source by stripping types, so no enums, parameter properties, namespaces or anything needing code generation. `erasableSyntaxOnly` enforces it.
- **Explicit `type` imports** (`verbatimModuleSyntax`).
- **No default exports** except in `src/templates`, where a file is one template.
- **Strict null handling.** `noUncheckedIndexedAccess` makes index access `T | undefined`; narrow it.
- **CSS:** `@layer reset, tokens, base, layout, components, utilities`. Colours, spacing, type sizes and radii come from `src/design/tokens.css`. A raw hex outside that file is a bug.
- **No em dashes in prose.** Use a comma, colon or full stop.
