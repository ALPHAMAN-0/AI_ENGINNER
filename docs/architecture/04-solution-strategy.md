# 4. Solution strategy

| Choice | Why (source) | Decision record |
|--------|--------------|-----------------|
| Single static HTML file with inline CSS and JS | No setup, easy to open or host (`README.md`) | [ADR-0002](../adr/0002-single-static-html-file.md) |
| Progress in browser localStorage | No account and no server (`README.md`) | [ADR-0003](../adr/0003-browser-local-storage-for-progress.md) |
| Publish with GitHub Pages from a GitHub Actions workflow | Hosting is free, and the deploy runs on push (`.github/workflows/deploy.yml`) | [ADR-0004](../adr/0004-github-pages-deploy-from-actions.md) |
| Task IDs hashed from task text | Saved checks survive reordering (`index.html`, `hash()`) | [ADR-0005](../adr/0005-djb2-hash-task-ids.md) |
| Content as a JavaScript data array | Roadmap edits do not touch markup (`README.md`) | Not recorded as an ADR. Small layout choice (inferred). |
| Record decisions as ADRs | Keeps the reasons next to the code | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

Quality goals that drive these choices are in [section 1](01-introduction-and-goals.md). Constraints are in [section 2](02-architecture-constraints.md).
