# AI_ENGINNER documentation

Docs for the AI Engineer 2026 roadmap checklist. The app is one static page, `index.html`, at the repo root.

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture docs, sections 1 to 12 |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs) |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

Existing notes at the repo root, kept as they are:

- [ARCHITECTURE.md](../ARCHITECTURE.md): short architecture note, component list and conventions.
- [CLAUDE.md](../CLAUDE.md): notes for coding agents.
- [README.md](../README.md): usage, deploy and content editing.

## Docs as code

- Docs live in this repo, next to the code. They are Markdown with Mermaid diagrams.
- A doc change goes in the same pull request as the code it describes.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one.
- Every new requirement gets a row in the traceability matrix.
