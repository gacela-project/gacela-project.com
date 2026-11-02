---
name: architecture
description: Forge module boundaries and how modules may depend on each other
globs: ["src/forge/**", "tests/**"]
---

Small modules, one public entry point each, private internals.

```
src/forge/
  cli/        entry points; only place that touches process.argv or exits
  content/    filesystem -> Page objects (frontmatter, body, route)
  markdown/   Page body -> HTML (markdown-it pipeline and plugins)
  nav/        site.config.ts + Pages -> navigation tree, prev/next, breadcrumbs
  render/     Page + nav -> full HTML document (templates in src/templates)
  search/     Pages -> search index JSON
  assets/     copy and content-hash CSS/JS/static files
  pipeline.ts orchestration; only module that knows all the others
```

- Export through `index.ts`: import `../nav/index.ts`, never `../nav/internal/tree.ts`.
- Read the filesystem only in `content/` and `assets/`.
- `pipeline.ts` composes and holds no transformation logic.
- Functions are pure by default; I/O comes in as an argument.
