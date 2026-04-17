# Brainstorm Design Tokens Reference

Authoritative design system reference for the brainstorm skill. All tokens map to CSS custom properties defined in `brainstorm-styles.css` (prefixed `--bs-`). The renderer is a React markdown pipeline -- NOT raw HTML -- so all styling comes from CSS classes applied to GFM/directive output.

Source CSS: `apps/desktop/src/renderer/components/brainstorm/brainstorm-styles.css`

---

## Font stacks

Three font families are used. Fonts are loaded via `@fontsource-variable/literata` (CSS import) and system-installed Geist / Geist Mono.

| Token | Stack | Usage |
|-------|-------|-------|
| `--font-display` | `"Literata Variable", "Literata", serif` | h1, h2 |
| `--font-body` | `"Geist Variable", "Geist", sans-serif` | h3, body text |
| `--font-code` | `"Geist Mono", monospace` | h4, th, callout titles, code, diagrams |

### Font usage by element

| Element | Font | Weight | Size | Line-height |
|---------|------|--------|------|-------------|
| h1 | Literata | 600 | 32px | 1.2 |
| h2 | Literata | 600 | 24px | 1.3 |
| h3 | Geist | 600 | 14px | 1.4 |
| h4 | Geist Mono | 500 | 12px | -- |
| Body text | inherit (Geist) | 400 | 16px | 1.6 |
| Table header (th) | Geist Mono | 500 | 12px | 20px |
| Table body (td) | inherit | 400 | 14px | 24px |
| Code (inline) | Geist Mono | 400 | 13px | -- |
| Code block (pre) | Geist Mono | 400 | 12px | -- |
| Callout title | Geist Mono | 700 | 12px | 16px |
| Callout body | inherit | 400 | 14px | 22px |
| Card title | inherit | 500 | 14px | 1.4 |
| Card body | inherit | 400 | 14px | 22px |
| Label pill | inherit | 400 | 11px | -- |

---

## Color palette

### Semantic surface tokens (light theme)

```css
--bs-bg-app: #ffffff;
--bs-surface-1: #f5f5f5;     /* thead, note backgrounds */
--bs-surface-2: #fafafa;     /* table bg, code bg, diagram bg */
--bs-surface-3: #efefef;     /* inline code bg */
--bs-border: #e0e5e3;        /* table/card borders, td bottom border */
--bs-border-strong: #ccd0ce; /* th bottom border, diagram node strokes */
--bs-text-body: #070808;     /* primary text */
--bs-text-heading: #434343;  /* headings, th text */
--bs-text-muted: #a6adaa;    /* secondary text, gutter icons */
```

### Interactive and accent

```css
--bs-accent-blue: #0d74c5;   /* comment highlight, active indicators */
```

### Status colors

Used by callout blocks:

| Type | Accent | Background (light) | Background (dark) |
|------|--------|--------------------|--------------------|
| info | `#0d74c5` | `rgba(13,116,197,0.06)` | `rgba(13,116,197,0.1)` |
| warning | `#e67e22` | `rgba(230,126,34,0.06)` | `rgba(230,126,34,0.1)` |
| decision | `#359e66` | `rgba(53,158,102,0.06)` | `rgba(53,158,102,0.1)` |
| question | `#8b5cf6` | `rgba(139,92,246,0.06)` | `rgba(139,92,246,0.1)` |

### Label colors

Five label color pairs (background + text), used by `:label[Text]{color="variant"}`:

| Variant | Light bg | Light text | Dark bg | Dark text |
|---------|----------|------------|---------|-----------|
| blue | `#e8f4fd` | `#0d74c5` | `rgba(13,116,197,0.12)` | `#4da3e0` |
| green | `#e6f5ec` | `#359e66` | `rgba(53,158,102,0.12)` | `#5cc98a` |
| orange | `#fef0e0` | `#e67e22` | `rgba(230,126,34,0.12)` | `#f0a050` |
| purple | `#f0e8ff` | `#8b5cf6` | `rgba(139,92,246,0.12)` | `#a78bfa` |
| red | `#fde8e8` | `#dc2626` | `rgba(220,38,38,0.12)` | `#f87171` |

### Filetree annotation colors

| Annotation | Light | Dark |
|------------|-------|------|
| Directory | `#0d74c5` | `#4da3e0` |
| New file | `#359e66` | `#5cc98a` |
| Modified file | `#e67e22` | `#f0a050` |

### Syntax highlighting tokens

Code blocks use Shiki with a custom theme. All token colors are drawn from the existing palette:

| Token | Scope | Light | Dark |
|-------|-------|-------|------|
| `--bs-syntax-comment` | Comments | `#a6adaa` | `#666666` |
| `--bs-syntax-keyword` | Keywords, storage | `#8b5cf6` | `#a78bfa` |
| `--bs-syntax-string` | Strings, constants | `#359e66` | `#5cc98a` |
| `--bs-syntax-function` | Function names | `#0d74c5` | `#4da3e0` |
| `--bs-syntax-number` | Numbers | `#e67e22` | `#f0a050` |
| `--bs-syntax-type` | Types, classes | `#dc2626` | `#f87171` |
| `--bs-syntax-punctuation` | Punctuation, operators | `#a6adaa` | `#666666` |
| `--bs-syntax-property` | Object keys | `#070808` | `#d0d0d0` |

### Dark theme override

All `--bs-*` tokens are redefined under `.dark .brainstorm-content`:

