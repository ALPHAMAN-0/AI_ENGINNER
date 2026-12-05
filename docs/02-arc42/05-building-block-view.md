# 5. Building block view

This section shows the parts of the repository (level 1) and the parts inside `index.html` (level 2). The C4 diagrams with the same names are in [C4 Level 2](../03-c4-model/02-container.md) and [C4 Level 3](../03-c4-model/03-component.md).

## Level 1: whitebox of the repository

The repository holds one page, the deploy workflow and the notes. The C4 view is [Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Roadmap Page | Markup, CSS, data and JavaScript for the checklist | `index.html` |
| Deploy Workflow | Publishes the repository root to GitHub Pages | `.github/workflows/deploy.yml` |
| Local launch config | Starts a local static server on port 4173 | `.claude/launch.json` |
| Root notes | Usage, architecture, agent rules and component notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md`, `RoadmapData.md`, `Renderer.md`, `StateStore.md`, `FilterSearch.md`, `Toolbar.md`, `DeployWorkflow.md` |
| Project docs | This documentation | `docs/` |

## Level 2: components inside index.html

The C4 view is [Level 3](../03-c4-model/03-component.md#roadmap-page).

```mermaid
flowchart TD
    Data["Roadmap Data<br/>CATS and DATA"] --> Render["Renderer<br/>builds phases and rows"]
    Render --> State["State Store<br/>load, save, hash"]
    Render --> Filter["Filter and Search<br/>applyFilter"]
    Toolbar["Toolbar<br/>buttons and theme"] --> State
    Toolbar --> Render
    Render --> Progress["refreshProgress<br/>ring and counts"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Roadmap Data | `CATS` categories and `DATA` phases, groups and tasks | `index.html` (script, data block) |
| Renderer | Builds phases, groups and item rows from `DATA`. Wires the checkboxes | `index.html` (render loop) |
| Progress | `refreshProgress()` updates the ring, totals and per-phase bars | `index.html` |
| State Store | `load()`, `save()`, `hash()` and the `genai-roadmap-` storage keys | `index.html` |
| Filter and Search | `applyFilter()`, search box, category chips | `index.html` |
| Toolbar | Theme, expand all, export, import, reset | `index.html` |
| Theme | CSS custom properties and `setTheme()` | `index.html` (style and script) |
| Deploy | Checkout, Pages setup, artifact upload and deploy steps | `.github/workflows/deploy.yml` |

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `.claude/launch.json`, `ARCHITECTURE.md`
