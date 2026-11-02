---
name: design-system
description: How to add a component to Facet and check both themes
globs: ["src/design/**", "src/templates/**"]
---

Facet is documented at `/design-system` in the running site, generated from the same tokens. To add a component:

1. Add new tokens to `src/design/tokens.css`.
2. Add the CSS to `src/design/components/`.
3. Add it to the design system page.

Dark mode is a token swap, never a separate stylesheet. Check both themes before shipping any visual change.
