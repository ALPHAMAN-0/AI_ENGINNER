# Requirements traceability matrix

## Sources and status legend

Requirements come from `README.md` (features and setup text) and from behaviour read in `index.html` and `.github/workflows/deploy.yml`. A row marked "Inferred from code" has no written requirement in the repo.

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says (read from source) |
| Partial | Some of the requirement is in the code |
| Not implemented | Described in the docs but missing in the code |
| Unverified | Cannot tell from static reading (for example, layout in a real browser) |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show the roadmap as phases, groups and tasks from one data array | `README.md` | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-single-static-html-file.md) | `index.html` | None (no automated test) | Implemented |
| FR-02 | Tick a task as done and keep the check after reload | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-browser-local-storage-for-progress.md) | `index.html` | None (no automated test) | Implemented |
| FR-03 | Show an overall progress ring and per-phase counts | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-04 | Search tasks, papers and resource labels | `README.md` | [§5](../architecture/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-05 | Filter tasks by category chip | `README.md` | [§5](../architecture/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-06 | Light and dark theme, remembered between visits | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-browser-local-storage-for-progress.md) | `index.html` | None (no automated test) | Implemented |
| FR-07 | Expand or collapse all phases, and remember which are open | Inferred from code | [§6](../architecture/06-runtime-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-08 | Export progress as a JSON file | `README.md` | [§6](../architecture/06-runtime-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-09 | Import progress JSON and keep only known task IDs | `README.md` | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-10 | Reset all progress after a confirmation | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-11 | Printable layout with all phases open | `README.md` | [§8](../architecture/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-12 | Every task links to a free resource | `README.md` | [§11 R-05](../architecture/11-risks-and-technical-debt.md) | `index.html` | None (no automated test) | Partial |
| FR-13 | Resource links open in a new tab without access to the opener | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Runs with no dependencies and no build step | `README.md` | [§2](../architecture/02-architecture-constraints.md), [ADR-0002](../adr/0002-single-static-html-file.md) | `index.html` | None (no automated test) | Implemented |
| NFR-02 | Progress data is kept in the browser and not sent anywhere | `README.md` | [§3](../architecture/03-context-and-scope.md), [ADR-0003](../adr/0003-browser-local-storage-for-progress.md) | `index.html` | None (no automated test) | Implemented |
| NFR-03 | Layout adapts to small screens | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `index.html` | None (not rendered in a browser) | Unverified |
| NFR-04 | Visible keyboard focus and reduced-motion support | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `index.html` | None (no automated test) | Implemented |
| NFR-05 | The site is deployed on every push to `main` and can be deployed by hand | `README.md` | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-github-pages-deploy-from-actions.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| NFR-06 | Saved progress survives reordering of tasks | `README.md` | [§10](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-djb2-hash-task-ids.md) | `index.html` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 19 in total (13 functional, 6 non-functional).
- With automated tests: 0 of 19.
- Partial: 1 (FR-12). Not implemented: 0. Unverified: 1 (NFR-03).

## Gaps

- **No automated tests.** No requirement has a test. The repo has no test files or test runner.
- **FR-12, partial.** The README says every task links to a free resource. Many tasks in `index.html` have no link.
- **NFR-03, unverified.** The small-screen CSS exists, but nothing here shows how it renders.
- **Documented feature missing from code:** none found. Each README feature has matching code.
