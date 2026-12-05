# C4 Level 2: Container, AI Engineer Roadmap

This diagram zooms into the roadmap box. It shows the three containers in the repository and how they talk. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    owner(["<b>Repository Owner</b><br/>[Person]"])
    subgraph boundary ["AI Engineer Roadmap [Software System]"]
        page["<b>Roadmap Page</b><br/>[Container: HTML, CSS, vanilla JavaScript]<br/>Renders the checklist, filters it and tracks progress"]
        storage[("<b>Browser Local Storage</b><br/>[Container: Web Storage]<br/>Ticked tasks, theme and open sections")]
        deploy["<b>Deploy Workflow</b><br/>[Container: GitHub Actions workflow]<br/>Uploads the repository root as the Pages artifact"]
    end
    pages["<b>GitHub Pages</b><br/>[External System]"]
    actions["<b>GitHub Actions</b><br/>[External System]"]
    resources["<b>External Learning Resources</b><br/>[External System]"]

    learner -->|"Ticks tasks and reads the page using<br/>[HTTPS]"| page
    page -->|"Reads and writes progress using<br/>[Web Storage API]"| storage
    page -->|"Opens resource links using<br/>[HTTPS]"| resources
    owner -->|"Pushes to main using<br/>[git]"| deploy
    deploy -->|"Runs on<br/>[GitHub Actions]"| actions
    deploy -->|"Uploads the artifact using<br/>[upload-pages-artifact]"| pages
    pages -->|"Serves index.html using<br/>[HTTPS]"| learner

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,owner c4person
    class page,deploy c4container
    class storage c4container
    class pages,actions,resources c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Roadmap Page | Container | HTML5, inline CSS3, ES6+ JavaScript | The whole app: markup, styles, data and logic in one file | `index.html` |
| Browser Local Storage | Data store | Web Storage (`localStorage`) | Keeps the progress map, the theme and the open sections on the device | Not in the repo (browser) |
| Deploy Workflow | Container | GitHub Actions (YAML) | Publishes the repository root to GitHub Pages on push to `main` or by hand | `.github/workflows/deploy.yml` |
| GitHub Pages | External system | GitHub Pages | Hosts the published site | Not in the repo |
| GitHub Actions | External system | GitHub Actions, `ubuntu-latest` | Runs the workflow | Not in the repo |
| External Learning Resources | External system | Third-party websites | Target of the task links | `index.html` (`DATA` links) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Roadmap Page | Ticks tasks, searches, filters, exports and imports | HTTPS (browser) |
| Roadmap Page | Browser Local Storage | Saves and loads progress, theme and open sections | Web Storage API |
| Roadmap Page | External Learning Resources | Opens links with `target="_blank"` and `rel="noopener"` | HTTPS |
| Repository Owner | Deploy Workflow | Pushes to `main`, or starts the run from the Actions tab | git |
| Deploy Workflow | GitHub Actions | Runs the `deploy` job | GitHub Actions |
| Deploy Workflow | GitHub Pages | Uploads the repository root as the Pages artifact, then deploys it | `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4` |
| GitHub Pages | Learner | Serves the page | HTTPS |

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `README.md`, `ARCHITECTURE.md`
