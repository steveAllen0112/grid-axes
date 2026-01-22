# CSS Grid Layout Module Level 4: `grid-axes` Property

## Proposal for WICG/W3C CSS Working Group

**Author:** Steve Allen, Avance Enterprise Solutions
**Date:** October 29, 2025
**Status:** Informal Proposal

## Abstract

This proposal introduces a new `grid-axes` property, to provide complete, declarative control over grid orientation, as well as directional flow on both axes.  This eliminates the need for duplicate CSS definitions when displaying the same logical structure in different orientations, and unlocks the remaining configurations previously unavailable through pure CSS.

## Quick Start

The `grid-axes` property enables:
- **Transpose grids** - Swap rows and columns with `grid-axes: transpose`
- **Reverse flow on either axis** - Control inline and block direction independently
- **No writing-mode changes** - Pure layout transformation without affecting text direction
- **No transform hacks** - Direct declaration; no having to figure out what the end result of the transform is

**Example:**
⍝ TODO

## Motivation

### Problem Statement

CSS Grid Layout offers a plethora of powerful ways to specify grid structure: `grid-template-columns/rows`, `grid-template-areas`, `grid-auto-flow`, named grid lines, `fr` units, `minmax()`, `repeat()`, and more.  However, all of these mechanisms have directionality and orientation baked in at the property naming and specification level. The very names `grid-template-columns` and `grid-template-rows` assume a specific orientation. The ASCII-art syntax of `grid-template-areas` assumes left-to-right, top-to-bottom reading order.  Responsive layouts rely on block-level wrapping logic, making straightforward layout declarations for orientation changes nearly impossible.  None of these mechanisms allow for axis transposition or directional reversal without completely redefining the grid structure.

#### CSS Working Group Acknowledges the Gap

