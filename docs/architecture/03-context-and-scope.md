# 3. Context and scope

## Business context

- **Learner.** Opens the page, ticks tasks, follows the resource links and exports progress if needed.
- **Repository owner.** Edits the roadmap data and pushes to `main`. The push publishes the page.

## Technical context

The page makes no API calls. Its only outbound traffic is the external links in the task data, such as course sites, arXiv, YouTube and Coursera. Each link opens in a new tab (`index.html`).

```mermaid
flowchart LR
    Learner["Learner"] --> Page["Roadmap page index.html"]
    Page --> Storage["Browser localStorage"]
    Page --> Resources["External resource links"]
    Owner["Repository owner"] --> Repo["GitHub repo"]
    Repo --> Actions["GitHub Actions deploy workflow"]
    Actions --> Pages["GitHub Pages site"]
    Pages --> Learner
```

| Partner | Direction | Purpose | Source |
|---------|-----------|---------|--------|
| Browser localStorage | Read and write, local only | Save checks, theme and open sections | `index.html` |
| GitHub Pages | Publishes the page | Public hosting at the Pages URL | `.github/workflows/deploy.yml`, `README.md` |
| External learning sites | Outbound links only | Resources for each task | `index.html` `DATA` links |
