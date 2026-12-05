---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The architecture of this project was not written down. The root notes (`ARCHITECTURE.md`, `CLAUDE.md`) list the parts and conventions but do not record why key choices were made, so the reasons behind a one-file, no-build page are hard to recover. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must sit in the repository, next to the code they describe.
* Each record must keep the options and the trade-offs, not only the result.
* The format must be plain text that renders on GitHub.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs (the format of the first record, replaced by this one)
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a known structure that records options and trade-offs as well as the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the page is built the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters a decision adds a new ADR. The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links to it.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: commit `1659128` (the first commit that adds `docs/04-adr/`). This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`; the number and the decision are the same. The decision date is the date of that commit. MADR: https://adr.github.io/madr/
