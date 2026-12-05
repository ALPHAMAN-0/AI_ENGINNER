# 10. Quality requirements

This section turns the quality goals of [§1](01-introduction-and-goals.md) into scenarios. The requirement IDs point to the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Usab["Usability"]
    Q --> Priv["Privacy"]
    Q --> Maint["Maintainability"]
    Q --> Rel["Reliability"]
    Q --> Acc["Accessibility"]
    Usab --> U1["QS-01 Opens with no setup"]
    Usab --> U2["QS-06 Search and filter"]
    Priv --> P1["QS-02 Progress stays in browser"]
    Maint --> M1["QS-03 Content edited in DATA"]
    Rel --> R1["QS-04 Progress survives reordering"]
    Acc --> A1["QS-05 Focus outlines and reduced motion"]
```

## Quality scenarios

Each scenario reads: source, stimulus, response. A measure is given only where the repository states one.

| ID | Quality | Scenario | Measure | Related requirement | How it is checked today |
|----|---------|----------|---------|---------------------|-------------------------|
| QS-01 | Usability | A learner opens `index.html` from disk and sees the full checklist with no install | Target not defined | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Read of `README.md` and `index.html`. Not run |
| QS-02 | Privacy | A learner ticks tasks. No progress data is sent over the network | Target not defined (zero network calls in the script is the design) | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Read of `index.html`: no `fetch`, `XMLHttpRequest` or `WebSocket` call |
| QS-03 | Maintainability | A maintainer adds a task by adding an item to `DATA` | Target not defined | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Read of `README.md` and `index.html` |
| QS-04 | Reliability | Tasks are reordered. Saved checks still match their tasks | Target not defined | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Read of `hash()` in `index.html`. Not run |
| QS-05 | Accessibility | A keyboard user can see which control has focus | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | Read of the focus CSS in `index.html`. Not tested in a browser |
| QS-06 | Usability | A learner narrows the 139 tasks by search text or category | Target not defined | FR-04, FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) | Read of `applyFilter()` in `index.html`. Not run |

No measured values (load time, size or error rate) exist in the repository, so none are given here. The page is about 885 lines and one file.

**Evidence:** `index.html`, `README.md`, `docs/05-rtm/README.md`
