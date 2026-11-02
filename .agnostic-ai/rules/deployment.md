---
name: deployment
description: main deploys to production through Netlify with no staging
alwaysApply: true
---

`main` is production. Netlify builds it from `netlify.toml` (`npm run build`, publish `dist/`) to gacela-project.com. The repo has no GitHub Pages site. A failed Netlify build keeps serving the last good deploy, so it shows up as a site that stopped updating, not as an error. There is no staging: merge nothing that has not passed `npm run check` locally.
