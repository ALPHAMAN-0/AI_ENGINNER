# C4 Level 3: Component, Roadmap Page

This diagram zooms into the Roadmap Page container. The page is one file, so its components are sections of one `<script>` block and one `<style>` block. Developers use this page to find where to change behaviour.

## Roadmap Page

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    storage[("<b>Browser Local Storage</b><br/>[Container: Web Storage]")]
    subgraph page ["Roadmap Page [Container: HTML, CSS, vanilla JavaScript]"]
        data["<b>Roadmap Data</b><br/>[Component: JavaScript object literals]<br/>CATS categories and DATA phases, groups and tasks"]
        renderer["<b>Renderer</b><br/>[Component: DOM building]<br/>Builds the phases and rows, wires the checkboxes and updates the progress ring"]
        state["<b>State Store</b><br/>[Component: localStorage wrapper]<br/>Loads and saves checks, keyed by hash of task text"]
        filter["<b>Filter and Search</b><br/>[Component: DOM filtering]<br/>Matches search text and category chips, hides rows"]
        toolbar["<b>Toolbar</b><br/>[Component: event handlers]<br/>Theme, expand all, export, import and reset"]
    end

    data -->|"Supplies phases, groups and tasks to"| renderer
    renderer -->|"Loads checks from and saves each change through"| state
    renderer -->|"Hands the rows to"| filter
    filter -->|"Shows or hides rows in"| renderer
    toolbar -->|"Clears, exports and imports checks through"| state
    toolbar -->|"Expands sections and refreshes checkboxes in"| renderer
    state -->|"Reads and writes using<br/>[Web Storage API]"| storage
    learner -->|"Types a search or picks a category chip in"| filter

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class learner c4person
    class storage c4container
    class data,renderer,state,filter,toolbar c4component
    style page fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Roadmap Data | Component | JavaScript arrays and objects | `CATS` (filter categories) and `DATA` (phases, groups, tasks with `t`, `cat`, `tag`, `links`) | `index.html` (`const CATS`, `const DATA`) |
| Renderer | Component | DOM API | Builds each phase as a `details` element, each task as a `label` row, and the progress ring and per-phase counts (`refreshProgress()`) | `index.html` (render loop, `refreshProgress()`) |
| State Store | Component | `localStorage` | `load()` and `save()` for the progress map, `hash()` for task IDs, the storage keys | `index.html` (`STORE_KEY`, `THEME_KEY`, `OPEN_KEY`, `hash()`, `load()`, `save()`) |
| Filter and Search | Component | DOM API | `applyFilter()`: search box and category chips, restores the open state when the filter clears | `index.html` (`applyFilter()`, `#search`, `.chip`) |
| Toolbar | Component | DOM event listeners | Theme toggle (`setTheme()`), expand all, export, import (`FileReader`), reset with confirmation | `index.html` (toolbar listeners) |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Roadmap Data | Renderer | Supplies phases, groups and tasks | JavaScript |
| Renderer | State Store | Reads checks on load, saves each change | JavaScript function calls |
| Renderer | Filter and Search | Provides the rows, which carry `data-cat` and `data-text` | DOM |
| Filter and Search | Renderer | Hides rows, groups and empty phases; opens phases while a filter is active | DOM classes and `details.open` |
| Toolbar | State Store | Clears, exports and imports checks | JavaScript function calls |
| Toolbar | Renderer | Expands sections and refreshes checkboxes after import or reset | DOM |
| State Store | Browser Local Storage | Reads and writes JSON under three keys | Web Storage API |
| Learner | Filter and Search | Types a search or picks a category chip | DOM events |

## Deploy Workflow

No component diagram for Deploy Workflow: it is one job (`deploy`) with four steps (checkout, configure Pages, upload artifact, deploy). The steps are listed in [C4 Level 2](02-container.md).

**Evidence:** `index.html` (script block, `<style>` block), `ARCHITECTURE.md`, `Renderer.md`, `StateStore.md`, `FilterSearch.md`, `Toolbar.md`, `RoadmapData.md`
