# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"] --> Usab["Usability"]
    Q --> Priv["Privacy"]
    Q --> Maint["Maintainability"]
    Q --> Acc["Accessibility"]
    Usab --> U1["Opens with no setup"]
    Usab --> U2["Search and filter"]
    Priv --> P1["Progress stays in browser"]
    Maint --> M1["Content edited in DATA"]
    Maint --> M2["Progress survives reordering"]
    Acc --> A1["Focus outlines and reduced motion"]
```

## Quality scenarios

| ID | Quality | Scenario | How it is checked today |
|----|---------|----------|-------------------------|
| QS-01 | Usability | A learner opens `index.html` from disk and sees the full checklist with no install | Read of `README.md` and `index.html`. Not run. |
| QS-02 | Privacy | A learner ticks tasks. No progress data is sent over the network | Read of `index.html`: no network calls in the script |
| QS-03 | Maintainability | A maintainer adds a task by adding an item to `DATA` | Read of `README.md` and `index.html` |
| QS-04 | Maintainability | Tasks are reordered. Saved checks still match their tasks | Read of `hash()` in `index.html`. Not run. |
| QS-05 | Accessibility | A keyboard user can see which control has focus | Read of the focus CSS in `index.html`. Not tested in a browser. |

No measured values (load time, size or error rate) exist in the repo. None are given here.
