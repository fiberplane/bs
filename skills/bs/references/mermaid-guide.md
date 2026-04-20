# Mermaid Diagram Guide

How to author Mermaid diagrams for bs brainstorms (markdown output).

The renderer owns theming, fonts, colors, layout chrome, and most visual styling. **You own structure** — diagram type, node shapes, labels, semantic grouping. Styling attempts beyond the `.accent` class get overridden by the post-processor, so reach for structural richness instead of color.

## Fence syntax

Use a standard fenced code block with language `mermaid`. The diagram type declaration (`flowchart TD`, `sequenceDiagram`, etc.) must be the first non-empty line inside the fence — no blank lines or comments above it.

````
```mermaid
flowchart TD
  A[Request] --> B{Authenticated?}
  B -->|Yes| C[Dashboard]
  B -->|No| D[Login]
```
````

## Choosing a diagram type

The renderer carries full design-token styling for `flowchart`, `sequenceDiagram`, `stateDiagram-v2`, `classDiagram`, `erDiagram`, `gantt`, and `timeline`. `journey`, `mindmap`, `quadrantChart`, and `gitGraph` render with Mermaid defaults — fine for rough use, but they stand out visually in an otherwise palette-consistent brainstorm.

| Type | Use for | Styled |
|------|---------|:---:|
| `flowchart TD` | Architecture, data flow, decision trees, component relationships | ✓ |
| `sequenceDiagram` | API calls, protocols, ordered interactions, async flows | ✓ |
| `stateDiagram-v2` | Lifecycle, state machines, workflow statuses | ✓ |
| `classDiagram` | Type hierarchies, component APIs, domain models | ✓ |
| `erDiagram` | Database schemas, entity relationships, data models | ✓ |
| `gantt` | Roadmap phases, timelines with duration, release plans | ✓ |
| `timeline` | Chronological events without duration, product history | ✓ |
| `journey` | User-journey mood maps (emotional arc + steps) | — |
| `mindmap` | Concept decomposition, brainstorm branches | — |
| `quadrantChart` | 2×2 trade-off positioning | — |
| `gitGraph` | Branch / merge strategy | — |

Prefer `flowchart TD` (top-down) over `LR`. TD handles long labels better and matches the tall aspect ratio brainstorms render at. The diagram container scrolls horizontally rather than shrinking to fit, so a wide `LR` flowchart means horizontal scrolling for the reader. Reserve `LR` for pipelines of 3–4 steps.

## What the renderer controls vs. what you control

Read this before styling anything.

