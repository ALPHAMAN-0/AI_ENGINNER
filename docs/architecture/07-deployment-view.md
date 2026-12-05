# 7. Deployment view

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
- Steps: checkout, configure Pages, upload the repo root as the Pages artifact, deploy the artifact (the checkout v4, configure-pages v5, upload-pages-artifact v3 and deploy-pages v4 actions).
- Concurrency: one deploy at a time, and a running deploy is not cancelled.
- One-time setup: set Settings, Pages, Source to GitHub Actions (`README.md`).
- Live URL: `https://alphaman-0.github.io/AI_ENGINNER/` (`README.md`).

## Environment variables

None. Neither `index.html` nor the workflow reads environment variables or secrets. The workflow uses only the job token permissions it declares (`contents`, `pages`, `id-token`).

## Containers

Not applicable: no Dockerfile or compose file exists in the repo.
