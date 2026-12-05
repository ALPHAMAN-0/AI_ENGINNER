---
status: accepted
date: 2026-07-08
decision-makers: project maintainers
---

# Publish the site with GitHub Pages from a GitHub Actions workflow

## Context and Problem Statement

The page is static and needs a public URL. Which hosting method and deploy trigger should the repository use?

## Decision Drivers

* The site must publish on every change to `main`, with no manual upload.
* The hosting must be free and need no extra account.
* A deploy must not be cut short by another deploy.

## Considered Options

* GitHub Pages, deployed by a GitHub Actions workflow (`.github/workflows/deploy.yml`)
* GitHub Pages, served from a branch
* Another static host (for example Netlify or Vercel)

## Decision Outcome

Chosen option: "GitHub Pages, deployed by a GitHub Actions workflow", because the repository already lives on GitHub, the workflow runs on push to `main` and can also be started by hand, and no second account is needed.

### Consequences

* Good, because the site updates on every push to `main`, and the workflow can be run by hand.
* Good, because one deploy runs at a time (`concurrency` group `pages`, and a running deploy is not cancelled).
* Bad, because the uploaded artifact is the whole repository root, so every file in the root and in `docs/` is published (risk R-01 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`.github/workflows/deploy.yml` uses `actions/configure-pages`, `actions/upload-pages-artifact` and `actions/deploy-pages`, with `path: "."` and `concurrency.group: "pages"`. Pages must be set to the GitHub Actions source, as the README describes.

## Pros and Cons of the Options

### Pages served from a branch

* Good, because no workflow file is needed.
* Bad, because the branch contents are published as they are, with no explicit build or deploy step (inferred).

### Another static host (for example Netlify or Vercel)

* Good, because preview builds and custom domains are offered.
* Bad, because another account and service are needed (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `.github/workflows/deploy.yml`, `README.md`. Earliest git evidence: commit `3b645a6` (2026-07-08), the first commit that contains the workflow. The original reasoning was not recorded; points marked (inferred) are reconstructed.
