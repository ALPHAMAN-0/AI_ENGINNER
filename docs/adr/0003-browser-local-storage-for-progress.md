# ADR-0003: Browser localStorage for progress

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The page tracks each learner's checks, theme and open sections. The README says there is "no account, nothing sent anywhere". The page has no server code. Export and import buttons let a learner move progress between devices.

## Decision
We store checks under `genai-roadmap-v1`, the theme under `genai-roadmap-theme` and the open sections under `genai-roadmap-open`, all in browser `localStorage`.

## Alternatives Considered
### Alternative 1: Server-side database
- **Pros**: Sync across devices. Works after the browser data is cleared.
- **Cons**: Needs a backend, hosting and accounts. Breaks the no-server rule.
- **Why not**: (inferred) No backend exists and the README promises nothing is sent.

### Alternative 2: Cloud sync with sign-in
- **Pros**: Automatic sync.
- **Cons**: Accounts, privacy duties and a service to run.
- **Why not**: (inferred) Not in the repo. The manual export and import covers moving progress.

## Consequences
### Positive
- No server cost and no personal data stored by the project.
- No backend to run or secure.

### Negative
- Progress lives per browser and per device.
- Clearing site data erases progress. Export is the only backup.

### Risks
- Storage is limited to the browser origin. Moving the site to a new URL starts progress from zero (inferred).
