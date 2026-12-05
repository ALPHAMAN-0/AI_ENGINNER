# 7. Deployment view

This section describes how the page is built (it is not), run locally and deployed. The diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build

Not applicable: there is no build step. `index.html` is the deliverable.

## Run locally

- Open the file: `open index.html` on macOS (`README.md`).
- Or serve it: `python3 -m http.server 8000`, then visit `http://localhost:8000` (`README.md`).
- The editor launch config runs `python3 -m http.server 4173` (`.claude/launch.json`).

## Hosting and deploy

```mermaid
flowchart LR
    Push["Push to main"] --> Run["deploy.yml run"]
    Manual["Manual run from Actions tab"] --> Run
    Run --> Artifact["Upload repo root as Pages artifact"]
    Artifact --> Site["GitHub Pages site"]
```

- Workflow: `.github/workflows/deploy.yml`, named "Deploy to GitHub Pages".
- Steps: checkout, configure Pages, upload the repository root as the Pages artifact, deploy the artifact (the `checkout@v4`, `configure-pages@v5`, `upload-pages-artifact@v3` and `deploy-pages@v4` actions).
- Permissions: `contents: read`, `pages: write`, `id-token: write`.
- Concurrency: one deploy at a time, and a running deploy is not cancelled (`concurrency.group: pages`).
- One-time setup: set Settings, Pages, Source to GitHub Actions (`README.md`).
- Live URL: `https://alphaman-0.github.io/AI_ENGINNER/` (`README.md`).
- Scope of the artifact: the whole repository root, including `docs/` and the root notes. See risk R-01 in [§11](11-risks-and-technical-debt.md).

## Environment variables

None. Neither `index.html` nor the workflow reads environment variables or secrets. The workflow uses only the token permissions it declares.

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None | Not applicable: the page has no configuration | Not applicable |

## Containers

Not applicable: no Dockerfile or compose file exists in the repository.

**Evidence:** `.github/workflows/deploy.yml`, `README.md`, `.claude/launch.json`, `index.html`
