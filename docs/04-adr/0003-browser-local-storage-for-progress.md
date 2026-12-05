---
status: accepted
date: 2026-07-08
decision-makers: project maintainers
---

# Keep learner progress in browser localStorage

## Context and Problem Statement

The page tracks each learner's ticked tasks, theme and open sections. Where should that state live, given that the README promises "no account, nothing sent anywhere"?

## Decision Drivers

* No personal data leaves the learner's browser.
* No backend to run, host or secure.
* Progress must survive a page reload.

## Considered Options

* Browser `localStorage`, with export and import as JSON files
* A server-side database with accounts
* Cloud sync with sign-in

## Decision Outcome

Chosen option: "Browser `localStorage`, with export and import as JSON files", because it keeps data on the device, needs no server, and the export and import buttons give learners a manual way to move progress between devices.

### Consequences

* Good, because the project stores no personal data and runs no server.
* Good, because there is no backend to secure.
* Bad, because progress lives per browser and per device.
* Bad, because clearing site data erases progress, so export is the only backup.

### Confirmation

`index.html` defines the three keys `genai-roadmap-v1` (progress), `genai-roadmap-theme` and `genai-roadmap-open`, and the script makes no `fetch`, `XMLHttpRequest` or `WebSocket` call (checked by reading the file).

## Pros and Cons of the Options

### A server-side database with accounts

* Good, because progress syncs across devices and survives cleared browser data.
* Bad, because it needs a backend, hosting and accounts, and breaks the no-server rule (inferred).

### Cloud sync with sign-in

* Good, because sync is automatic.
* Bad, because accounts, privacy duties and a service to run are needed (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `index.html` (`STORE_KEY`, `THEME_KEY`, `OPEN_KEY`, `load()`, `save()`), `README.md`. Earliest git evidence: commit `3b645a6` (2026-07-08), the first commit that contains `index.html`. The original reasoning was not recorded; points marked (inferred) are reconstructed. Moving the page to a new URL starts progress from zero, because web storage is per origin (inferred).
