---
name: non-negotiables
description: The five rules no change may break
alwaysApply: true
---

1. **Two runtime dependencies:** `markdown-it` and `shiki`. A third needs a written justification in the PR of what could not be written in under ~200 lines. No CSS framework, client framework or bundler.
2. **The site works without JavaScript.** Every page renders, every link navigates, all content reads with scripts off. JavaScript only enhances: search, theme toggle, mobile nav, TOC highlighting, copy buttons.
3. **Docs content is stable.** `content/docs/*.md` mirrors upstream Gacela documentation. Do not reword, restructure or improve its prose unless asked. Presentation may change; text may not.
4. **Tests first for generator logic.** Anything in `src/forge` that transforms data (parsing, slugging, nav building, indexing, link resolving) gets a Vitest test before the implementation.
5. **No dead links.** `npm run lint:links` passes; `npm run check` includes it.
