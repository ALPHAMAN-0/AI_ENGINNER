# C4 Level 4: Code, data shapes in the page script

This diagram shows the data shapes that the page script reads and writes. There are no classes. The shapes are plain objects and arrays, and the progress map is the only saved state. It is for developers who edit the task data.

```mermaid
classDiagram
    class Category {
        +string key
        +string label
        +string color
    }
    class Phase {
        +string icon
        +string title
        +string sub
    }
    class Group {
        +string label
    }
    class Task {
        +string t
        +string cat
        +string tag
    }
    class Link {
        +string label
        +string url
    }
    class ProgressMap {
        +object checks
    }
    Phase "1" *-- "1..*" Group : contains
    Group "1" *-- "1..*" Task : contains
    Task "0..*" --> "1" Category : filtered by
    Task "1" *-- "0..*" Link : has
    ProgressMap "1" --> "*" Task : marks done by hash of t
```

## Elements

| Element | Source | Notes |
|---------|--------|-------|
| Category | `CATS` in `index.html` | Keys such as `math`, `code`, `llm`; `label` is the chip text, `color` a CSS variable |
| Phase | `DATA` in `index.html` | One entry per phase (`title`, `sub`, `icon`) with a list of groups |
| Group | `DATA[n].groups` | Optional `label`, list of `items` |
| Task | `DATA[n].groups[n].items` | `t` is the text. `cat` must be a `CATS` key. `tag` is an optional badge. `links` is an optional list of `[label, url]` pairs |
| Link | `links` entries | Each entry is a `[label, url]` pair; the page opens it in a new tab |
| ProgressMap | `localStorage` key `genai-roadmap-v1` | Keys are task IDs (`hash(t)`, prefixed `i`), values are `true`. A key is removed when a task is unticked |

## Relationships

| From | To | Description | Multiplicity |
|------|----|-------------|--------------|
| Phase | Group | Contains | 1 to many |
| Group | Task | Contains | 1 to many |
| Task | Category | Filtered by `cat` | many to 1 |
| Task | Link | Has zero or more links | 1 to many |
| ProgressMap | Task | Stores a checked state keyed by the task ID | 1 to many |

Adding a task means adding an item to a `DATA` group. Its ID comes from its text, so a changed text starts unchecked (see [ADR-0005](../04-adr/0005-djb2-hash-task-ids.md)).

**Evidence:** `index.html` (`CATS`, `DATA`, `STORE_KEY`, `hash()`, `load()`, `save()`)
