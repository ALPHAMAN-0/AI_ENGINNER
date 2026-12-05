# 2. Architecture constraints

This section lists the limits the architecture must respect. Most of them are deliberate choices recorded in [ADR-0002](../04-adr/0002-single-static-html-file.md) and [ADR-0003](../04-adr/0003-browser-local-storage-for-progress.md).

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| The app is one self-contained file, `index.html`, with inline HTML, CSS and JavaScript | `README.md`, `ARCHITECTURE.md` |
| No dependencies, no framework, no package manager, no build step. There is no `package.json` or other manifest | `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` |
| No backend. Browser `localStorage` is the only persistence | `index.html`, `ARCHITECTURE.md` |
| Served as static files, through GitHub Pages or `python3 -m http.server` | `.github/workflows/deploy.yml`, `README.md` |
| Browser support follows the features used: ES6+ syntax, CSS custom properties, `color-mix()`, `prefers-color-scheme` | `index.html` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Source is hosted on GitHub and published with GitHub Pages | `README.md` |
| The deploy runs on every push to `main` and can be started by hand | `.github/workflows/deploy.yml` |
| No test or lint setup exists in the repository | `CLAUDE.md` (build and test section); no manifest and no test files in the tree |
| The owner commits straight to `main` (inferred from the commit history) | `git log` on `main` |

## Conventions

- Keep the single-file rule. `CLAUDE.md` asks not to split `index.html` into asset files without a reason.
- Edit content through the `DATA` and `CATS` objects in `index.html`, not by hand-writing markup (`README.md`).
- Theme colours are CSS custom properties. The theme is set with the `data-theme` attribute on `<html>`.
- Storage keys use the prefix `genai-roadmap-` (`STORE_KEY`, `THEME_KEY`, `OPEN_KEY`).
- Root notes (`ARCHITECTURE.md`, `CLAUDE.md`, the component notes) use Obsidian `[[wikilinks]]`. They read as plain text on GitHub.

**Evidence:** `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, `index.html`, `.github/workflows/deploy.yml`
