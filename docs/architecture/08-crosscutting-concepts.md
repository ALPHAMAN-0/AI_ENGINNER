# 8. Crosscutting concepts

| Concept | How it is done | Source |
|---------|----------------|--------|
| Authentication and authorisation | Not applicable: there are no accounts and no server | `README.md`, `index.html` |
| Persistence | Browser `localStorage`. Keys `genai-roadmap-v1` (progress), `genai-roadmap-theme`, `genai-roadmap-open`. Progress is a map of task id to `true` | `index.html` |
| Validation on import | Accepts a JSON object only. Keeps only ids that exist and have a truthy value | `index.html` (import handler) |
| Error handling | `load()` returns an empty object if stored data cannot be parsed. A bad import shows an alert | `index.html` |
| Confirmation | Reset asks for confirmation before clearing progress | `index.html` |
| Logging | None observed. No console logging in the script | `index.html` |
| Security of rendered text | Task text is set with `textContent`, not `innerHTML`. Links open with `target` set to `_blank` and `rel` set to `noopener` | `index.html` |
| Theming | CSS custom properties on `:root`, with a light override under `data-theme`. Default follows `prefers-color-scheme` | `index.html` |
| Accessibility | Visible focus outlines, `aria-label` on search, `aria-pressed` on category chips, reduced-motion rule | `index.html` |
| Responsive layout | Media query at 640px for small screens | `index.html` |
| Internationalisation | Not applicable: English only (`lang` is `en`) | `index.html` |
| Printing | Print rules hide the toolbar and show all phase bodies | `index.html` |
