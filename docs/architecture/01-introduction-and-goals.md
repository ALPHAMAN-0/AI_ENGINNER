# 1. Introduction and goals

## Purpose

AI_ENGINNER is an interactive checklist for a 12 to 24 month learning path toward a generative AI engineer role. The path is framed around frontier AI labs. The page covers math, PyTorch, transformers, diffusion, GPU systems, portfolio projects, core papers and career steps (`README.md`, `index.html`).

## Key features

- Four phases, 14 portfolio projects and about 30 core papers, as stated in the page header (`index.html`).
- Tick tasks as they are done. A progress ring and per-phase counts show progress.
- Search, and filter by category chips (Math, Coding, LLMs, Diffusion, Systems, Projects, Papers, Career, Research).
- Light and dark theme. Print-friendly layout.
- Export and import of progress as JSON, and reset (`index.html`).

## Top quality goals

1. **Zero setup.** Open `index.html` in a browser. No install, no build (`README.md`).
2. **Privacy.** Progress stays in the browser. The page sends nothing to a server (`README.md`, `index.html`).
3. **Easy content edits.** Tasks are data in the `DATA` array (`README.md`).
4. **Stable progress.** Saved checks survive reordering of tasks (`index.html`, `hash()`).
5. **Basic accessibility.** Visible focus outlines and reduced-motion support (`index.html` CSS).

## Stakeholders

| Role | Concern |
|------|---------|
| Repository owner (inferred from the repo name and README) | Keeps the roadmap current and publishes the Pages site |
| Learners who use the page | Track progress and reach the linked resources |
