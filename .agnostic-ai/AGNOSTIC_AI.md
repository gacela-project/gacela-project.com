# gacela-project.com

Website for Gacela, a PHP framework for modular applications. A static site built by Forge (`src/forge`, the generator) and styled by Facet (`src/design`, the design system), both in this repo. Documentation accuracy outranks visual ambition; visual quality outranks feature count.

## Commands

```bash
npm run dev         # dev server, live reload, http://localhost:4321
npm run build       # production build into dist/
npm run preview     # serve dist/ as in production
npm test            # vitest, watch mode
npm run typecheck   # tsc --noEmit
npm run lint:links  # validate internal links and anchors in dist/
npm run check       # typecheck + tests + build + link check; mirrors CI
```

Run `npm run check` before declaring work finished. A passing build alone is not enough.

## Where these rules live

`CLAUDE.md`, `AGENTS.md`, `.claude/`, `.codex/` and `.agents/` are generated from `.agnostic-ai/` by `agnostic-ai sync` and not committed. Edit `.agnostic-ai/`, then sync. Paths in specs are relative to the repository root.
