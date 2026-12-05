# 2. arc42: architecture of AI_ENGINNER

AI_ENGINNER is an interactive roadmap checklist for a generative AI engineering path. The whole system is one static web page, `index.html`, with inline CSS and JavaScript. It has no build step, no backend and no dependencies. Learner progress is kept in the browser's `localStorage`. A GitHub Actions workflow publishes the repository root to GitHub Pages on every push to `main`.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The learning path, its features, five quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | One file, no dependencies, no build, no backend; single-file rule and conventions |
| 3 | [Context and scope](03-context-and-scope.md) | The learner, the repository owner, GitHub Pages and the external resource links |
| 4 | [Solution strategy](04-solution-strategy.md) | The main technical choices and the ADR that records each |
| 5 | [Building block view](05-building-block-view.md) | The files, then the blocks inside `index.html` (data, renderer, state, filter, toolbar) |
| 6 | [Runtime view](06-runtime-view.md) | Ticking a task, searching and filtering, importing progress |
| 7 | [Deployment view](07-deployment-view.md) | No build, how to run locally, the Pages deploy and the configuration (none) |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, import validation, theming, accessibility, printing, security of rendered text |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The ADR index (ADR-0001 to ADR-0005) |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and five quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Public deploy of the whole repo, no tests, one large file, and other items |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read:

1. [§1 Introduction and goals](01-introduction-and-goals.md): what the page is for.
2. [§3 Context and scope](03-context-and-scope.md): who uses it and what it talks to.
3. [§4 Solution strategy](04-solution-strategy.md): why it is built this way.
4. [§5 Building block view](05-building-block-view.md): where each part lives in `index.html`.

The C4 diagrams are in [03-c4-model](../03-c4-model/README.md). The decision records are in [04-adr](../04-adr/README.md). The requirement list is in [05-rtm](../05-rtm/README.md).

**Evidence:** `README.md`, `index.html`, `.github/workflows/deploy.yml`, `CLAUDE.md`, `ARCHITECTURE.md`
