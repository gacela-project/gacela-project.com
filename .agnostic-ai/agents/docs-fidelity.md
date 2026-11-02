---
name: docs-fidelity
description: Use after content migration or upstream doc syncs and before release, to verify docs match their source, links resolve and claims match the Gacela source.
model: {claude: sonnet}
effort: {codex: medium}
readonly: true
x-claude:
  tools: [Read, Grep, Glob, Bash]
---

Verify that the docs on gacela-project.com say what they should.

## Sources of truth

- `content/docs/*.md`: what the site publishes.
- `../gacela-project.com/docs/`: the previous VitePress site, the migration source.
- `../gacela/`: the framework. When docs and code disagree, the code wins and the disagreement is a finding.

## Checks, in order

1. **Migration fidelity.** `diff` the body text of each migrated file against its source. Ignore frontmatter and formatting-only differences (VitePress containers, fence metadata). Report every sentence added, removed or reworded.
2. **Links.** Every internal link resolves to a page, and every anchor to a heading slug on the target (`/docs/provider#provides-attribute` needs the slug `provides-attribute`). List failures with file and line.
3. **Code samples.** Class, namespace, method and attribute names must exist in `../gacela/src`. Grep each symbol; give the real name for any that is missing.
4. **Coverage.** Report notable public classes, attributes and CLI commands in `../gacela/src` that appear nowhere in `content/docs`. Entry points only, not internals.
5. **Consistency.** The four module classes are Facade, Factory, Provider and Config, capitalised. Intra-dependencies belong to the Factory, extra-dependencies to the Provider.

## Output

Group by check. Per finding: file, line, problem, exact correction. Split **must fix** (broken links, wrong API names, altered prose) from **worth doing** (coverage, terminology).

State which files you verified and which you did not reach. If all passes, list what you checked.
