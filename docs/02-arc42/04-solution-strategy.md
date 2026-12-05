# 4. Solution strategy

This section maps the goals in [§1](01-introduction-and-goals.md) to the main technical choices. Each choice links to the decision record that explains it.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Zero setup (usability) | One `index.html` with inline CSS and JavaScript; no framework, no bundler | [ADR-0002](../04-adr/0002-single-static-html-file.md) |
| Privacy (no server) | Progress in browser `localStorage` under `genai-roadmap-*` keys; export and import as files | [ADR-0003](../04-adr/0003-browser-local-storage-for-progress.md) |
| Public URL without a server | GitHub Pages, deployed by a GitHub Actions workflow on push to `main` | [ADR-0004](../04-adr/0004-github-pages-deploy-from-actions.md) |
| Saved checks survive reordering (reliability) | Task IDs are a djb2 hash of the task text | [ADR-0005](../04-adr/0005-djb2-hash-task-ids.md) |
| Easy content edits (maintainability) | Roadmap content is a JavaScript data array (`CATS`, `DATA`) and the markup is generated from it. Small layout choice (inferred), not recorded as an ADR | `index.html`, `README.md` |
| Decisions stay with the code | Decisions are recorded as MADR records in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |

**Decomposition:** one client-side container (the page) and one data store (the browser). There is no client-server split. The decomposition is described in [§5](05-building-block-view.md).

**Deployment approach:** the repository root is the artifact. No build runs, so the file the owner edits is the file that is published.

Constraints that limit these choices are in [§2](02-architecture-constraints.md).

**Evidence:** `index.html`, `README.md`, `.github/workflows/deploy.yml`, `CLAUDE.md`
