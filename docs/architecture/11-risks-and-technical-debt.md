# 11. Risks and technical debt

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | The deploy uploads the whole repo root to Pages. Notes such as `ARCHITECTURE.md`, `CLAUDE.md` and this `docs/` folder become public URLs | `.github/workflows/deploy.yml` (`path: "."`). `.gitignore` only lists `node_modules` | Upload a folder that holds only `index.html`, or keep private notes out of the artifact |
| R-02 | Editing a task's text resets its saved check | `hash()` in `index.html`. Stated in `README.md` | Add an explicit, stable `id` field to each item |
| R-03 | Data, CSS and JavaScript sit in one large file | `index.html` | Keep for now (a rule in `CLAUDE.md`). Split only if the file keeps growing |
| R-04 | No automated tests or lint. Behaviour is checked by hand only | No manifest and no test files in the repo | Add a smoke test workflow for the page |
| R-05 | README says every task links to a resource. Many tasks have no link | Items in `DATA` with no `links` entry in `index.html` | Add links, or change the README wording |
| R-06 | External resource links can go stale. README warns about this | `README.md` closing note, links in `index.html` | Check links on a schedule |
| R-07 | Two tasks with the same text would share one saved check. The djb2 hash can also collide | `hash()` in `index.html` | Low risk for the current data. Check for duplicate text when editing `DATA` |
| R-08 | Root notes use Obsidian `[[wikilinks]]`. They show as plain text on GitHub | `ARCHITECTURE.md` and its component notes | Keep as is for Obsidian, or convert to Markdown links |
