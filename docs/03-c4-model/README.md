# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels: from the whole system down to its code. These pages are the single source of the diagrams. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The roadmap as one box, its people and the external systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The deployable or runnable parts (the page, browser storage, the deploy workflow) and how they talk | Technical people |
| 3 | [03-component.md](03-component.md) | The main parts inside the roadmap page (data, renderer, state store, filter, toolbar) | Developers |
| 4 | [04-code.md](04-code.md) | The data shapes in the page script and the saved state | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the containers run: the Actions runner, GitHub Pages and the learner's browser | Developers, maintainers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Notation: every element has a name, a type in brackets and, for containers and components, a technology. Every arrow has a label that says what it does and over which protocol.

## Names used on every page

| Name | Level | Type |
|------|-------|------|
| Learner | 1 | Person (End user) |
| Repository Owner | 1 | Person (Maintainer) |
| AI Engineer Roadmap | 1 | Software system |
| Roadmap Page | 2 | Container (HTML, CSS, vanilla JavaScript) |
| Browser Local Storage | 2 | Data store (Web Storage) |
| Deploy Workflow | 2 | Container (GitHub Actions workflow) |
| GitHub Pages, GitHub Actions, External Learning Resources | 1 and 2 | External systems |
| Roadmap Data, Renderer, State Store, Filter and Search, Toolbar | 3 | Components inside Roadmap Page |
