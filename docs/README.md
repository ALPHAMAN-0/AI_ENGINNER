# AI_ENGINNER: documentation

AI_ENGINNER is an interactive checklist for a generative AI engineering learning path. The app is one static page, `index.html`, with no build step and no backend. It is published with GitHub Pages.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

Root notes of the repository. They were not written by this documentation, so they are kept as they are:

- [README.md](../README.md): usage, deploy and how to edit the checklist.
- [ARCHITECTURE.md](../ARCHITECTURE.md): short architecture note, component list and conventions.
- [CLAUDE.md](../CLAUDE.md): rules for coding agents.
- [Instruction.md](../Instruction.md): a prompt-style note on generating the architecture notes.
- [RoadmapData.md](../RoadmapData.md), [Renderer.md](../Renderer.md), [StateStore.md](../StateStore.md), [FilterSearch.md](../FilterSearch.md), [Toolbar.md](../Toolbar.md), [DeployWorkflow.md](../DeployWorkflow.md): component notes that link back to `ARCHITECTURE.md`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `1659128` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars |
