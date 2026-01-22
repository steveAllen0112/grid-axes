# CSS Grid `grid-flow` Property: Examples Catalog

This catalog provides comprehensive examples of the `grid-flow` property usage across various scenarios.

## Table of Contents

1. [Basic Examples](#basic-examples)
2. [Aliases and Physical Directions](#aliases-and-physical-directions)
3. [Atomic Grid Items](#atomic-grid-items)
4. [Navigation Components](#navigation-components)
5. [Card Grids](#card-grids)
6. [Writing Mode Mappings](#writing-mode-mappings)
7. [Dense Packing](#dense-packing)
8. [Responsive Layouts](#responsive-layouts)
9. [Form Layouts](#form-layouts)
10. [Timelines](#timelines)
11. [Magazine Layouts](#magazine-layouts)
12. [Complete Syntax Reference](#complete-syntax-reference)

---

## Basic Examples

### Simple Transpose
```css
.grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
}

.grid[data-orientation="vertical"] {
	grid-flow: transpose;
}
```

### Direction Reversal
```css
/* Bottom-to-top flow */
.grid-reversed {
	grid-flow: reverse;
}

/* Right-to-left flow */
.grid-rtl {
	grid-flow: forward reverse;
}
```

---

## Aliases and Physical Directions

### Using Direction Aliases
```css
/* Verbose form */
.grid-verbose {
	grid-flow: transpose reverse forward;
}

/* Using aliases for brevity */
.grid-concise {
	grid-flow: transpose r f;  /* Same as above */
}

/* Short aliases */
.grid-ultra-short {
	grid-flow: transpose r;  /* transpose reverse forward */
}
```

### Physical Directions for Screen-Relative Layouts
```css
/* Map overlay - always left-to-right, top-to-bottom regardless of locale */
.map-grid {
	grid-flow: normal ltr ttb;
}

/* Diagram with bottom-up flow */
.org-chart {
	grid-flow: normal ltr btt;  /* Left-to-right, bottom-to-top */
}

/* Right-to-left physical flow */
.timeline-rtl {
	grid-flow: transpose rtl tb;  /* Transposed, right-to-left inline, top-to-bottom block */
}
```

### Mixing Logical and Physical Directions
```css
/* Logical inline, physical block */
.hybrid-grid {
	grid-flow: normal forward tb;  /* Logical forward, physical top-to-bottom */
}

/* Physical inline, logical block */
.mixed-grid {
	grid-flow: transpose lr reverse;  /* Physical left-to-right, logical reverse */
}
```

### Short Aliases for Physical Directions
```css
/* Using short aliases */
.compact-map {
	grid-flow: normal lr tb;  /* Same as ltr ttb */
}

.compact-chart {
	grid-flow: transpose rl bt;  /* Same as rtl btt */
}
```

### Cross-Cultural Consistency
```css
/* Ensure consistent physical layout across writing modes */
.data-visualization {
	writing-mode: vertical-rl;  /* Japanese vertical text */
	grid-flow: normal ltr ttb;   /* But grid always horizontal */
}

/* Same visual layout in RTL context */
html[dir="rtl"] .data-visualization {
	grid-flow: normal ltr ttb;  /* Physical directions ignore dir attribute */
}
```

### Invalid Combinations (Will be ignored)
```css
/* Both directions on same axis - INVALID */
.invalid-vertical {
	grid-flow: normal ttb btt;  /* Invalid: both vertical */
}

.invalid-horizontal {
	grid-flow: transpose ltr rtl;  /* Invalid: both horizontal */
}

/* These will be crossed out in DevTools with error explanation */
```

---

## Atomic Grid Items

### Image Gallery
```css
/* Horizontal gallery */
.gallery {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
	gap: var(--space-md);
}

/* Vertical gallery */
.gallery[data-orientation="vertical"] {
	grid-flow: transpose;
}
```

---

## Navigation Components

### Pragmatic HTML Navigation
```html
<!-- Pragmatic: <nav> with direct children (no <ul><li> bloat) -->
<nav class="main-nav">
	<a href="/">Home</a>
	<a href="/about">About</a>
	<a href="/contact">Contact</a>
</nav>
```

```css
/* Horizontal navigation */
.main-nav {
	display: grid;
	grid-auto-flow: column;
	gap: var(--space-md);
}

/* Vertical navigation */
.main-nav[data-orientation="vertical"] {
	grid-flow: transpose;
}
```

**Note:** The `<nav>` landmark provides semantic meaning without requiring `<ul><li>` wrapper structure. This pragmatic approach aligns with the web development philosophy of doing what works.

---

## Card Grids

### Product Cards
```css
/* Horizontal card layout */
.product-grid {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
	gap: var(--space-lg);
}

.product-card {
	border: 1px solid var(--border-color);
	border-radius: 8px;
	padding: var(--space-md);
}

/* Vertical card layout for narrow sidebars */
.product-grid[data-orientation="vertical"] {
	grid-flow: transpose;
}
```

---

## Writing Mode Mappings

Complete mapping of all `writing-mode` + `direction` combinations to `grid-flow`:

```css
/* Assumes writing-mode: horizontal-tb unless noted */

/* 1. horizontal-tb + direction: ltr (default) */
.grid-ht-ltr {
	grid-flow: normal;
}

/* 2. horizontal-tb + direction: rtl */
.grid-ht-rtl {
	grid-flow: forward reverse;
}

/* 3. vertical-lr + direction: ltr */
.grid-vlr-ltr {
	grid-flow: transpose;
}

/* 4. vertical-lr + direction: rtl */
.grid-vlr-rtl {
	grid-flow: transpose reverse;
}

/* 5. vertical-rl + direction: ltr */
.grid-vrl-ltr {
	grid-flow: transpose forward reverse;
}

/* 6. vertical-rl + direction: rtl */
.grid-vrl-rtl {
	grid-flow: transpose reverse reverse;
}

/* Additional combination not available with writing-mode + direction */
.grid-extra {
	grid-flow: reverse;  /* Bottom→top, left→right */
}
```

**Note:** `grid-flow` operates purely on layout structure, independent of text rendering. This allows control of grid item placement without affecting text direction or readability.

---

## Dense Packing

See [Value Definitions: dense keyword](../grid-flow-proposal.md#value-definitions) for complete explanation of dense packing behavior.

The `dense` keyword enables backfilling algorithm that fills earlier gaps in the grid. The packing algorithm respects the transposed/reversed axes - it fills in the order defined by `grid-flow`.

### Normal vs. Transpose Dense Comparison

**Normal Dense (horizontal filling, vertical wrapping):**
```css
.masonry-layout {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	grid-auto-rows: 100px;
	grid-flow: normal dense;
}

/* Items fill left→right, wrap top→bottom
 * Dense packing fills gaps by moving later items earlier
 * Visual result:
 * ┌─────┬─────┬─────┐
 * │  1  │  2  │  4  │  ← Item 4 backfills gap from large item 3
 * ├─────┼─────┼─────┤
 * │  3  │  3  │  5  │
 * └─────┴─────┴─────┘
 */
```

**Transpose Dense (vertical filling, horizontal wrapping):**
```css
.masonry-vertical {
	display: grid;
	grid-template-rows: repeat(3, 1fr);
	grid-auto-columns: 100px;
	grid-flow: transpose dense;
}

/* Items fill top→bottom, wrap left→right
 * Dense packing fills gaps in VERTICAL direction
 * Visual result:
 * ┌─────┬─────┬─────┐
 * │  1  │  3  │  5  │
 * ├─────┼─────┼─────┤
 * │  2  │  3  │  6  │
 * ├─────┼─────┼─────┤
 * │  4  │  7  │  8  │  ← Item 4 backfills after item 2
 * └─────┴─────┴─────┘
 */
```

**Key difference:** Dense packing follows the inline axis direction. Normal dense backfills horizontally, transpose dense backfills vertically.

### Dense with Directional Reversals

```css
/* Dense packing with reversed wrap direction */
.magazine-grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	grid-flow: normal forward reverse dense;
	/* Fill: left→right
	 * Wrap: bottom→top (reversed block axis)
	 * Dense: backfills left→right within each row
	 */
}

/* Dense packing with reversed inline direction */
.rtl-magazine {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	grid-flow: normal reverse forward dense;
	/* Fill: right→left (reversed inline axis)
	 * Wrap: top→bottom
	 * Dense: backfills right→left within each row
	 */
}

/* Dense packing with transpose and reversal */
.vertical-magazine {
	display: grid;
	grid-template-rows: repeat(4, 1fr);
	grid-flow: transpose reverse forward dense;
	/* Fill: bottom→top (transposed + reversed inline axis)
	 * Wrap: left→right
	 * Dense: backfills bottom→top within each column
	 */
}
```

**Important:** The dense packing algorithm always respects the current inline axis direction defined by `grid-flow`. Reversals change which direction the backfilling happens.

---

## Responsive Layouts

### Responsive Data Table
```css
table {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
}

/* Transpose on narrow viewports */
@media (max-width: 600px) {
	table {
		grid-flow: transpose;
	}
}
```

---

## Form Layouts

### Directional Form Layouts
```css
form {
	display: grid;
	grid-template-columns: auto 1fr;
	gap: var(--space-md);
}

form[data-layout="vertical"] {
	grid-flow: transpose;
}
```

---

## Timelines

### Timeline Component
```css
.timeline {
	display: grid;
	grid-template-columns: auto 1fr;
}

/* Vertical timeline */
.timeline[data-orientation="vertical"] {
	grid-flow: transpose;
}

/* RTL support - automatically handled by 'forward' */
[dir="rtl"] .timeline {
	grid-flow: normal;
}
```

---

## Magazine Layouts

### Custom Flow Direction
```css
.magazine-grid {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	grid-flow: normal forward reverse;  /* Fill L→R, wrap B→T */
}
```

---

## Complete Syntax Reference

See [Appendix A: Complete Syntax Examples](./appendix-a-syntax-examples.md) for exhaustive syntax combinations.

### Quick Reference
```css
/* Orientation */
grid-flow: normal;      /* Default */
grid-flow: transpose;   /* Swap axes */

/* Logical Directions */
grid-flow: reverse;           /* Block axis reversed */
grid-flow: forward reverse;   /* Inline axis reversed */
grid-flow: reverse reverse;   /* Both reversed */

/* Direction Aliases */
grid-flow: r;                 /* reverse (short alias) */
grid-flow: fwd rev;           /* forward reverse (aliases) */
grid-flow: transpose r f;     /* transpose reverse forward (short) */

/* Physical Directions */
grid-flow: ltr ttb;           /* Left-to-right, top-to-bottom */
grid-flow: rtl btt;           /* Right-to-left, bottom-to-top */
grid-flow: lr tb;             /* Short aliases for ltr ttb */
grid-flow: rl bt;             /* Short aliases for rtl btt */

/* Mixed Logical and Physical */
grid-flow: normal forward tb;  /* Logical inline, physical block */
grid-flow: transpose lr reverse; /* Physical inline, logical block */

/* Combined with Transpose */
grid-flow: transpose reverse;           /* Transpose + block reversed */
grid-flow: transpose forward reverse;   /* Transpose + inline reversed */
grid-flow: transpose reverse reverse;   /* Transpose + both reversed */
grid-flow: transpose ltr btt;           /* Transpose + physical directions */

/* With Dense */
grid-flow: normal dense;
grid-flow: transpose dense;
grid-flow: transpose r dense;           /* With alias */
grid-flow: normal ltr ttb dense;        /* Physical + dense */
```
