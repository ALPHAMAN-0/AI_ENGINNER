# ADR-0002: Single static HTML file with no build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The roadmap is one interactive checklist. The README says it is "a single self-contained file" with "no dependencies", and that you can "just open it" (`README.md`). The repo has no package manifest and no build config. `CLAUDE.md` asks that the file is not split into assets without a reason.

## Decision
We ship the whole app as one `index.html` with inline CSS and JavaScript. We use no framework, no bundler and no build step.

## Alternatives Considered
### Alternative 1: A JavaScript framework with a build tool
- **Pros**: Components, typed code, tooling.
- **Cons**: Needs install and build steps before anyone can view the page.
- **Why not**: (inferred) The README's goal is to open the file with no setup.

### Alternative 2: Several files (separate CSS, JS and data files)
- **Pros**: Smaller files that are easier to scan.
- **Cons**: More files to keep in step.
- **Why not**: (inferred) `CLAUDE.md` says not to split without a reason.

## Consequences
### Positive
- Opens with `open index.html`. Also works from any static host.
- Easy to deploy: the whole repo root is the site.

### Negative
- `index.html` is about 880 lines and mixes data, CSS and JavaScript.
- No module system or type checks.

### Risks
- A single file grows hard to review. See risk R-03 in [section 11](../architecture/11-risks-and-technical-debt.md).
