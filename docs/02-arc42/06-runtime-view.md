# 6. Runtime view

This section shows the three scenarios that matter most at runtime. The participants are the ones in the [C4 Level 3](../03-c4-model/03-component.md#roadmap-page) view: the learner, the page, and the browser storage.

## Scenario 1: tick a task

The learner ticks a checkbox. The page saves the change and updates the progress ring.

```mermaid
sequenceDiagram
    participant U as Learner
    participant P as Roadmap Page
    participant LS as Browser Local Storage
    U->>P: tick checkbox
    P->>P: set state for task id and toggle done style
    P->>LS: save state as JSON
    P->>P: refreshProgress updates ring and counts
```

The task ID is a hash of the task text (`hash()`), so the saved state is keyed by text, not by position (`index.html`). Unticking deletes the key.

## Scenario 2: search and filter

The learner types in the search box or clicks a category chip. The page hides the rows that do not match, and it opens phases while a filter is active.

```mermaid
sequenceDiagram
    participant U as Learner
    participant P as Roadmap Page
    U->>P: type in search box or click a category chip
    P->>P: applyFilter matches text and category
    P->>P: hide non-matching items and empty groups
    P->>P: open phases while a filter is active
    P->>P: restore previous open state when filter clears
```

## Scenario 3: import progress

The learner chooses a progress file. The page keeps only the task IDs that exist and that are ticked, then saves the result.

```mermaid
sequenceDiagram
    participant U as Learner
    participant P as Roadmap Page
    participant LS as Browser Local Storage
    U->>P: choose progress JSON file
    P->>P: parse JSON with FileReader
    P->>P: keep only known task ids with true values
    alt valid file
        P->>LS: save cleaned state
        P->>P: refresh checkboxes and progress
    else invalid file
        P->>U: show alert that the file could not be read
    end
```

Export is the reverse. It writes the state to a JSON file named `genai-roadmap-progress.json`.

**Evidence:** `index.html` (`hash()`, `applyFilter()`, import and export handlers)
