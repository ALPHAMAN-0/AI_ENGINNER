# 8. Crosscutting concepts

This section covers the concepts that apply across the page. Each one is in the code; none is assumed.

| Concept | How it is done | Source |
|---------|----------------|--------|
| Authentication and authorisation | Not applicable: there are no accounts and no server | `README.md`, `index.html` |
| Persistence | Browser `localStorage`. Keys `genai-roadmap-v1` (progress), `genai-roadmap-theme`, `genai-roadmap-open`. Progress is a map of task id to `true` | `index.html` |
| Validation on import | Accepts a JSON object only (arrays and `null` are rejected). Keeps only ids that exist and have a truthy value | `index.html` (import handler) |
| Error handling | `load()` returns an empty object if stored data cannot be parsed. A bad import shows an alert. The open-state read falls back to defaults | `index.html` |
| Confirmation | Reset asks for confirmation before clearing progress | `index.html` |
| Logging | None observed. No console logging in the script | `index.html` |
| Security of rendered text | Task text is set with `textContent`, not `innerHTML`. Links open with `target="_blank"` and `rel="noopener"`. The page has no `innerHTML` for task data (one SVG icon string is a fixed literal) | `index.html` |
| Theming | CSS custom properties on `:root`, with a light override under `data-theme`. Default is dark in the markup, and the saved choice wins over `prefers-color-scheme` | `index.html` |
| Accessibility | Visible focus outlines (`:focus-visible`), `aria-label` on search, `aria-pressed` on category chips, reduced-motion rule | `index.html` |
| Responsive layout | Media query at 640px for small screens. The subtitle is hidden and the buttons lose their text labels | `index.html` |
| Internationalisation | Not applicable: English only (`lang="en"`) | `index.html` |
| Printing | Print rules hide the toolbar and the chevrons and show all phase bodies | `index.html` |
| Testing approach | Not applicable in the repository: no test files and no runner. Behaviour is checked by reading the code and by hand in a browser | `CLAUDE.md`, file list |

**Evidence:** `index.html`, `README.md`, `CLAUDE.md`