The CSS Working Group has an **open issue (#8529)** specifically requesting table transposition features, demonstrating industry recognition of this problem:

> "Currently one way to do that is to use `writing-mode: vertical-lr` on the table and then `writing-mode: horizontal-tb` on the td and th. That works on Google Chrome, but causes each table row to become 0px tall on Firefox."

The issue describes a common use case: **generating HTML by iterating through objects (logical columns) but needing to display them as properties (visual rows)**. This is particularly relevant for forms where multiple entities share identical attributes (e.g., shortName, longName, age, gender, address). The developer's natural iteration pattern (loop through objects) conflicts with the desired presentation (properties as rows).

Current workarounds using `writing-mode` are fundamentally broken across browsers, and no CSS-only solution exists for true structural transposition. This proposal directly addresses that acknowledged gap.

#### Broader Impact

Current CSS Grid implementations require developers to maintain separate, duplicated CSS definitions when they need to display the same logical structure in both horizontal and vertical orientations without changing the text (writing) mode and direction. This is particularly evident in:

1. **Data tables** (standard tables vs. transposed/pivoted tables) - **CSS WG Issue #8529 use case**
2. **Form generation** (iterate objects, display properties) - **CSS WG Issue #8529 use case**
3. **Navigation components** (horizontal nav bars vs. vertical sidebars)
4. **Stepper/progress indicators** (horizontal steppers vs. vertical steppers)
5. **Timeline components** (horizontal timelines vs. vertical timelines)
6. **Responsive layouts** (wide desktop tables → tall mobile cards)

### Current Workarounds

Developers currently must choose between several unsatisfactory approaches:

| Workaround | Approach | Issues |
|---|---|---|
| **Duplicate CSS** | Write complete, separate grid definitions for each orientation (horizontal + vertical) | Code duplication, maintenance burden, increases bundle size, error-prone synchronization |
| **CSS Transform** | Use `transform: rotate(90deg)` with counter-rotation of children | Breaks layout flow, requires complex nested transforms |
| **JavaScript DOM manipulation** | Dynamically rebuild grid structure via script | Performance overhead, adds complexity, requires framework integration |
| **Grid Template Areas** | Define explicit areas for each orientation variant | Not scalable for dynamic content, requires pre-generation, verbose ASCII-art for many items |
| **`writing-mode` hack** | Change document writing mode to vertical | Affects text rendering globally, breaks i18n, causes unintended side effects in nested content |

### Why Existing `grid-auto-flow` Values Don't Solve This

The existing `grid-auto-flow` values (`row`, `column`, `dense`) control the **placement direction** within the grid, but they don't transpose the **internal structure** of grid items:

- `grid-auto-flow: row` - Items flow left-to-right, wrapping to new rows
- `grid-auto-flow: column` - Items flow top-to-bottom, wrapping to new columns

However, when transposing a layout, the system must:
1. Swap the row and column axes
2. Transpose the internal grid-template structure
3. Maintain the semantic relationship of grid items

**Example showing the limitation:**
⍝ TODO

To truly transpose, the **internal structure** must also swap:
- `grid-template-columns` ↔ `grid-template-rows`
- `grid-column` ↔ `grid-row`
- `justify-*` ↔ `align-*` (conceptually)

**Why `grid-auto-flow` doesn't solve directional reversals:**

`grid-auto-flow` also provides no mechanism for reversing flow direction on either axis:

```css
/* Want: Fill right-to-left, wrap top-to-bottom */
.grid-rtl {
	grid-auto-flow: row;  /* Still fills left-to-right! */
	direction: rtl;        /* Affects text, not grid placement */
}

/* Want: Fill left-to-right, wrap bottom-to-top */
.grid-reverse-wrap {
	grid-auto-flow: row;  /* No way to reverse the wrap direction */
	/* No CSS solution exists */
}
```

The only current workaround is `direction: rtl`, but this:
- Only reverses the inline axis (horizontal in horizontal-tb)
- Affects text rendering and UI element order, not just grid structure
- Cannot reverse the block axis at all
- Creates accessibility and internationalization complications

Additionally, existing properties like `writing-mode` affect the entire document and text rendering, not just the grid layout structure.

## Proposal

### New Property: `grid-axes`

Replace `grid-auto-flow` with a new `grid-axes` property that provides complete orientation and directional control:

```
grid-axes: [<orientation>]? [ <inline-direction> [ <block-direction> ]? ]? [dense]?

<orientation> = normal | transpose | inherit | auto | reset

<inline-direction> = <flow-direction>

<block-direction> = <flow-direction>

<flow-direction> = <logical-direction> | <physical-direction>

<logical-direction> = forward | fwd | f | reverse | rev | r | auto | inherit | reset

<physical-direction> = left-to-right | ltr | lr |
                       right-to-left | rtl | rl |
                       top-to-bottom | ttb | tb |
                       bottom-to-top | btt | bt
```

### Dense

**`dense` (optional keyword):**
- Can be added to any combination for dense packing algorithm
- Carries same meaning as in `grid-auto-flow`

### Logical vs Physical Directions

#### Logical Directions

Logical directions (`forward` and `reverse`) are **relative to the parent grid's coordinate system**, not physical screen directions.

**For top-level grids** (where there is no parent grid), logical directions are relative to the document's `writing-mode` and `direction`:

**In `writing-mode: horizontal-tb` with `direction: ltr` (e.g. English):**
- Inline axis `forward` = left→right (columns)
- Inline axis `reverse` = right→left
- Block axis `forward` = top→bottom (rows)
- Block axis `reverse` = bottom→top

**In `writing-mode: horizontal-tb` with `direction: rtl` (e.g. Arabic):**
- Inline axis `forward` = right→left (columns, follows writing direction)
- Inline axis `reverse` = left→right (opposite of writing direction)
- Block axis `forward` = top→bottom (rows)
- Block axis `reverse` = bottom→top

**In `writing-mode: vertical-rl` (traditional Japanese):**
- Inline axis `forward` = top→bottom
- Inline axis `reverse` = bottom→top
- Block axis `forward` = right→left
- Block axis `reverse` = left→right

**For nested grids**, `forward` and `reverse` remain relative to the parent grid's axes (which may already be transposed or reversed). This creates a composable system where child grids build on parent transformations. Use `grid-axes: reset` to bypass parent transformations and reference the document's writing-mode directly.

This maintains consistency with CSS logical properties and ensures internationalization support.

#### Physical Directions

Physical directions (`left-to-right`, `right-to-left`, `top-to-bottom`, `bottom-to-top`) are **screen-relative** and independent of `writing-mode` or parent grid context.

**Physical direction behavior:**
- `left-to-right` (aliases: `ltr`, `lr`) - Items flow from left edge to right edge of viewport as defined by the screen[^1]
- `right-to-left` (aliases: `rtl`, `rl`) - Items flow from right edge to left edge of viewport as defined by the screen
- `top-to-bottom` (aliases: `ttb`, `tb`) - Items flow from top edge to bottom edge of viewport as defined by the screen
- `bottom-to-top` (aliases: `btt`, `bt`) - Items flow from bottom edge to top edge of viewport as defined by the screen

[^1]: Screens may be rotated in space, or else have their display orientation set, such that visually things look "sideways" or even "upside down".  Whichever way the screen defines as "top/up", "bottom/down", "left", and "right", these keywords will use those same definitions.

**Key characteristics:**
- Physical directions ignore `writing-mode` and `direction` properties
- Useful for layouts that must remain consistent across different writing systems
- Can be mixed with logical directions in the same declaration (e.g., `grid-axes: transpose forward ltr`)[^2]
- Provide explicit control for inherently physical UI patterns (maps, diagrams, coordinate-based layouts)

[^2]: Subject to direction combination validity rules

### Omission Rules and Defaults

The syntax allows omitting values with intelligent defaults:

1. **Orientation omitted** → defaults to `normal`
   ```css
   grid-axes: reverse;           /* = grid-axes: normal reverse forward */
   grid-axes: forward reverse;   /* = grid-axes: normal forward reverse */
   ```

2. **Block axis omitted** → defaults to `forward`
   ```css
   grid-axes: transpose reverse; /* = grid-axes: transpose reverse forward */
   grid-axes: reverse;           /* = grid-axes: normal reverse forward */
   ```

3. **All omitted** → full defaults
   ```css
   grid-axes: auto;              /* = grid-axes: normal forward forward */
   ```

4. **No ambiguity** - Value sets are disjoint:
   - Orientation: `{normal, auto, transpose, inherit, reset}`
   - Direction: `{forward, auto, reverse, inherit, reset}`
   - Modifier: `{dense}`

   Note: `auto`, `inherit`, and `reset` apply based on position in syntax

### Error Handling

Invalid values or combinations cause the entire `grid-axes` declaration to be ignored per standard CSS parsing rules. Examples of invalid declarations:

```css
.grid {
	grid-axes: invalid-keyword;      /* Invalid: unknown keyword */
	grid-axes: transpose transpose;  /* Invalid: duplicate orientation */
	grid-axes: reverse reverse reverse; /* Invalid: three direction values */
	grid-axes: 45deg;                /* Invalid: wrong value type */
}
```

In each case, the entire declaration is discarded and the property retains its previous value (or inherits/defaults as appropriate). This follows standard CSS error handling behavior as specified in CSS Syntax Module Level 3.

#### Invalid Direction Combinations

Declarations are invalid when the computed inline and block directions resolve to the same physical axis (both horizontal or both vertical). This creates nonsensical layouts where items cannot flow in two perpendicular directions.

**Invalid examples:**
```css
/* Both directions resolve to vertical axis */
.grid {
	grid-axes: normal ttb btt;       /* Invalid: inline=top-to-bottom, block=bottom-to-top */
	grid-axes: transpose tb bt;      /* Invalid: both use vertical axis */
}

/* Both directions resolve to horizontal axis */
.grid {
	grid-axes: normal ltr rtl;       /* Invalid: inline=left-to-right, block=right-to-left */
	grid-axes: transpose lr rl;      /* Invalid: both use horizontal axis */
}

/* Logical direction that resolves to same axis as physical direction */
.grid {
	writing-mode: vertical-rl;       /* In this writing mode, forward = top-to-bottom */
	grid-axes: transpose forward tb; /* Invalid: both resolve to vertical axis */
}
```

**Valid examples:**
```css
/* Inline and block use perpendicular axes */
.grid {
	grid-axes: normal ltr ttb;       /* Valid: inline=horizontal, block=vertical */
	grid-axes: transpose tb rl;      /* Valid: inline=vertical, block=horizontal */
	grid-axes: normal rtl btt;       /* Valid: inline=horizontal, block=vertical */
}

/* Logical directions (context-dependent but valid syntax) */
.grid {
	grid-axes: normal forward reverse; /* Valid: perpendicular in standard writing-modes */
	grid-axes: transpose r f;          /* Valid: aliases for reverse forward */
}
```

**Note:** Validation must occur after resolving logical directions to physical axes based on the element's computed `writing-mode` and parent grid context. The browser must detect axis conflicts at computed-value time and treat conflicting declarations as invalid.

### Behavior

When `grid-axes` is applied to a grid container:

1. **Orientation Processing:**
   - `normal`: Use standard row-major grid structure
   - `transpose`: Swap row and column axes

2. **Axis Transposition (when `transpose` specified):**
   - `grid-template-columns` ↔ `grid-template-rows` are logically swapped
   - `grid-column-*` ↔ `grid-row-*` properties transposed for all children
   - `column-gap` ↔ `row-gap` are swapped
   - Named grid lines associated with transposed axis
   - `grid-template-areas` layout is transposed

   **Example of transposed template areas:**
   ```css
   /* Normal: 2 rows × 3 columns */
   .container {
      display: grid;
      grid-template-areas:
         "header header sidebar"
         "main   main   sidebar";
   }

   /* With transpose: effect is AS IF defined as 3 rows × 2 columns */
   .container {
      display: grid;
      grid-axes: transpose;
      grid-template-areas:
         "header header sidebar"
         "main   main   sidebar";
   }
   /* grid-axes: transpose makes the above behave AS IF it were:
      grid-template-areas:
         "header main"
         "header main"
         "sidebar sidebar";
   */
   ```

   **Note:** Mixing explicit `grid-template-columns/rows` with `grid-axes: transpose` is not recommended unless fully understanding the implications, as the existing grid definition properties are inherently "row" and "column" bound, and having their meanings swapped by transpose can be cognitively challenging. However, mixing named `grid-template-areas` with transpose is more intuitive, since the visual ASCII-art layout naturally transposes. The plethora of other grid definition methods becomes confusing when axis swaps are involved, so named template areas are recommended when using transpose.

3. **Direction Application:**
   - Inline axis direction controls primary flow (first dimension filled - the "fill" direction)
   - Block axis direction controls secondary flow (wrapping direction - the "wrap" direction)
   - Both respect parent grid's coordinate system (or `writing-mode`/`direction` for top-level grids)
   - Note: Filling in will feel like writing in normal `forward forward`

4. **Dense Packing (if specified):**
   - Applied after orientation and direction transformations
   - See [Value Definitions: dense keyword](#value-definitions) for complete explanation
   - Note: Dense packing is incompatible with `grid-order`. When `grid-order` is active, the `dense` keyword is ignored.

### What Transpose Does and Does Not Do

| Transpose **DOES** | Transpose **DOES NOT** |
|---|---|
| Swap the grid container's row and column axes | Transpose the internal box model of grid items |
| Transpose `grid-template-columns` ↔ `grid-template-rows` | Affect flexbox or grid layouts inside grid items |
| Transpose `grid-template-areas` layout structure | Rotate or visually transform content |
| Transpose item placement properties (`grid-column` ↔ `grid-row`) | Change text direction or writing mode |
| Swap `column-gap` ↔ `row-gap` | Modify the DOM structure |
| Operate at the grid container level | Update the accessibility tree (visual transformation only) |

**What This Means:**

Each grid item remains a block-level element with its own internal layout. If a grid item has an internal horizontal layout (e.g., a card with left-aligned icon and right-aligned text), transposing the grid container does NOT transpose that internal structure.

**Practical Implications:**

For layouts where grid items need their internal structure to also change orientation:
1. Use CSS custom properties or data attributes to control internal layouts
2. Apply separate responsive rules to grid item internals
3. Structure your HTML to work with block-level grid items
4. Consider whether the grid items themselves need to be grids with `grid-axes: transpose`

**Clean Use Cases:**
- **Tables:** `<tr>` elements automatically bypassed when table has `display: grid`
- **Atomic items:** Cards, images, uniform blocks where internal layout doesn't matter
- **Simple content:** Text blocks, single elements, content without directional internal structure

## Mathematical Foundation

**Note:** This section uses mathematical notation to demonstrate the completeness and rigor of the proposal. Web developers unfamiliar with linear algebra or APL notation can skip directly to [Example Usage](#example-usage) - the mathematical foundation supports but is not required to understand the feature.

### Transpose as Orthogonal Operation

Transpose is **fundamentally different** from directional reversal. In linear algebra terms:

**Reversal** = Reflection (flip along an axis)
**Transpose** = Matrix transposition (swap row/column indices)

These are **orthogonal operations** that can be composed but cannot replace each other.

### APL Notation Reference

Using APL array operations to demonstrate the eight possible grid orientations:

```apl
mat ← 3 3⍴⍳9
⍝ ┌─────┐
⍝ │1 2 3│
⍝ │4 5 6│
⍝ │7 8 9│
⍝ └─────┘
⍉   = transpose operator
⊖   = reverse rows (flip vertical - block axis when normal)
⌽   = reverse columns (flip horizontal - inline axis when normal)
```

| CSS Syntax | APL | Visual Result | Description |
|------------|-----|---------------|-------------|
| `grid-axes: normal` | `mat` | `┌─────┐`<br>`│1 2 3│`<br>`│4 5 6│`<br>`│7 8 9│`<br>`└─────┘` | Default orientation |
| `grid-axes: normal forward reverse` | `⌽mat` | `┌─────┐`<br>`│3 2 1│`<br>`│6 5 4│`<br>`│9 8 7│`<br>`└─────┘` | Horizontal flip |
| `grid-axes: normal reverse` | `⊖mat` | `┌─────┐`<br>`│7 8 9│`<br>`│4 5 6│`<br>`│1 2 3│`<br>`└─────┘` | Vertical flip |
| `grid-axes: normal reverse reverse` | `⊖⌽mat` | `┌─────┐`<br>`│9 8 7│`<br>`│6 5 4│`<br>`│3 2 1│`<br>`└─────┘` | 180° rotation |
| `grid-axes: transpose` | `⍉mat` | `┌─────┐`<br>`│1 4 7│`<br>`│2 5 8│`<br>`│3 6 9│`<br>`└─────┘` | **Transpose** |
| `grid-axes: transpose forward reverse` | `⌽⍉mat` | `┌─────┐`<br>`│7 4 1│`<br>`│8 5 2│`<br>`│9 6 3│`<br>`└─────┘` | 90° CCW |
| `grid-axes: transpose reverse` | `⊖⍉mat` | `┌─────┐`<br>`│3 6 9│`<br>`│2 5 8│`<br>`│1 4 7│`<br>`└─────┘` | 90° CW |
| `grid-axes: transpose reverse reverse` | `⊖⌽⍉mat` | `┌─────┐`<br>`│9 6 3│`<br>`│8 5 2│`<br>`│7 4 1│`<br>`└─────┘` | Transpose + 180° |

**Key mathematical properties:**
- **Reversals are commutative:** Order doesn't matter
```apl
      (⌽∘⊖ ≡ ⊖∘⌽) mat
1
```
- **Transpose is independent:** Cannot achieve `⍉` by any combination of `⊖` and `⌽`
- **Complete coverage:** All 8 orientations achievable with 3 operations

## Example Usage

For comprehensive examples of `grid-axes` usage across various scenarios, see **[Examples Catalog](./examples-catalog.md)**, which includes:

- **Basic Examples** - Simple transpose and direction reversal patterns
- **Atomic Grid Items** - Image galleries and card grids
- **Navigation Components** - Pragmatic HTML navigation with horizontal/vertical variants
- **Writing Mode Mappings** - All 6 combinations of writing-mode + direction
- **Dense Packing** - Masonry layouts with dense packing behavior
- **Responsive Layouts** - Data tables that transpose on mobile
- **Form Layouts** - Directional form layouts with horizontal/vertical modes
- **Timelines** - Internationalized timeline components
- **Magazine Layouts** - Custom flow directions with reversed wrapping
- **Complete Syntax Reference** - Quick reference for all syntax combinations

**Quick Example:**
```css
/* Horizontal gallery */
.gallery {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}

/* Vertical gallery - simply transpose */
.gallery[data-orientation="vertical"] {
	grid-axes: transpose;
}
```

## Related Proposals

**See also:** [CSS Grid: `grid-order` Property for Content-Based Sorting](./grid-order-proposal.md)

This proposal synergizes with the `grid-order` property for content-based sorting:

### `grid-order` Property Overview

The `grid-order` property enables CSS-based sorting of grid items by content values:

```css
tbody {
	display: grid;
	grid-order: 3 numeric desc;  /* Sort by inline axis track 3, numeric, descending */
}
```

**Key features:**
- **Works on any grid container** (tables, card grids, any element with `display: grid`)
- **Zero DOM mutation** (substantially faster than JavaScript sorting)
- **Content-based sorting** via track specifications: `grid-order: <inline-axis> [ | <block-axis> ]`
- **Type-aware** with auto-detection (numeric, text, date, boolean)
- **Multi-level sorting** support (e.g., `grid-order: 3 desc 1 asc`)

### Synergy with `grid-axes: transpose`

`grid-axes` directly affects how `grid-order` works:

```css
/* Normal orientation: sort ROWS by COLUMN values */
tbody {
	display: grid;
	grid-order: 2 desc;  /* Inline axis = columns, sort rows by column 2 */
}

/* Transposed: sort COLUMNS by ROW values */
tbody {
	display: grid;
	grid-axes: transpose;  /* Swaps inline/block axes */
	grid-order: 2 desc;    /* Inline axis = rows, sort columns by row 2 */
}
```

**Key insight:** Track identifiers in `grid-order` reference the **post-transpose** axis structure. The same `grid-order: 2 desc` means "sort by column 2" normally, but "sort by row 2" after transpose.

### Combined Benefits

- **Responsive sortable tables:** Use `grid-axes: transpose` for mobile, maintain `grid-order` sorting
- **Automatic `<tr>` bypassing:** When `display: grid` on tables, `<tr>` elements automatically bypassed
- **Progressive enhancement:** Both features degrade gracefully in older browsers
- **Accessibility preserved:** Visual reordering doesn't affect DOM order or screen readers

## Relationship to Existing CSS Features

### Comparison with `grid-auto-flow`

`grid-axes` is designed as a **replacement and extension** of `grid-auto-flow`:

| Old `grid-auto-flow` | New `grid-axes` Equivalent |
|---------------------|---------------------------|
| `row` | `normal` or `normal forward` |
| `column` | `transpose` |
| `dense` | `normal dense` or `dense` |
| `row dense` | `normal dense` |
| `column dense` | `transpose dense` |

**New capabilities not in `grid-auto-flow`:**
- Explicit transpose operation
- Independent control of both axis directions
- Logical direction support (respects writing-mode)
- Reversals without transpose
- Composable syntax with clear semantics

### Comparison with `writing-mode`

The `writing-mode` property changes text direction and block flow, but it:
- Affects text rendering and reading direction throughout document
- Changes the interpretation of logical properties globally
- Impacts all descendant content, not just grid structure
- Alters scrollbar positions and UI elements

`grid-axes` is purely a layout transformation that:
- Maintains text direction unchanged
- Swaps grid axes without affecting content flow
- Works independently of and respects writing mode
- Scoped to the grid container only

### Comparison with CSS Transforms

**Developer:** "Can't I just use `transform: rotate(90deg)` to transpose a grid?"

**Answer:** No, because CSS transforms provide visual rotation but:
- Rotate the entire element and its content (including text becomes sideways)
- Don't affect layout flow or document structure (element still occupies original space)
- Require counter-rotation of children to maintain readability (complex nesting)
- Break out of document flow (element becomes positioned)
- Break accessibility tree structure (screen readers see original orientation)

`grid-axes` provides:
- Pure layout transposition without visual rotation (text remains readable)
- Maintains all content in natural orientation
- Preserved accessibility tree (screen readers experience logical structure)
- Participation in normal document flow (no positioning issues)
- Semantic structure maintained

**Developer:** "What about `transform: matrix()` to swap axes mathematically?"

**Answer:** Matrix transforms suffer the same issues as rotate - they're visual transformations only. The CSS engine applies them after layout, so:
- Grid structure (tracks, gaps, alignment) remains in original orientation
- Document flow ignores the visual transformation
- Accessibility tree unaffected
- Complex calculations required for responsive behavior
- Cannot selectively transpose grid structure while keeping content orientation

### Comparison with Flexbox `flex-direction`

Flexbox's `flex-direction` provides `row`, `column`, `row-reverse`, and `column-reverse`:

**Similarities:**
- Both control primary axis orientation
- Both provide reversal options
- Both respect writing modes

**Differences:**
- Flexbox is one-dimensional; Grid is two-dimensional
- `flex-direction` changes single axis; `grid-axes` controls both independently
- Grid transpose maintains complex template structures
- Grid supports independent inline/block axis reversal

`grid-axes` extends the flexbox paradigm to the more powerful two-dimensional Grid layout system.

### Comparison with Masonry Layout

**Developer:** "Can't I just use the proposed CSS Grid masonry layout for these use cases?"

**Answer:** No, because masonry layout and `grid-axes` solve fundamentally different problems:

**Masonry layout** (as proposed for CSS Grid Level 3):
- Solves variable-height content packing (Pinterest-style layouts)
- Items flow to fill vertical space efficiently
- One axis uses strict grid tracks, the other uses masonry algorithm
- Purpose: Eliminate gaps in layouts with varying content heights

**`grid-axes`:**
- Solves grid orientation and directional control
- All items follow strict grid structure (both axes)
- Transposes entire grid structure while maintaining alignment
- Purpose: Enable horizontal/vertical variants without duplicate CSS

**They're complementary:**
```css
/* Masonry layout with transposition */
.gallery {
	display: grid;
	grid-template-columns: repeat(4, 1fr);
	masonry-auto-flow: pack;  /* Masonry for vertical spacing */
}

.gallery[data-orientation="vertical"] {
	grid-axes: transpose;  /* Switch to vertical orientation */
	/* Now: strict horizontal tracks, masonry vertical packing */
}
```

Masonry addresses content fitting; `grid-axes` addresses structural orientation. Different tools for different problems.

## Technical Specification

### Formal Syntax

**CSS Value Definition Syntax:**
```
grid-axes = [ <orientation> || <flow-direction> || <flow-direction> ]? dense?

<orientation> = normal | auto | transpose | inherit | reset

<flow-direction> = <logical-direction> | <physical-direction>

<logical-direction> = forward | fwd | f | reverse | rev | r | auto | inherit | reset

<physical-direction> = left-to-right | ltr | lr |
                       right-to-left | rtl | rl |
                       top-to-bottom | ttb | tb |
                       bottom-to-top | btt | bt
```

**Informal notation** (for readability):
```
grid-axes: [<orientation>] [<inline-direction>] [<block-direction>] [dense]?
```

Where:
- `||` means values can appear in any order (CSS Value Definition Syntax)
- `?` means optional
- Values from different production rules are distinguished by position and context
- `dense` keyword can appear anywhere in the value list

### Value Definitions

**`normal`**
- Use standard grid structure (row-major by default)
- No axis transposition
- Default orientation value

**`auto` (orientation context)**
- Alias for `normal`
- Provided for consistency with other CSS properties

**`transpose`**
- Swap row and column axes
- `grid-template-columns` ↔ `grid-template-rows` are logically swapped
- `grid-column-*` ↔ `grid-row-*` properties transposed for all grid items
- `column-gap` ↔ `row-gap` are swapped
- Named grid lines associated with transposed axis
- Alignment properties maintain semantic meaning relative to transposed axes

**`forward`**
- Follow the natural direction established by parent grid (or `writing-mode`/`direction` for top-level grids)
- Default direction value for both axes

**`auto` (direction context)**
- Alias for `forward`
- Provided for consistency with other CSS properties

**`reverse`**
- Flow opposite to the natural direction established by parent grid (or `writing-mode`/`direction` for top-level grids)
- Logical opposite, not physical opposite

**`inherit`**
- Inherit the value from parent element
- Applies to the parameter position where specified

**`reset`**
- Reset to initial value for the parameter position
- `normal` for orientation, `forward` for directions
- For nested grids, `reset` bypasses parent grid transformations and references the document's `writing-mode`/`direction` directly

**`dense`**
- Enable dense packing algorithm
- Attempts to fill holes earlier in the grid with smaller items that come later
- May cause items to appear out of DOM order visually
- Accessibility concern: screen readers and keyboard navigation follow DOM order

### Computed Value

The computed value is the full expansion of specified values with defaults applied:
- Orientation: specified value or `normal`
- Inline axis: specified value or `forward`
- Block axis: specified value or `forward`
- Dense: present or absent

### Initial Value

```css
grid-axes: normal forward forward
```

Equivalent to current `grid-auto-flow: row`.

### Applies To

Grid containers (elements with `display: grid` or `display: inline-grid`)

### Inherited

No

### Interaction with Other Properties

**Grid Template Properties:**
- When `transpose` active, computed values of `grid-template-columns` and `grid-template-rows` internally swapped
- `grid-auto-columns` ↔ `grid-auto-rows` logically swapped
- Named grid lines maintained but associated with transposed axis

**Grid Item Placement:**
- With `transpose`: `grid-column-start/end` values apply to rows, `grid-row-start/end` apply to columns
- With `reverse` on block axis: auto-placement order reversed
- Explicit placement (`grid-area`, `grid-column`, `grid-row`) transposed accordingly
- Auto-placement respects the `order` property: items are placed in `order` value order (not DOM order)
- Items with same `order` value are placed in DOM order relative to each other

**Note:** This represents a behavioral change from `grid-auto-flow`, which ignores the `order` property during auto-placement. This change brings grid auto-placement into consistency with other CSS placement mechanisms (flexbox, positioned elements, explicit grid placement) which all respect `order` values. See [Open Questions](#open-questions) for discussion of this design decision.

**Gap Properties:**
- With `transpose`: `column-gap` ↔ `row-gap` are logically swapped
- The `gap` shorthand is redefined as `gap: [inline-gap] [block-gap]` to align with logical axis terminology
- Gap values themselves not reversed by direction modifiers

**Alignment Properties:**
- `justify-content`, `justify-items`, `justify-self` apply to inline axis (affected by transpose)
- `align-content`, `align-items`, `align-self` apply to block axis (affected by transpose)
- Semantic meaning maintained relative to transposed axes

**Writing Mode Interaction:**
- For top-level grids: `forward` and `reverse` are logical directions relative to `writing-mode` and `direction`
- For nested grids: `forward` and `reverse` are relative to parent grid's coordinate system
- In `vertical-rl` or `vertical-lr`, "row" axis is vertical, "column" axis is horizontal
- Transpose swaps these logical axes, not physical axes

**Subgrid:**
- Child grids with `subgrid` fully inherit the parent's orientation and direction (even if transposed or reversed)
- A child's `grid-axes` declaration changes things relative to the parent grid's axes
- `grid-axes: reset` on a nested grid bypasses parent transformations and references the document's `writing-mode`/`direction` directly

### Animating Grid Flow

The orientation (`normal`/`transpose`) and direction (`forward`/`reverse`) values are discrete and cannot be directly animated. Transitions between layouts would require cross-fade or other animation techniques at the application level.

Possible future extension: Allow transitions with automatic intermediate states.

## Implementation Considerations

### Browser Engine Impact

Implementation would require:

1. **Parser Updates:**
   - Add `grid-axes` property to CSS parser
   - Support value omission and defaults
   - Maintain `grid-auto-flow` for backwards compatibility (alias)

2. **Layout Algorithm Modifications:**
   - Swap axis calculations when `transpose` specified
   - Apply direction reversals to auto-placement algorithm
   - Preserve existing dense packing algorithm
   - **Note:** This feature benefits from decades of work on matrix and array manipulation in mathematical programming systems such as Wolfram Alpha, Mathematica, NumPy, and older implementations like APL and FORTRAN. These systems have solved transpose and reversal operations efficiently, and their techniques inform browser implementations.

3. **Property Computation:**
   - Transpose template properties during computed value calculation
   - Transpose item placement properties for children
   - Swap gap properties

4. **Rendering:**
   - Minimal impact on rendering performance (logical swap during layout)
   - No visual transformations or matrix calculations required
   - Standard grid rendering after layout computation

### Performance Characteristics

Expected performance impact:
- **Minimal runtime cost:** Logical property swap during layout computation phase
- **No transform overhead:** No matrix calculations, no visual transformations
- **Same as standard grid:** Uses existing grid layout algorithms with swapped inputs
- **Memory neutral:** No additional DOM nodes or layout structures required
- **Cache-friendly:** Layout calculations remain localized

### Developer Tools Considerations

Browser DevTools will need to adapt their grid inspection tools to support `grid-axes`:

**Grid Inspector Display:**
- Display computed grid structure after transposition/reversal (post-transform view)
- Show grid line numbers ordered according to the transformed axis directions
- Include visual indicator (e.g., directional arrows with color-coding) showing the current flow configuration, similar to a compass or coordinate system overlay
- Consider toggle option to show pre-transform structure for debugging

**Computed Values:**
- Show post-transpose computed values by default (what actually renders)
- Optional: Provide toggle to see pre-transpose authored values for understanding inheritance

**Visual Indicators:**
- Small legend with arrows indicating inline and block axis directions
- Use accessible, contrast-sensitive colors to map arrows to their semantic meaning
- Position indicators locally near the grid element for clarity
- Add explicit badge when grid is transposed or reversed to emphasize transformation

**Invalid Combination Detection:**

Browser DevTools must surface invalid direction combinations in the Debug Console/Styles panel:

- **Visual indication:** Display invalid `grid-axes` declarations as crossed out or visually disabled (similar to invalid CSS)
- **Alert symbol:** Show warning/error icon adjacent to the invalid property
- **Error explanation:** On hover or click of the alert symbol, display detailed explanation:
  - "Invalid grid-axes: inline and block directions resolve to the same axis"
  - Specify which axis conflict occurred (e.g., "both horizontal" or "both vertical")
  - Show the resolved physical directions that caused the conflict
  - Example: "Invalid: inline resolves to 'top-to-bottom', block resolves to 'bottom-to-top' (both vertical)"

**Example DevTools display:**
```
Styles
.grid {
  grid-axes: normal ttb btt;  ⚠️  [crossed out]
}
```

**Hover tooltip:**
```
Invalid grid-axes declaration
Inline and block directions both resolve to vertical axis:
  inline-direction: top-to-bottom (vertical)
  block-direction: bottom-to-top (vertical)
Grid items cannot flow in two non-perpendicular directions.
```

**Community Input:** DevTools implementation details would benefit from community feedback and browser vendor collaboration. See [Open Questions](#open-questions) for discussion.

### Backward Compatibility

**Graceful Degradation:**
- Unsupporting browsers ignore the `grid-axes` property
- Fallback to `grid-auto-flow` for older browsers
- Progressive enhancement pattern:

```css
.stepper {
	grid-auto-flow: column;  /* Fallback for older browsers */
	grid-axes: transpose;    /* Enhanced version for supporting browsers */
}
```

**Feature Detection:**
```css
@supports (grid-axes: transpose) {
	.stepper[data-orientation="vertical"] {
		grid-axes: transpose;
	}
}
```

**Migration Path:**
- `grid-auto-flow` can be aliased to `grid-axes` internally
- `grid-auto-flow: row` → `grid-axes: normal`
- `grid-auto-flow: column` → `grid-axes: transpose`
- `grid-auto-flow: dense` → `grid-axes: dense`
- Both properties could coexist during transition period

### Browser Support Timeline

Proposed implementation phases:
1. **Phase 1:** Chromium/Blink experimental flag
2. **Phase 2:** Firefox/Gecko development build
3. **Phase 3:** Safari/WebKit technology preview
4. **Phase 4:** Standard release across browsers
5. **Phase 5:** Deprecate `grid-auto-flow` (long-term)

## Open Questions for CSS WG

1. **Property Naming:**
   - Is `grid-axes` the best name, or should it be `grid-orientation-flow`, `grid-layout-flow`, or other?
   - Should transpose be a separate property instead?

2. **Shorthand Behavior:**
   - Should `grid` shorthand include `grid-axes`?
   - Current: `grid: <template-rows> / <template-columns>`
   - Proposed: `grid: <template-rows> / <template-columns> / <grid-axes>`?

3. **Subgrid Inheritance:**
   - Should subgrids automatically inherit parent's transposition?
   - Should there be a way to "un-transpose" a subgrid?

4. **Named Grid Lines:**
   - When transposed, should `[row-start]` become a column line or keep its name?
   - Should there be automatic name transformation rules?

5. **Grid Template Areas:**
   - When transposed, should ASCII-art structure be visually transposed?
   - Example: Does `"a b c"` become three rows or stay as one row?

6. **Animation:**
   - Should grid-axes be animatable with automatic intermediates?
   - What should the intermediate states look like?

7. **Dense Packing Order:**
   - Current proposal: orientation → direction → dense
   - Should dense packing respect or ignore direction reversals?

8. **Interaction with `align-content: space-between` and similar:**
   - How do alignment properties interact with reversed flows?
   - Are there edge cases that need specification?

9. **Developer Tools Implementation:**

Browser DevTools grid inspectors will need to adapt to display transposed and reversed grids. Key questions for implementers and the community:

- **Grid structure display:** Should DevTools show pre-transpose or post-transpose grid structure? (Proposal: post-transpose by default, with optional toggle)
- **Grid line numbering:** How should line numbers be displayed after transposition? (Proposal: ordered according to transformed axes)
- **Visual indicators:** What visual cues should indicate the current flow configuration? (Proposal: directional arrows with color-coding, similar to coordinate system indicators)
- **Computed values:** How should the computed value panel present transposed properties? (Proposal: show post-transpose computed values)

The proposal includes implementation suggestions in [Developer Tools Considerations](#developer-tools-considerations), but community feedback from browser vendors and web developers would strengthen the specification.

10. **Reference Frame Specification (Future Enhancement):**
   - Should there be a `grid-axes-relative-to` property allowing developers to specify layouts using a different writing-mode paradigm than the document's actual writing mode?
   - Use case: Japanese site (`writing-mode: vertical-rl`) where developer wants to think in horizontal-tb terms
   - Current proposal: `grid-axes` is always relative to document's `writing-mode` and `direction`
   - Possible future: `grid-axes-relative-to: horizontal-tb ltr` to use that as reference frame
   - Trade-off: Adds flexibility but increases complexity; defer until demonstrated need emerges

11. **Should `grid-axes: reset` Allow Targeting Specific Ancestor?**

Currently, `grid-axes: reset` on a nested grid bypasses all parent transformations and references the document's `writing-mode`/`direction` directly. Should the spec allow targeting a specific ancestor with syntax like `grid-axes: reset to [selector]`?

**Use case:** Deeply nested grids where you want to reset to a specific ancestor grid's coordinate system rather than all the way to the document root.

**Example:**
```css
.grandparent { grid-axes: transpose; }
.parent { grid-axes: reverse; }
.child { grid-axes: reset to .grandparent; /* Reset to grandparent, not document root */ }
```

**Trade-off:** Adds flexibility but increases complexity. May be unnecessary if the use case is rare.

12. **Should Auto-Placement Respect the `order` Property?**

This proposal specifies that `grid-axes` auto-placement respects the CSS `order` property, placing items in `order` value order rather than DOM order (with DOM order as tie-breaker for items with equal `order` values). This differs from the current `grid-auto-flow` behavior, which ignores the `order` property entirely.

**Rationale for the change:**
- **Consistency with other CSS placement mechanisms:** Flexbox respects `order` for flex item placement. Positioned elements respect `order` for stacking context. Explicit grid placement (via `grid-area`, `grid-column`, `grid-row`) respects `order` when multiple items compete for the same cell.
- **Logical expectation:** If a developer sets `order: 1` on one item and `order: 2` on another, they reasonably expect that ordering to apply during auto-placement.
- **Reduces surprises:** Current `grid-auto-flow` behavior creates an inconsistency where `order` works in some grid contexts (explicit placement conflicts) but not others (auto-placement).

**Alternative:** Maintain `grid-auto-flow` behavior and ignore `order` during auto-placement to avoid breaking change.

**Question for CSS WG:** Should `grid-axes` respect `order` (proposed) or ignore it (current `grid-auto-flow` behavior)?

13. **NB:** Boustrophedon? More like Boustrophedon't.

## Real-World Impact

### Code Reduction Analysis

Components requiring both horizontal and vertical orientations typically require duplicate CSS definitions. With `grid-axes`, the pattern changes from:

**Without `grid-axes`:**
- Full horizontal layout definition
- Full vertical layout definition (duplicated logic with different axis assignments)

**With `grid-axes`:**
- Single base layout definition
- Simple `grid-axes: transpose` for alternate orientation

**Expected benefits:**
- **Substantial reduction** in grid-related CSS for components with horizontal/vertical variants
- **Elimination** of duplicate layout logic
- **Single source of truth** for layout definitions
- **Improved maintainability** through reduced synchronization burden

### Developer Experience Benefits

- **Reduces cognitive load:** One layout definition instead of two
- **Prevents bugs:** No synchronization issues between duplicate definitions
- **Enhances responsiveness:** Easier to create adaptive layouts with media queries
- **Improves accessibility:** Single semantic structure for all orientations
- **Simplifies refactoring:** Change in one place affects all orientations
- **Better code review:** Easier to review single definition than duplicated code
- **Faster development:** Less code to write and test
- **Solves CSS WG Issue #8529:** Author HTML in natural iteration order (objects/columns), display in presentation order (properties/rows) with zero JavaScript

#### Enhancing Conceptual Clarity and Separation of Concerns

The current state of web layout is a mixture of CSS properties and HTML tagging semantics that conflate content flow, orientation, and writing modes. This leads to a "conceptual mess" where developers must resort to fragile hacks (`writing-mode`, `transform`) to achieve desired layouts, with each hack carrying its own set of unintended side effects.

`grid-axes` untangles this by providing simple, orthogonal tools that operate at a higher level of abstraction:

*   **Separation of Concerns:** It allows the HTML author (or a script generating content) to structure the grid in the most logical way for the content itself. The CSS author can then, as a separate and distinct step, control the final visual presentation (`transpose`, `reverse`) without needing to alter the underlying structure. This cleanly separates the semantic structure from the presentational layout.
*   **Predictable Composability:** Because `transpose` (a matrix operation) and `reverse` (a reflection operation) are mathematically independent, their effects are predictable and can be composed without surprising side effects. This is in stark contrast to current workarounds where, for example, `transform` breaks the accessibility tree and `writing-mode` affects text rendering.
*   **Empowerment:** By providing these clear tools, `grid-axes` empowers developers and designers to reason about layout in a way that makes sense for their role. The developer can focus on a logical content structure, while the designer has full power to orient and flow that content into its final position on the screen.

### Form Generation Use Case (CSS WG Issue #8529)

**Problem:** When editing multiple entities with identical attributes, developers naturally iterate through objects (columns) but need to display properties as rows.

**Example scenario:** Comparing three people:
```javascript
const people = [
	{ shortName: "Alice", longName: "Alice Smith", age: 28, gender: "F", address: "123 Main St" },
	{ shortName: "Bob", longName: "Bob Johnson", age: 35, gender: "M", address: "456 Oak Ave" },
	{ shortName: "Carol", longName: "Carol Williams", age: 42, gender: "F", address: "789 Elm Dr" }
];
```

**Natural HTML generation** (iterate objects):
```html
<div class="comparison" style="display: grid;">
	<div class="person">
		<div class="shortName">Alice</div>
		<div class="longName">Alice Smith</div>
		<div class="age">28</div>
		<div class="gender">F</div>
		<div class="address">123 Main St</div>
	</div>
	<div class="person">
		<div class="shortName">Bob</div>
		<div class="longName">Bob Johnson</div>
		<div class="age">35</div>
		<div class="gender">M</div>
		<div class="address">456 Oak Ave</div>
	</div>
	<div class="person">
		<div class="shortName">Carol</div>
		<div class="longName">Carol Williams</div>
		<div class="age">42</div>
		<div class="gender">F</div>
		<div class="address">789 Elm Dr</div>
	</div>
</div>
```

**Desired presentation** (properties as rows):
```
| Property   | Alice         | Bob          | Carol         |
|------------|---------------|--------------|---------------|
| shortName  | Alice         | Bob          | Carol         |
| longName   | Alice Smith   | Bob Johnson  | Carol Williams|
| age        | 28            | 35           | 42            |
| gender     | F             | M            | F             |
| address    | 123 Main St   | 456 Oak Ave  | 789 Elm Dr    |
```

**Solution with `grid-axes: transpose`:**
```css
.comparison {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	grid-axes: transpose;  /* Visual rows become visual columns, vice versa */
}
```

**Result:** HTML authored in natural iteration order (column-first) displays in desired presentation (row-first) with zero JavaScript and no browser compatibility issues.

### Performance Benefits

- **Smaller CSS bundles:** Less duplicate code to download
- **Faster parsing:** Fewer rules for browser to process
- **Better compression:** Duplicate code compresses poorly
- **Reduced specificity wars:** Single set of selectors instead of two
- **Memory savings:** Fewer style rules in CSSOM
- **Improved caching:** Smaller stylesheets cached more effectively

### Accessibility Improvements

- **Consistent structure:** Same semantic HTML for all orientations
- **Screen reader friendly:** No transform hacks breaking accessibility tree
- **Keyboard navigation:** Logical tab order maintained across orientations
- **Focus management:** Focus indicators work correctly without transform issues
- **ARIA compatibility:** ARIA properties remain valid across orientations

### Internationalization Support

- **RTL support:** `forward`/`reverse` respect `direction: rtl` automatically
- **Vertical writing:** Works with `writing-mode: vertical-rl` and `vertical-lr`
- **Logical directions:** No hardcoded physical directions breaking i18n
- **Bidirectional text:** Maintains proper text flow in mixed-direction content
- **Cultural adaptation:** Easy to adapt layouts for different reading directions

## Prior Art

### CSS Working Group Recognition

**CSS WG Issue #8529 - Table Transposition Request:**

The CSS Working Group has documented this need in an open issue requesting table transposition features. Key points from the discussion:

**Problem Statement:**
> "Currently one way to do that is to use `writing-mode: vertical-lr` on the table... That works on Google Chrome, but causes each table row to become 0px tall on Firefox."

**Use Case:**
Editing multiple entities with identical attributes where the developer's iteration pattern (looping through objects/columns) conflicts with desired presentation (properties as rows). Example: comparing multiple people with properties like shortName, longName, age, gender, address.

**Proposed Solutions Discussed:**
1. Add transposition keyword to `table-layout` property
2. Introduce new dedicated CSS property for table transposition

**Technical Considerations:**
- Tab Atkins Jr. suggested: "Assign each cell to an area per normal, then transpose the areas"
- Treat transposition as post-assignment step
- Rowspan/colspan behavior requires careful specification
- Unlike Grid/Flexbox, table layout lacks inherent symmetry

**Status:** Open issue, labeled for css-tables-3 and css-tables-4 specifications

**Why This Proposal Solves It:**
- Grid-based approach more flexible than table-specific solution
- Avoids complexity of table-specific features (`colspan`, `rowspan`)
- Grid's symmetric nature makes transpose natural
- Works on any grid container, not just tables
- Enables responsive transposition (desktop horizontal → mobile vertical)

### Similar Features in Other Technologies

**Flexbox `flex-direction`:**
- Provides `row`, `column`, `row-reverse`, `column-reverse`
- Demonstrates demand for axis control at CSS level
- One-dimensional analog to proposed two-dimensional grid control
- Widely adopted and understood by developers

**CSS Writing Modes:**
- Provides `horizontal-tb`, `vertical-rl`, `vertical-lr`
- Shows precedent for axis manipulation in CSS
- Affects entire document tree, not scoped to layout
- Demonstrates logical vs physical property patterns
- **Note:** Writing-mode rotates visual presentation but doesn't transpose structure

**CSS Transforms:**
- `rotate()`, `scale()`, `matrix()` provide visual transformation
- Developers frequently attempt to use for layout transposition (incorrectly)
- Demonstrates need for proper layout-level solution

**APL Array Operations:**
- `⍉` transpose, `⊖` reverse rows, `⌽` reverse columns
- Mathematical foundation for orthogonal operations
- Composition rules clear and well-understood
- Demonstrates completeness of proposed approach

**SVG `transform`:**
- Includes matrix transformations for graphics
- Visual only, not applicable to CSS layout flow
- Shows limitations of transform approach for layout

**Grid Systems in Design Tools:**
- Figma, Sketch, Adobe XD all support axis flipping
- Designer expectation that CSS should support this
- Common design pattern across multiple platforms

### Evidence of Need

Developers regularly encounter the need for orientation-switching layouts:
- Articles and tutorials document workarounds for horizontal/vertical component variants
- Design system repositories show implementations of orientation-aware components
- CSS Working Group discussions have touched on table transposition and grid orientation
- Conference presentations address grid orientation patterns and their limitations
- Numerous blog posts demonstrate the complexity of current workaround approaches

## Conclusion

The `grid-axes` property would:

1. **Reduce code duplication substantially** for components with orientation variants
2. **Improve maintainability** by providing single source of truth for layouts
3. **Enable new responsive patterns** for tables, forms, and complex layouts
4. **Align with existing CSS paradigms** (similar to `flex-direction` for flexbox)
5. **Maintain performance** with minimal browser engine impact
6. **Enhance developer experience** by solving a common, real-world problem
7. **Support internationalization** through logical direction properties
8. **Preserve accessibility** by avoiding transform hacks
9. **Provide mathematical foundation** with clear composition rules
10. **Complete the grid specification** with missing directional controls

This proposal addresses a genuine gap in the CSS Grid specification that currently forces developers to choose between code duplication, transform hacks, or JavaScript solutions. The mathematical foundation (transpose as orthogonal to reversals) provides clear semantics and complete coverage of all orientation needs. The proposal is ready for CSS Working Group consideration for inclusion in CSS Grid Layout Module Level 4.

## References

- CSS Grid Layout Module Level 2: https://www.w3.org/TR/css-grid-2/
- CSS Grid Layout Module Level 3: https://drafts.csswg.org/css-grid-3/
- CSS Box Alignment Module Level 3: https://www.w3.org/TR/css-align-3/
- CSS Writing Modes Level 4: https://www.w3.org/TR/css-writing-modes-4/
- CSS Logical Properties Level 1: https://www.w3.org/TR/css-logical-1/
- Flexbox Specification: https://www.w3.org/TR/css-flexbox-1/
- CSS Transforms Module Level 2: https://www.w3.org/TR/css-transforms-2/
- **CSS WG Issue #8529 - Table Transposition:** https://github.com/w3c/csswg-drafts/issues/8529

## Appendices

See separate files for detailed supplementary materials:

- **[Appendix A: Complete Syntax Examples](./appendix-a-syntax-examples.md)** - Comprehensive syntax reference with all possible combinations
- **[Appendix B: Real-World Examples](./appendix-b-real-world-examples.md)** - Extended production-ready examples and implementation patterns
- **[Appendix C: Migration Guide](./appendix-c-migration-guide.md)** - Detailed migration path from `grid-auto-flow` to `grid-axes`

## Submission Information

**Proposed submission to:**
- Web Incubator Community Group (WICG): https://github.com/WICG/proposals
- CSS Working Group (CSSWG): https://github.com/w3c/csswg-drafts/issues

**Discussion forum:**
- To be created upon submission to CSS Working Group

**Implementation interest requested from:**
- Chromium/Blink team
- Firefox/Gecko team
- Safari/WebKit team

**Related specifications:**
- CSS Grid Layout Module Level 3
- CSS Grid Layout Module Level 4 (future)
- CSS Logical Properties and Values Level 1

**Author contact:**
- Steve Allen, Avance Enterprise Solutions
- Available for clarification and implementation guidance


### **Appendix D: Longhand Properties and Shorthand Definition**

To address concerns about the complexity of the `grid-axes` property and to follow standard CSS design patterns (e.g., `background`, `font`, `margin`), `grid-axes` can be defined as a shorthand property. This section specifies the proposed longhand properties that `grid-axes` would set.

This approach offers developers granular control over individual aspects of the grid's orientation and flow, while the `grid-axes` shorthand provides a convenient and expressive syntax for the common cases where multiple aspects are set at once.

#### New Property: `grid-orientation`

*   **Purpose:** Controls the fundamental orientation of the grid's axes.
*   **Values:** `normal | transpose`
*   **Initial Value:** `normal`
*   **Applies To:** Grid containers
*   **Inherited:** No

This property handles the core transposition logic, swapping the meaning of the row and column axes.

#### New Property: `grid-inline-flow`

*   **Purpose:** Controls the directional flow of auto-placed items along the inline (fill) axis.
*   **Values:** `<flow-direction>` (i.e., `forward`, `reverse`, `ltr`, `rtl`, etc., as defined in the main proposal)
*   **Initial Value:** `forward`
*   **Applies To:** Grid containers
*   **Inherited:** No

#### New Property: `grid-block-flow`

*   **Purpose:** Controls the directional flow of auto-placed items along the block (wrap) axis.
*   **Values:** `<flow-direction>`
*   **Initial Value:** `forward`
*   **Applies To:** Grid containers
*   **Inherited:** No

#### New Property: `grid-packing`

*   **Purpose:** Controls the item packing algorithm.
*   **Values:** `normal | dense`
*   **Initial Value:** `normal`
*   **Applies To:** Grid containers
*   **Inherited:** No

This property isolates control of the dense packing algorithm, replacing the `dense` keyword.

#### `grid-axes` as a Shorthand

The `grid-axes` property would serve as a shorthand for setting these four longhand properties.

**Shorthand Mapping:**

When values are specified in the `grid-axes` shorthand:
*   An `<orientation>` value (e.g., `transpose`) sets `grid-orientation`.
*   The first `<flow-direction>` value sets `grid-inline-flow`.
*   The second `<flow-direction>` value sets `grid-block-flow`.
*   The `dense` keyword sets `grid-packing: dense`.
*   Any omitted part of the shorthand sets the corresponding longhand property to its initial value.

**Example:**

The declaration `grid-axes: transpose reverse dense;` would be equivalent to:

```css
grid-orientation: transpose;
grid-inline-flow: reverse;
grid-block-flow: forward;  /* Set to its initial value */
grid-packing: dense;
```
