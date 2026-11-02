---
name: content
description: Content files, navigation, internal links and doc versioning
globs: ["content/**", "site.config.ts"]
# Forge reads every file under content/ as a page, so Codex keeps this rule in
# the root AGENTS.md instead of a nested content/AGENTS.md.
x-codex:
  alwaysApply: true
---

- `content/docs/*.md`: documentation. Frontmatter: `title`, optional `description`, optional `order`.
- `content/pages/*.md`: standalone pages. Frontmatter adds `layout`.
- Navigation is declared in `site.config.ts`. A doc missing from nav is still built but `lint:links` reports it as orphaned.
- Internal links are absolute site paths without extension (`/docs/facade`).

### Doc versioning

`/docs` always describes the latest Gacela release. There is one living doc tree; do not version docs per release.

- Mark a feature tied to a release inline with `[since X.Y]`. It renders as a badge and stays out of heading ids and the search index.
- Behaviour changes between releases go in `content/docs/upgrading.md`.
- When a major ships, freeze the outgoing line once as a markdown snapshot under `content/docs/<line>/` (1.x is in `content/docs/1.x/`, taken from the last commit documenting 1.21.0) and register it in `site.config.ts` under `archives`. Archives render with the current pipeline plus a banner, a canonical link to the current equivalent and their own frozen sidebar. They are absent from search, the sitemap and the llms files.
- **Never edit a frozen snapshot.** A typo in `content/docs/1.x/` stays. The only allowed diffs are mechanical ones forced by generator changes, with a reason in the PR.
