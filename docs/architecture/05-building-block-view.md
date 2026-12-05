# 5. Building block view

## Level 1: files

```mermaid
flowchart TD
    Index["index.html single page app"] --> Browser["Browser"]
    Deploy["deploy.yml workflow"] -->|publishes repo root| Index
    Readme["README.md and root notes"] -.->|describe| Index
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Web page | Markup, CSS and JavaScript for the checklist | `index.html` |
| Deploy workflow | Publishes the repo root to GitHub Pages | `.github/workflows/deploy.yml` |
| Local launch config | Starts a local static server on port 4173 | `.claude/launch.json` |
| Notes | Usage, architecture and agent notes | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |

## Level 2: blocks inside index.html

```mermaid
flowchart TD
    Data["DATA and CATS content"] --> Render["Renderer build loop"]
    Render --> State["State store load save hash"]
    Render --> Filter["Filter and search applyFilter"]
    Toolbar["Toolbar buttons"] --> State
    Toolbar --> Render
    Toolbar --> Theme["Theme setTheme"]
    Render --> Progress["refreshProgress ring and counts"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Content data | `CATS` categories and `DATA` phases, groups and items | `index.html` (script, data block) |
| Renderer | Builds phases, groups and item rows from `DATA`. Wires the checkboxes | `index.html` (render loop) |
| Progress | `refreshProgress()` updates the ring, totals and per-phase bars | `index.html` |
| State store | `load()`, `save()`, `hash()` and the `genai-roadmap-` storage keys | `index.html` |
| Filter and search | `applyFilter()`, search box, category chips | `index.html` |
| Toolbar | Theme, expand all, export, import, reset | `index.html` |
| Theme | CSS custom properties and `setTheme()` | `index.html` (style and script) |
| Deploy | Pages build and deploy steps | `.github/workflows/deploy.yml` |
