---
status: accepted
date: 2026-07-08
decision-makers: project maintainers
---

# Derive task IDs from a djb2 hash of the task text

## Context and Problem Statement

Learners save their ticked tasks in the browser. The roadmap is a data array that the owner edits and reorders often. If the saved state were keyed by array position, adding or moving a task would move a learner's checks onto other tasks. How should each task get a stable ID?

## Decision Drivers

* Reordering tasks must keep saved checks on the right tasks.
* Maintainers must not keep IDs by hand.
* The ID must be short and computed in the browser with no library.

## Considered Options

* djb2 hash of the task text, with an `i` prefix
* Array index as the ID
* An explicit `id` field on each item

## Decision Outcome

Chosen option: "djb2 hash of the task text, with an `i` prefix", because it keeps saved checks through reordering, needs no ID field to maintain, and takes a few lines of code in `hash()`.

### Consequences

* Good, because reordering tasks keeps saved checks.
* Good, because no ID field has to be maintained on each item.
* Bad, because editing a task's wording clears its check. The README states this.
* Bad, because two tasks with the same text share one check, and a hash collision is possible in principle (risk R-07 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`hash()` in `index.html` computes the ID from `item.t` with the djb2 constant `5381`, and the renderer uses it for each row (`row.dataset.id`). Reordering `DATA` does not change the IDs.

## Pros and Cons of the Options

### Array index as the ID

* Good, because it is simple and needs no hash.
* Bad, because any reorder or insert shifts saved checks onto other tasks, which breaks the reordering promise in `README.md`.

### Explicit `id` field on each item

* Good, because editing the text would not reset progress.
* Bad, because every item needs a unique ID kept by hand (inferred). The code does not use this option.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html` (`hash()`, `row.dataset.id`), `README.md`. Earliest git evidence: commit `3b645a6` (2026-07-08), the first commit that contains `index.html`; the git history does not show the commit that added this function alone. The original reasoning was not recorded; points marked (inferred) are reconstructed.
