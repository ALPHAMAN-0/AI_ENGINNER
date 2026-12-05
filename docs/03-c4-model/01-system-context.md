# C4 Level 1: System Context, AI Engineer Roadmap

This diagram shows the roadmap as one box, the people who use it and the external systems it depends on. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Ticks tasks and follows the resource links"])
    owner(["<b>Repository Owner</b><br/>[Person]<br/>Edits the task data and publishes the page"])
    roadmap["<b>AI Engineer Roadmap</b><br/>[Software System]<br/>Interactive checklist for a generative AI engineering path"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Hosts the static site over HTTPS"]
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Runs the deploy workflow"]
    resources["<b>External Learning Resources</b><br/>[External System]<br/>Courses, papers, books and code sites"]

    learner -->|"Ticks tasks and reads the roadmap using<br/>[HTTPS]"| roadmap
    owner -->|"Edits tasks and pushes to main using<br/>[git]"| actions
    actions -->|"Publishes the site using<br/>[GitHub Pages API]"| pages
    pages -->|"Serves index.html using<br/>[HTTPS]"| learner
    learner -->|"Opens resource links in a new tab using<br/>[HTTPS]"| resources

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,owner c4person
    class roadmap c4system
    class pages,actions,resources c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person (End user) | Web browser | Follows the roadmap and ticks tasks it completes |
| Repository Owner | Person (Maintainer) | git | Keeps the task list current and pushes changes to `main` |
| AI Engineer Roadmap | Software system | HTML, CSS, vanilla JavaScript | Shows the checklist, saves progress in the browser |
| GitHub Pages | External system | GitHub Pages | Serves `index.html` to learners |
| GitHub Actions | External system | GitHub Actions | Runs the deploy workflow on push to `main` and on manual start |
| External Learning Resources | External system | Third-party websites | Courses, papers, books and code linked from each task |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | AI Engineer Roadmap | Ticks tasks and reads the roadmap | HTTPS |
| Repository Owner | GitHub Actions | Pushes to `main` (or starts the workflow by hand) | git |
| GitHub Actions | GitHub Pages | Publishes the repository root | GitHub Pages API |
| GitHub Pages | Learner | Serves `index.html` | HTTPS |
| Learner | External Learning Resources | Opens a resource link in a new tab | HTTPS |

The roadmap makes no API calls. Progress never leaves the browser (see [ADR-0003](../04-adr/0003-browser-local-storage-for-progress.md)).

**Evidence:** `index.html` (task `links`, `localStorage` calls), `.github/workflows/deploy.yml`, `README.md`
