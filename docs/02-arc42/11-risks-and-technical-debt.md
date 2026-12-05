# 11. Risks and technical debt

This section lists the real risks found in the repository, highest priority first. The mitigations are suggestions; none is implemented.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | The deploy uploads the whole repository root to Pages. Root notes (`ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md`, the component notes) and this `docs/` folder become public URLs | `.github/workflows/deploy.yml` (`path: "."`); `.gitignore` lists only `node_modules` | Internal notes are public. Agent rules are readable by anyone | Upload a folder that holds only `index.html`, or keep private notes out of the artifact |
| R-09 | The repository history holds files that an account compromise added. Commit `c66b56b` (2026-11-01) removed them: `.vscode/tasks.json`, `.vscode/settings.json` and a font payload under `public/fonts/`. The current tree has none of them and the page script has no `eval`, `fetch` or remote script (checked by reading `index.html`). The history still has them | `git show --stat c66b56b`; `git log --all -- .vscode` (commits `c3bbe4a` and `c66b56b`) | A clone made before 2026-11-01 may still hold the files, and an editor task could run them | Re-clone from a trusted copy before running anything. Check that no `.vscode/tasks.json` with an automatic run task exists in a local clone. Consider a history rewrite only with the owner's agreement |
| R-02 | Editing a task's text resets its saved check | `hash()` in `index.html`. Stated in `README.md` | Learners lose a tick when the owner fixes a typo | Add an explicit, stable `id` field to each item |
| R-03 | Data, CSS and JavaScript sit in one large file (about 885 lines) | `index.html` | Hard to review as it grows | Keep for now (a rule in `CLAUDE.md`). Split only if the file keeps growing |
| R-04 | No automated tests or lint. Behaviour is checked by hand only | No manifest and no test files in the repository | Regressions are found by a learner or the owner | Add a smoke test workflow for the page |
| R-05 | README says every task links to a resource. 64 of 139 tasks in `DATA` have no link | Items in `DATA` with no `links` entry in `index.html` (counted from the file) | The README claim is not true for almost half the tasks | Add links, or change the README wording (FR-12 in the [RTM](../05-rtm/README.md)) |
| R-06 | External resource links can go stale. README warns about this | `README.md` closing note; links in `index.html` | Broken links for learners | Check links on a schedule |
| R-07 | Two tasks with the same text would share one saved check. The djb2 hash can also collide | `hash()` in `index.html` | Low risk for the current data. A collision would tick the wrong task | Check for duplicate text when editing `DATA` |
| R-08 | Root notes use Obsidian `[[wikilinks]]`. They show as plain text on GitHub | `ARCHITECTURE.md` and its component notes | Broken-looking links on GitHub | Keep as is for Obsidian, or convert to Markdown links |

**Evidence:** `.github/workflows/deploy.yml`, `index.html`, `README.md`, `ARCHITECTURE.md`, `.gitignore`, git history (`c66b56b`, `c3bbe4a`)
