# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| The app is one self-contained file, `index.html`, with inline HTML, CSS and JavaScript | `README.md`, `ARCHITECTURE.md` |
| No dependencies, no framework, no package manager, no build step | `README.md`, `ARCHITECTURE.md` |
| No backend. Browser `localStorage` is the only persistence | `index.html`, `ARCHITECTURE.md` |
| Page is served as static files, through GitHub Pages or `python3 -m http.server` | `.github/workflows/deploy.yml`, `README.md` |

## Organisational constraints

| Constraint | Source |
|------------|--------|
| Source hosted on GitHub, published with GitHub Pages | `README.md` |
| Deploy runs on every push to `main` and can be started by hand | `.github/workflows/deploy.yml` |
| No test or lint setup exists in the repo | `CLAUDE.md` (build and test section), no manifest file present |

## Conventions

- Keep the single-file rule. `CLAUDE.md` asks not to split `index.html` into asset files without a reason.
- Edit content through the `DATA` and `CATS` objects in `index.html`, not by hand-writing markup (`README.md`).
- Theme colours are CSS custom properties. The theme is set with the `data-theme` attribute on `<html>`.
- Storage keys use the prefix `genai-roadmap-` (`STORE_KEY`, `THEME_KEY`, `OPEN_KEY`).
