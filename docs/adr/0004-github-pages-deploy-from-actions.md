# ADR-0004: GitHub Pages deploy from GitHub Actions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The page is static and must have a public URL. The README gives the live address as `https://alphaman-0.github.io/AI_ENGINNER/`. The workflow runs on push to `main` and can be started by hand.

## Decision
We publish the repo root to GitHub Pages with the workflow `.github/workflows/deploy.yml`, using the Pages actions (`configure-pages`, `upload-pages-artifact`, `deploy-pages`).

## Alternatives Considered
### Alternative 1: Pages from a branch
- **Pros**: No workflow file.
- **Cons**: Publishes whatever the branch holds. No explicit build step.
- **Why not**: (inferred) The repo chose the Actions source. The reason is not written down.

### Alternative 2: Another static host (for example Netlify or Vercel)
- **Pros**: Preview builds and custom domains.
- **Cons**: Another account and service.
- **Why not**: (inferred) Not in the repo.

## Consequences
### Positive
- No build needed. Deploy is automatic on push to `main`.
- Only one deploy runs at a time (`concurrency` group `pages`).

### Negative
- The artifact is the whole repo root, so every file in the repo is published.

### Risks
- Private notes become public. See risk R-01 in [section 11](../architecture/11-risks-and-technical-debt.md).
