# ADR-0005: Task IDs hashed from task text

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Learners save checks in the browser. The roadmap data is an array that the owner edits often. If IDs were array positions, adding or moving a task would move the saved checks onto other tasks.

## Decision
We compute each task ID with a djb2 hash of the task text. The `hash()` function in `index.html` returns the ID with an `i` prefix.

## Alternatives Considered
### Alternative 1: Array index as ID
- **Pros**: Simple. No hash.
- **Cons**: Any reorder or insert shifts saved checks onto other tasks.
- **Why not**: Breaks the reordering promise in `README.md`.

### Alternative 2: Explicit ID field on each item
- **Pros**: Editing the text would not reset progress. Clear identity.
- **Cons**: Every item needs a unique ID kept by hand.
- **Why not**: (inferred) Not used in the code. It would add upkeep to each edit.

## Consequences
### Positive
- Reordering tasks keeps saved checks.
- No ID field to maintain.

### Negative
- Editing a task's wording clears its check. The README states this.
- Hash collisions are possible in principle.

### Risks
- Two tasks with the same text share one check. See risk R-07 in [section 11](../architecture/11-risks-and-technical-debt.md).
