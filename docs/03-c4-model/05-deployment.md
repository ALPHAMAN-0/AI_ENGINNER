# C4 Deployment view, GitHub Actions to GitHub Pages to the learner's browser

This supplementary diagram shows where the containers run. The only deployed artifact is the repository root, which GitHub Pages serves. The page then runs in the learner's browser, where progress is stored. It is for developers and maintainers.

```mermaid
flowchart TB
    subgraph runner ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        deployI["<b>Deploy Workflow</b><br/>[Container: GitHub Actions job deploy]<br/>checkout, configure, upload, deploy"]
    end
    subgraph gh ["GitHub Pages [Deployment node: static hosting]"]
        pageI["<b>Roadmap Page</b><br/>[Container: index.html artifact]"]
    end
    subgraph browser ["Learner's browser [Deployment node: web browser]"]
        pageB["<b>Roadmap Page</b><br/>[Container: index.html, running]"]
        storageB[("<b>Browser Local Storage</b><br/>[Container: Web Storage]")]
    end

    deployI -->|"Uploads the repository root using<br/>[HTTPS, Pages API]"| pageI
    pageI -->|"Served to the browser using<br/>[HTTPS]"| pageB
    pageB -->|"Reads and writes progress using<br/>[Web Storage API]"| storageB

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class deployI,pageI,pageB c4container
    class storageB c4container
    style runner fill:none,stroke:#444444
    style gh fill:none,stroke:#444444
    style browser fill:none,stroke:#444444
```

## Elements

| Element | Deployment node | Notes |
|---------|-----------------|-------|
| Deploy Workflow | GitHub Actions runner (`ubuntu-latest`) | Triggered by push to `main` or by `workflow_dispatch`. One run at a time (`concurrency: pages`) |
| Roadmap Page (artifact) | GitHub Pages | The whole repository root is uploaded (`path: "."`), so `index.html` is served at the Pages URL |
| Roadmap Page (running) | Learner's browser | Opened from the Pages URL, or from disk with `open index.html` |
| Browser Local Storage | Learner's browser | Per origin and per device. Not shared between devices |

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Production | `https://alphaman-0.github.io/AI_ENGINNER/` (GitHub Pages) | `README.md` |
| Local | `open index.html`, or `python3 -m http.server 8000`; the editor launch config uses port 4173 | `README.md`, `.claude/launch.json` |

Other environments (staging, preview) are not visible in the repository.

**Evidence:** `.github/workflows/deploy.yml`, `README.md`, `.claude/launch.json`
