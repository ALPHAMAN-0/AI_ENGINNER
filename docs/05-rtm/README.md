# Requirements Traceability Matrix

This matrix traces each requirement of AI_ENGINNER to its design, its code and its test. Requirements come from `README.md` (feature list and setup text) and from behaviour that `index.html` and `.github/workflows/deploy.yml` clearly implement. A row marked "Inferred from code" has no written requirement in the repository. Traced against commit `1659128` on 2026-12-06. Rows FR-01 to FR-13 and NFR-01 to NFR-06 keep the IDs of the 2026-12-05 matrix. FR-14 and FR-15 were added from the code.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Show the roadmap as phases, groups and tasks from one data array | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-single-static-html-file.md) | `index.html` | None (no automated test) | Implemented |
| FR-02 | Tick a task as done and keep the check after reload | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0003](../04-adr/0003-browser-local-storage-for-progress.md) | `index.html` | None (no automated test) | Implemented |
| FR-03 | Show an overall progress ring and per-phase counts | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-04 | Search tasks, papers and resource labels | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-05 | Filter tasks by category chip | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-06 | Light and dark theme, remembered between visits | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-browser-local-storage-for-progress.md) | `index.html` | None (no automated test) | Implemented |
| FR-07 | Expand or collapse all phases, and remember which are open | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-08 | Export progress as a JSON file | `README.md` | [§6](../02-arc42/06-runtime-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-09 | Import progress JSON and keep only known task IDs | `README.md` | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-10 | Reset all progress after a confirmation | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-11 | Printable layout with all phases open | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-12 | Every task links to a free resource | `README.md` | [§11 R-05](../02-arc42/11-risks-and-technical-debt.md) | `index.html` | None (no automated test) | Partial |
| FR-13 | Resource links open in a new tab without access to the opener | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `index.html` | None (no automated test) | Implemented |
| FR-14 | Show a completion message when every task is ticked | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `index.html` | None (no automated test) | Implemented |
| FR-15 | Show an optional tag badge on a task (for example Project, Optional, Free) | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 Level 4](../03-c4-model/04-code.md) | `index.html` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Runs with no dependencies and no build step | `README.md` | [§2](../02-arc42/02-architecture-constraints.md), [ADR-0002](../04-adr/0002-single-static-html-file.md) | `index.html` | None (no automated test) | Implemented |
| NFR-02 | Progress data is kept in the browser and not sent anywhere | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [ADR-0003](../04-adr/0003-browser-local-storage-for-progress.md) | `index.html` | None (no automated test) | Implemented |
| NFR-03 | Layout adapts to small screens | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `index.html` | None (not rendered in a browser) | Unverified |
| NFR-04 | Visible keyboard focus and reduced-motion support | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `index.html` | None (no automated test) | Implemented |
| NFR-05 | The site is deployed on every push to `main` and can be deployed by hand | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-github-pages-deploy-from-actions.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| NFR-06 | Saved progress survives reordering of tasks | `README.md` | [§10](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-djb2-hash-task-ids.md) | `index.html` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 21 (15 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 19 / 1 / 0 / 1 / 0 |

## Gaps

- **No automated tests.** No requirement has a test. The repository has no test files or test runner.
- **FR-12, partial.** The README says every task links to a free resource. 64 of 139 tasks in `index.html` have no link.
- **NFR-03, unverified.** The small-screen CSS exists (media query at 640px), but nothing in the repository shows how it renders.
- **Documented feature missing from code:** none found. Each README feature has matching code.
