# Architecture Decision Records

This folder records the significant technical decisions of AI_ENGINNER in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-single-static-html-file.md) | Ship the app as one static HTML file with no build step | accepted | 2026-07-08 |
| [0003](0003-browser-local-storage-for-progress.md) | Keep learner progress in browser localStorage | accepted | 2026-07-08 |
| [0004](0004-github-pages-deploy-from-actions.md) | Publish the site with GitHub Pages from a GitHub Actions workflow | accepted | 2026-07-08 |
| [0005](0005-djb2-hash-task-ids.md) | Derive task IDs from a djb2 hash of the task text | accepted | 2026-07-08 |

Dates for ADR-0002 to ADR-0005 are the first git commit that contains `index.html` and the deploy workflow (`3b645a6`). The original decision dates are not recorded.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and put it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
