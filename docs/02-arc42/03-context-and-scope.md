# 3. Context and scope

This section says who uses the roadmap, what it exchanges with them and where its scope ends. The diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Actor | What it sends to the system | What it gets back |
|-------|-----------------------------|-------------------|
| Learner (End user) | Ticked tasks, search text, category choices, theme choice, imported progress files | The checklist, progress ring, counts, saved progress, exported progress file |
| Repository Owner (Maintainer) | Edits to the task data in `index.html`, pushes to `main` | A published site on GitHub Pages after the deploy workflow runs |

## Technical context

The page makes no API calls. Its only outbound traffic is the links in the task data, such as course sites, arXiv, YouTube and Coursera. Each link opens in a new tab (`index.html`).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser (learner) | HTTPS, HTML | GitHub Pages or a local file |
| Browser Local Storage | Web Storage API, JSON text under three keys | On the device only |
| Export and import | JSON file (`genai-roadmap-progress.json`) | File download and file picker |
| GitHub Pages deploy | GitHub Pages API through `actions/upload-pages-artifact` and `actions/deploy-pages` | GitHub Actions |
| External learning resources | HTTPS, outbound links only | New browser tab |

## Scope

**Inside the system:** the single page (markup, styles, task data, logic), its saved progress, and the deploy workflow that publishes it.

**Outside the system:** the external learning resources (their availability is not controlled here, see risk R-06), GitHub Pages and GitHub Actions as hosting platforms, and the learner's browser and device.

**Not in scope:** accounts, sync between devices, a server API, analytics and any measurement of learner activity.

**Evidence:** `index.html`, `README.md`, `.github/workflows/deploy.yml`