```css
--bs-bg-app: #070808;
--bs-surface-1: #131311;
--bs-surface-2: #1b1b18;
--bs-surface-3: #20201c;
--bs-border: rgba(255, 255, 255, 0.1);
--bs-border-strong: rgba(255, 255, 255, 0.18);
--bs-text-body: #d0d0d0;
--bs-text-heading: #e0e0e0;
--bs-text-muted: #666666;
```

---

## Spacing scale

The design uses a 4px grid. Key spacing values:

| Token | Value | Usage |
|-------|-------|-------|
| `4px` | -- | Inline code padding (2px 6px) |
| `8px` | -- | h4 margin-bottom, th padding (8px 16px) |
| `12px` | -- | h3/callout margin-bottom, td padding (12px 16px), h2 padding-bottom |
| `16px` | -- | Pre/card/callout padding, table padding |
| `24px` | -- | h1/h2 margin-bottom, cluster padding |
| `64px` | -- | h2 margin-top |

Layout constraint: brainstorm content is max-width `48rem` (`max-w-3xl`), centered with `mx-auto`.

---

## Common component styles

### Tables

```css
.brainstorm-content table {
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 5px;
  overflow: hidden;
  width: 100%;
  font-size: 14px;
  line-height: 24px;
  background: var(--bs-surface-2);
  border: 1px solid var(--bs-border);
  color: var(--bs-text-body);
}
```

- `thead tr`: background `var(--bs-surface-1)`
- `th`: Geist Mono 12px/20px, weight 500, uppercase, letter-spacing 0.02em, padding 8px 16px
- `td`: padding 12px 16px, border-bottom 1px solid `var(--bs-border)`, vertical-align top
- `tr:last-child td`: no border-bottom
- No alternating row colors, no hover effects

### Code blocks

```css
pre { background: var(--bs-surface-2); font-family: "Geist Mono"; font-size: 12px; padding: 16px; }
code:not(pre code) { font-size: 13px; background: var(--bs-surface-3); border-radius: 4px; padding: 2px 6px; }
```

### Callout blocks

Rendered by `CalloutBlock.tsx` from `:::callout{type="info"}` directives.

```css
.bs-callout { padding: 16px 17px; border-radius: 6px; border-left: 3px solid var(--bs-callout-accent); }
.bs-callout__title { Geist Mono 12px/16px, weight 700, uppercase, margin-bottom: 12px; }
.bs-callout__body { 14px/22px; }
```

Four variants: `--info`, `--warning`, `--decision`, `--question` (see status colors above).

### Card blocks

Rendered by `CardBlock.tsx` from `:::card{title="..."}` directives.

```css
.bs-card { background: var(--bs-surface-2); border: 1px solid var(--bs-border); border-radius: 8px; padding: 16px; }
.bs-card__title { 14px, weight 500; }
.bs-card__body { 14px/22px; }
```

### Labels (inline pills)

Rendered by `LabelPill.tsx` from `:label[Text]{color="variant"}` directives. Font size 11px, no explicit weight (inherits 400). Uses `--bs-label-{color}-bg` and `--bs-label-{color}-text` tokens.

### File trees

Rendered by `FiletreeBlock.tsx` from ` ```filetree ` code blocks. Annotation colors use `--bs-filetree-dir`, `--bs-filetree-new`, `--bs-filetree-modified` tokens.

### Task lists (GFM checkboxes)

GFM task lists (`- [ ]` / `- [x]`) render as `.contains-task-list` with `.task-list-item` children. The checkbox pseudo-elements use:

- Unchecked: rounded border, transparent fill
- Checked: accent-blue fill with white checkmark
- Done state: text gets `text-decoration: line-through; opacity: 0.6`

### Diagrams (Mermaid)

Rendered by `MermaidBlock.tsx` from ` ```mermaid ` code blocks. Key styling:

- Container: padding 16px, background `var(--bs-surface-2)`, border 0.5px solid `var(--bs-border)`, border-radius 6px
- All SVG text: Geist Mono 14px 400
- Node shapes: fill `bgApp`, stroke `borderStrong`, stroke-width 1, rx/ry 8
- Clusters: dashed border, compact-fitted to child nodes, title pills positioned left
- ER entities: header boxes `surface1`, attribute rows `bgApp`, dividers `border`
- Edges: label backgrounds `surface2`, arrowheads `borderStrong`
- Theme variables are set in `LIGHT_THEME` / `DARK_THEME` constants
- SVG post-processing in `postProcessMermaidSvg.ts` handles styling that themeVariables cannot reach

### Comment gutter

- Block hover: shows `+` button at right edge of content area
- Existing comments: speech bubble icon in left gutter at comment anchor position
- Active comment: 2.5px solid accent-blue left border on the anchored block
- Draft comment: 2.5px solid 50% opacity accent-blue left border

---

## Architecture notes

- **Rendering pipeline**: Markdown -> remark (with `remarkDirective`, `remarkFpDirectives`, `remarkBlockKeys`) -> React components
- **Custom directives**: `:::callout`, `:::card`, `:label`, `::comment-ref` -- handled by component overrides in `BrainstormDetail.tsx`
- **Code block routing**: `language-mermaid` -> `MermaidBlock`, `language-filetree` -> `FiletreeBlock`, everything else -> default `<code>`
- **Theme**: `.dark` class on ancestor toggles dark mode via CSS variable redefinition
- **CSS prefix**: All brainstorm tokens use `--bs-` prefix to avoid collision with app-level tokens
- **No inline styles in markdown**: The skill produces only content (markdown + directives). Never generate CSS, HTML, or style attributes.