**The renderer controls (don't fight it):**

- Flowchart node fills (`--bs-bg-app`) and strokes (`--bs-border-strong`, or `--bs-accent-blue` when `.accent` is applied). Other diagram types use differentiated surface tokens per the renderer spec — ER entity headers and sequence notes on `--bs-surface-1`, edge labels on `--bs-surface-2`, sequence activation bars and gantt `done` bars on `--bs-surface-3`, gantt section bands alternate `surface-1` / `surface-2`, timeline nodes on `surface-1`, subgraph title pills on `surface-3`.
- All text fonts (Geist Mono 14px) and text color.
- Rect corner radius (8px, always).
- Edge/arrow stroke color (`--bs-border-strong`) and width (1.5px solid).
- Subgraph rendering — dashed outline, title becomes a left-aligned pill. A subgraph with only one child renders with no outline and no title pill (see pitfalls).
- State composite boundaries — dashed outline identical to subgraphs. Start states paint as solid dark dots; end states as rings.
- Class diagrams — member / method / divider rows, relationship line stroke, inheritance / composition / aggregation markers.
- Gantt — alternating section row bands, per-state task bar palette (`done` surface-muted, `active` accent-stroked, `crit` solid accent, `milestone` accent diamond), grid / tick line strokes, today-marker line repainted in accent.
- Timeline — node backgrounds paint as light cards; section dividers render as dashed palette-border lines.
- Light/dark theme palette, via the shared `mermaidPalette` module.
- Interactivity — Mermaid runs with `securityLevel: "strict"`. Click directives (`click NodeId "…"`) and `href` callbacks do not fire; linking out of a diagram is not supported.

**You control:**

- Diagram type and layout direction.
- Node shapes (square, stadium, cylinder, diamond, etc. — see the shape palette below).
- Node IDs and label text.
- Edges and edge labels.
- Grouping via `subgraph`.
- Which node(s) carry the `.accent` class for emphasis.
- Control flow blocks in sequence/state diagrams (activation, alt, opt, loop, par, composite states, forks).

**Styling that gets overridden and shouldn't be written:**

- `classDef` `fill:`, `stroke:`, `color:`, `font-family:`, `font-size:` — all stripped.
- Inline `style NodeId fill:...,stroke:...` — all stripped.
- Arrow-style variations in flowcharts (`==>`, `-.->`, `--x`, `--o`) — all normalize to solid 1.5px edges. Use edge labels or node shape changes to convey semantics instead.

The one styling lever that sticks: the `.accent` class.

## The `.accent` class

The post-processor checks `node.classList.contains("accent")` and swaps the stroke to `--bs-accent-blue` (`#0d74c5`). **Only the stroke colour changes** — stroke width is held at 1px for every node, accent or not. Accent is a colour-only emphasis; don't try to differentiate via width.

```
flowchart TD
  A[Request] --> B[Queue]
  B --> C[Worker]
  C --> D[Result]
  classDef accent color:inherit
  class B accent
```

Use it sparingly — one or two nodes per diagram. If everything is accented, nothing is. The `classDef accent` declaration must exist (Mermaid's parser requires it before `class NodeId accent` is legal) but its body is overwritten by the renderer; a no-op property like `color:inherit` is enough.

## Node shapes as semantic vocabulary

Since you can't color-code node roles, shape **is** the semantic channel. Use shapes deliberately.

| Syntax | Shape | Suggested meaning |
|--------|-------|-------------------|
| `A[Text]` | Rect | Default node, process, component |
| `A(Text)` | Rounded rect | Soft / optional process |
| `A([Text])` | Stadium | Start / end, user action |
| `A[[Text]]` | Subroutine | Reusable module, library call |
| `A[(Text)]` | Cylinder | Database, persistent store |
| `A((Text))` | Circle | External actor, system boundary |
| `A{Text}` | Diamond | Decision / branch |
| `A{{Text}}` | Hexagon | Gateway, preparation step |
| `A[/Text/]` | Parallelogram | Input data |
| `A[\Text\]` | Parallelogram (alt) | Output data |
| `A[/Text\]` | Trapezoid | Filter / transform |

Mixing three or four shapes in a single diagram communicates structure far more effectively than coloring rects.

## Patterns for richer diagrams

### Subgraph architecture with accent focus

Subgraph titles render as left-aligned pill badges, so naming them well reads very clean.

```
flowchart TD
  subgraph Edge["Edge"]
    CDN([CDN]) --> W[Worker]
  end
  subgraph Core["Core services"]
    W --> API[API]
    API --> Q[(Queue)]
    API --> DB[(Postgres)]
  end
  subgraph Workers["Workers"]
    Q --> J[[Job runner]]
    J --> DB
  end
  classDef accent color:inherit
  class API accent
```

Mix orientations with `direction TB` / `direction LR` inside a subgraph when the inner flow is different from the outer flow.

### Sequence diagrams with lifecycle and branches

Sequence diagrams are where control-flow richness pays off most — activation bars, notes, and structured blocks are all preserved by the renderer.

```
sequenceDiagram
  participant U as User
  participant API
  participant DB

  U->>+API: POST /login
  API->>+DB: SELECT user
  DB-->>-API: row
  Note over API: Verify password hash
  alt password matches
    API-->>U: 200 OK session
  else wrong password
    API-->>U: 401 Unauthorized
  end
  deactivate API
```

- `participant X as Label` gives the lifeline a short ID and a readable display name.
- `+` / `-` on arrows auto-activate / deactivate (draws the activation bar).
- `Note over A,B: text` and `Note right of A: text` add context boxes.
- Structured blocks: `alt/else/end`, `opt/end`, `loop/end`, `par/and/end`, `critical/option/end`.
- Arrow syntax: `->>` solid, `-->>` dashed, `-x` cross (rejected), `--)`/`-)` async. These do survive post-processing in sequence diagrams (unlike flowcharts).

### State machines with composite states and forks

```
stateDiagram-v2
  [*] --> Draft
  Draft --> Review : submit
  state Review {
    [*] --> Pending
    Pending --> Approved
    Pending --> Rejected
  }
  Review --> Published : approve
  Review --> Draft : reject
  Published --> [*]
```

- Nest states for hierarchical lifecycles.
- `state Name <<fork>>` / `<<join>>` model parallel paths.
- `state Name <<choice>>` models branching guards.
- `[*]` is the initial/final pseudo-state.

### ER diagrams with full cardinality vocabulary

Cardinality symbols are the richest visual language ER offers. Use the precise form, not just `||--o{`.

```
erDiagram
  USER ||--o{ ORDER : places
  ORDER ||--|{ LINE_ITEM : contains
  LINE_ITEM }o--|| PRODUCT : references
  CATEGORY ||--|{ PRODUCT : "groups"
  USER {
    uuid id PK
    string email
    string name
  }
  ORDER {
    uuid id PK
    uuid user_id FK
    timestamp placed_at
    money total
  }
```

Cardinality reference (left side — mirror on right):

| Symbol | Meaning |
|--------|---------|
| `||` | Exactly one |
| `o|` | Zero or one |
| `|{` | One or more |
| `o{` | Zero or more |

Declare attribute blocks with types and `PK` / `FK` / `UK` markers — the renderer styles these as pill-bordered tables.

### Class diagrams with inheritance and composition

Class diagrams are the native shape for type hierarchies, component APIs, and domain models. The renderer styles member rows, method rows, divider lines, and every relationship marker (inheritance triangle, composition diamond, aggregation open-diamond). Use the full cardinality vocabulary — the line + marker + label together read like a short sentence.

```
classDiagram
  class Animal {
    +String name
    +int age
    +eat()
    +sleep()
  }
  class Dog {
    +String breed
    +bark()
  }
  class Collar {
    +String color
  }
  Animal <|-- Dog : inherits
  Dog "1" *-- "1" Collar : has
```

Relationship syntax (left pointing at right):

| Syntax | Meaning |
|--------|---------|
| `A <|-- B` | B inherits from A (solid, hollow triangle) |
| `A *-- B` | A is composed of B (solid, filled diamond — shared lifetime) |
| `A o-- B` | A aggregates B (solid, hollow diamond — independent lifetime) |
| `A <-- B` | B depends on A (dashed arrow) |
| `A -- B` | Plain association |
| `A .. B` | Dashed association |

Member visibility prefixes: `+` public, `-` private, `#` protected, `~` package. Append `()` to indicate methods. Use `*` after a method for abstract. Use attribute types (`+String name`, `+int count`) — bare names work but the column alignment degrades.

### Gantt charts with task states

Gantt is the right shape for roadmaps and release plans — anything with start/end dates and dependencies. Task-state classes drive the visual weight: `done` is muted, `active` gets an accent stroke, `crit` is filled accent, `milestone` is a solid diamond.

```
gantt
  title Release plan
  dateFormat YYYY-MM-DD
  axisFormat %b %d

  section Design
  Wireframes    :done,   d1, 2026-04-01, 4d
  Review        :active, d2, after d1, 3d

  section Build
  Scaffold      :        b1, 2026-04-08, 4d
  Feature work  :crit,   b2, after b1, 6d
  Launch        :milestone, after b2, 0d
```

- **`section Name`** groups tasks into alternating banded rows.
- **`dateFormat`** sets input format; **`axisFormat`** controls the axis tick labels (`%b %d` → `Apr 08`).
- **Task states** (before the ID): `done`, `active`, `crit`. Omit for the default "planned" bar.
- **Dependencies**: `after <id>` chains tasks; `until <id>` caps them.
- **Milestones**: use the `milestone` state with duration `0d`. They render as an accent diamond at the target date.

Keep sections short (3–6 tasks) — the axis shrinks to fit the full range, so two tasks in April and one in August will compress April into invisibility.

### Timelines for product history

Timeline is right for chronological events without duration — product history, incident post-mortems, research milestones. Sections group related periods; each period can carry multiple events separated by ` : `.

```
timeline
  title Product history
  section 2024
    Q1 : Kickoff : Hiring
    Q2 : Alpha ship
  section 2025
    Q3 : Beta ship
    Q4 : GA launch : 1.0 release
```

- The axis arrow runs horizontally through the middle; sections flank top and bottom.
- Period label (`Q1`) sits above the axis; events below.
- Multiple events on one line use ` : ` as the separator.

Timeline reads most legibly with 2–3 sections and 2–4 periods per section. Past that, switch to a `gantt` (if duration matters) or a bulleted list inside a card (if it doesn't).

### Less-styled types (reach when the shape is right)

- **`journey`** — post-mortem of a UX flow with a `5/3/1` satisfaction score per step. Reads very differently from a flowchart and lands well for product discussion.
- **`mindmap`** — ideal for brainstorm decomposition itself (the skill's namesake). Root in the center, branches radiating outward.
- **`quadrantChart`** — 2×2 trade-off analysis, e.g. `Value vs. Effort`.
- **`gitGraph`** — branching strategy proposals.

These types render with Mermaid's default palette (not the brainstorm tokens), so they look visually distinct from other diagrams on the page. Use them when the shape is genuinely the best fit — don't force a flowchart to avoid them, but be aware of the visual inconsistency.

## Common pitfalls

### No HTML tags in node labels

The flowchart parser rejects `<code>`, `<b>`, `<br>` inside labels, and the renderer scrubs inline `style="…"` on any HTML that does slip into a `foreignObject` label. For multi-line labels, use markdown strings with real newlines (see below).

### Markdown-string labels

Wrap a label in backticks *inside* the double quotes — `"\`…\`"` — to opt into Mermaid's markdown label parser. You get real newlines, `**bold**`, and `_italic_` in a single node:

```
flowchart TD
  A["`**GET** /api/plans
  _Cache: 24h_`"] --> B[Response]
```

This is the only supported way to multi-line or emphasise inside a node. Don't use `<br>` or `\n` — both produce literal text.

### Single-node subgraphs render without chrome

A `subgraph` with exactly one child has its dashed outline and title pill hidden by the renderer (it reads as visual noise for a single node). If you want the group styling, include at least two nodes; otherwise promote the node to a sibling and drop the subgraph.

```
%% No visible grouping — renders as a bare node
subgraph Edge["Edge"]
  CDN([CDN])
end

%% Works — two children get the dashed outline + title pill
subgraph Edge["Edge"]
  CDN([CDN]) --> W[Worker]
end
```

### Quote labels containing special characters

Any label containing parentheses, brackets, pipes, colons, or other syntax characters must be double-quoted:

```
flowchart TD
  A["fn(config)"] --> B["arr[0]"]
```

### No `rgba()` or comma-containing values in classDef

Mermaid parses `classDef` property lists by comma. `rgba(...)` and `rgb(...)` contain commas and break parsing. Irrelevant in practice — you shouldn't be setting colors in `classDef` anyway (they get stripped) — but worth knowing if copying an older classDef.

### Reserved word node IDs

`end`, `default`, `class`, `style`, `graph` cannot be bare IDs. Prefix them:

```
%% BAD
end[Finish] --> next[Continue]

%% GOOD
endNode[Finish] --> nextNode[Continue]
```

### Subgraph `end` keyword

Every `subgraph` must close with a bare `end` on its own line. Forgetting one produces cryptic errors far from the actual problem.

### Sequence diagram messages must be plain text

The text after `:` in a sequence message cannot contain `{}`, `[]`, `<>`, or `&`. The whole diagram silently renders as raw text if it does.

```
%% BAD
A->>B: fetch({ id: 1 })

%% GOOD
A->>B: Fetch user by id
```

### stateDiagram-v2 transition label limits

Transition labels in `stateDiagram-v2` (text after `:`) reject `<br/>`, parentheses, and multiple colons. If you need multi-line or `fn()` labels, switch to `flowchart TD`.

### No spaces in flowchart edge labels

```
%% BAD
A --> |Yes| B

%% GOOD
A -->|Yes| B
```

### Arrow syntax differs per diagram type

| Diagram | Connection |
|---------|------------|
| `flowchart` | `A --> B`, `A -->\|label\| B` |
| `sequenceDiagram` | `A->>B: label`, `A-->>B: label` |
| `stateDiagram-v2` | `A --> B: label` |
| `classDiagram` | `A <\|-- B : inherits`, `A *-- B : has`, `A o-- B : aggregates` |
| `erDiagram` | `A \|\|--o{ B : "has"` |
| `gantt` | dependencies via `after <id>` or `until <id>` on the task row |

### Don't encode meaning in flowchart arrow style

The renderer normalizes `==>`, `-.->`, `--x`, `--o` to solid 1.5px edges. If you need to distinguish primary from optional paths, label the edges (`-->|optional|`) or change the node shape of the optional branch.

## Keeping diagrams renderable

- Target under ~25 nodes per diagram. Split rather than cram.
- The render timeout is 10 seconds — dense diagrams with many cross-edges can hit it. Simpler always wins.
- When a diagram grows complex, two focused diagrams with a one-sentence bridge beat one comprehensive diagram that fails to parse.
