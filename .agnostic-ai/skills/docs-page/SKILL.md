---
name: docs-page
description: Use when adding, renaming, moving or removing a documentation page, or reorganising docs navigation.
---

# Documentation pages

Docs live in `content/docs/*.md`. Navigation is declared in `site.config.ts`, not inferred; reading order is editorial.

## Add a page

1. Create `content/docs/<slug>.md`. The slug is lowercase, hyphenated, no dates or numbers.

   ```markdown
   ---
   title: Service Map
   description: One sentence under 160 characters; used as meta description and search summary.
   ---

   # Service Map

   Opening paragraph: what this is and when you need it, before any code.
   ```

   `title` feeds nav and `<title>`. Keep the H1 the same unless nav needs a shorter form.
2. Add it to the right group in `site.config.ts`, where a newcomer would meet it, not alphabetically.
3. Link to it from the pages that raise the question it answers.

## Conventions

- Internal links are absolute paths without extension: `/docs/factory`, `/docs/provider#provides-attribute`. Never relative, never `.md`.
- Code fences carry a language and optionally a label: ` ```php [src/Module/Facade.php] `.
- Callouts: `::: tip`, `info`, `warning` or `danger`, closed with `:::`.
- Tabs: wrap one fence per tab in `::: code-group`.
- Every code sample is real: its classes, methods and attributes exist in `../gacela/src`. Grep first.
- Short sentences, second person, present tense. No em dashes.

## Rename or remove

URLs are public API.

1. Add the old path to `redirects` in `site.config.ts`.
2. Update the nav entry.
3. Grep `content/` for the old path and fix every reference, anchors included.
4. Run `npm run lint:links` (fails on dead links, reports built pages missing from nav).

## Anchors

Slugs come from heading text, so editing a heading breaks links to it. Grep `content/` for the old anchor, fix it, and let `lint:links` confirm.

## Done

Run `npm run check`, then read the rendered page in a browser.
