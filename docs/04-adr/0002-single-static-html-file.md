---
status: accepted
date: 2026-07-08
decision-makers: project maintainers
---

# Ship the app as one static HTML file with no build step

## Context and Problem Statement

The roadmap is one interactive checklist. Its owner wants anyone to view and edit it without installing tools. Which packaging and build approach fits that goal?

## Decision Drivers

* Opening the page must need no install and no build.
* Content edits must be simple.
* The site must be deployable as static files.

## Considered Options

* One `index.html` with inline CSS and JavaScript, no build step
* A JavaScript framework with a bundler
* Several files (separate CSS, JavaScript and data files)

## Decision Outcome

Chosen option: "One `index.html` with inline CSS and JavaScript, no build step", because the README promises "no dependencies" and "just open it", and no other option meets that without setup.

### Consequences

* Good, because `open index.html` works on macOS, and any static host can serve the page.
* Good, because the whole repository root is the site, so deployment is simple (see ADR-0004).
* Bad, because `index.html` is about 885 lines and mixes data, CSS and JavaScript.
* Bad, because there is no module system and no type checking.

### Confirmation

`CLAUDE.md` asks that the file is not split into assets without a reason. The repository has no `package.json` or other build manifest, and `index.html` has no `<script src>` or `<link>` to local files (checked by reading the file).

## Pros and Cons of the Options

### A JavaScript framework with a bundler

* Good, because components, typed code and tooling are available.
* Bad, because install and build steps are needed before anyone can view the page (inferred).

### Several files (separate CSS, JavaScript and data files)

* Good, because each file is smaller and easier to scan.
* Bad, because more files must be kept in step, and the no-setup goal is still met only by a loader (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html`, `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`. Earliest git evidence: commit `3b645a6` (2026-07-08), the first commit that contains `index.html`. The original reasoning was not recorded; points marked (inferred) are reconstructed. Risk R-03 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md) covers the file growing.
