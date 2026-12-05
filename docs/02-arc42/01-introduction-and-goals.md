# 1. Introduction and goals

This section says what the roadmap page is for, which features it has and which quality goals shape it.

## Requirements overview

The page is an interactive checklist for a 12 to 24 month learning path toward a generative AI engineer role. The path is framed around frontier AI labs. It covers math, PyTorch, transformers and LLMs, diffusion, GPU systems, portfolio projects, core papers and career steps (`README.md`, `index.html`).

Key features (the full list with IDs is in the [RTM](../05-rtm/README.md)):

- Four phases, 14 portfolio projects and 30 core papers, as stated in the page header and counted from `DATA` in `index.html`.
- Tick a task when it is done. A progress ring and per-phase counts show progress ([FR-01](../05-rtm/README.md#functional-requirements) to FR-03).
- Search, and filter by category chips: Math, Coding, LLMs, Diffusion, Systems, Projects, Papers, Career and Research.
- Light and dark theme, remembered between visits. Print-friendly layout.
- Export and import of progress as JSON, and reset with confirmation (`index.html`).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability: zero setup. Open `index.html` in a browser; no install, no build | `README.md` ("just open it"). NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Privacy: progress stays in the browser and the page sends nothing to a server | `README.md`, `index.html`. NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability: content is easy to edit in the `DATA` array | `README.md` ("Editing the checklist"). Motivation (inferred from the README). NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Reliability: saved checks survive reordering of tasks | `index.html` (`hash()`), `README.md`. NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Accessibility: visible focus outlines and reduced-motion support | `index.html` CSS (`:focus-visible`, `prefers-reduced-motion`). NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Repository Owner (Maintainer) | Keeps the roadmap current, edits the task data and publishes the Pages site |
| Learner (End user) | Tracks progress and reaches the linked resources |
| Coding agent or contributor (Developer) | Needs the single-file rule, the data conventions and the deploy path explained in `CLAUDE.md` and `ARCHITECTURE.md` |

**Evidence:** `README.md`, `index.html`, `CLAUDE.md`, `ARCHITECTURE.md`
