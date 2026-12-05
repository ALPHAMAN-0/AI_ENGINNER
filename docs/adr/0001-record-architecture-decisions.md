# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context
The repo has architecture notes at the root (`ARCHITECTURE.md`, `CLAUDE.md`) and component notes. They do not record why key choices were made. Several choices shape the project: one file, no build, browser storage and the deploy path. A future change could undo them without anyone noticing.

## Decision
We record architecture decisions as ADRs in `docs/adr/`, one file per decision, in the Nygard format.

## Alternatives Considered
### Alternative 1: Keep decisions only in ARCHITECTURE.md
- **Pros**: One file. Already exists.
- **Cons**: One file cannot hold the reasons and the alternatives for each decision. Old reasons get lost when the file changes.
- **Why not**: (inferred) The root note lists the structure. It does not list reasons.

### Alternative 2: No records
- **Pros**: No upkeep.
- **Cons**: Decisions are hard to revisit.
- **Why not**: (inferred) The project is small, but its choices are deliberate and easy to break.

## Consequences
### Positive
- Each key choice has a reason and a status.
- New decisions follow one format.

### Negative
- Extra files to keep in step with the code.

### Risks
- Records may drift if pull requests skip them. The docs-as-code rule in `docs/README.md` asks for a new ADR with each new decision.
