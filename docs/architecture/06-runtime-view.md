# 6. Runtime view

## Scenario 1: tick a task

```mermaid
sequenceDiagram
    participant U as Learner
    participant P as Page
    participant LS as localStorage
    U->>P: tick checkbox
    P->>P: set state for task id and toggle done style
    P->>LS: save state as JSON
    P->>P: refreshProgress updates ring and counts
```

The task id is a hash of the task text, so the saved state is keyed by text, not by position (`index.html`).

## Scenario 2: search and filter

```mermaid
sequenceDiagram
    participant U as Learner
    participant P as Page
    U->>P: type in search box or click a category chip
    P->>P: applyFilter matches text and category
    P->>P: hide non-matching items and empty groups
    P->>P: open phases while a filter is active
    P->>P: restore previous open state when filter clears
```

## Scenario 3: import progress

```mermaid
sequenceDiagram
    participant U as Learner
    participant P as Page
    participant LS as localStorage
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
