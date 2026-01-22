## Appendix C: Migration Guide

### Migrating from `grid-auto-flow`

**Simple Replacement:**

```css
/* Before */
.grid { grid-auto-flow: row; }
/* After */
.grid { grid-flow: normal; }

/* Before */
.grid { grid-auto-flow: column; }
/* After */
.grid { grid-flow: transpose; }

/* Before */
.grid { grid-auto-flow: dense; }
/* After */
.grid { grid-flow: dense; }

/* Before */
.grid { grid-auto-flow: row dense; }
/* After */
.grid { grid-flow: normal dense; }

/* Before */
.grid { grid-auto-flow: column dense; }
/* After */
.grid { grid-flow: transpose dense; }
```

**New Capabilities (No Direct Equivalent):**

```css
/* Reverse major axis (new in grid-flow) */
.grid { grid-flow: reverse; }

/* Reverse minor axis (new in grid-flow) */
.grid { grid-flow: forward reverse; }

/* Transpose with reversed axes (new in grid-flow) */
.grid { grid-flow: transpose reverse; }
.grid { grid-flow: transpose reverse reverse; }
```

### Progressive Enhancement Strategy

**Step 1: Feature Detection**
```css
@supports (grid-flow: transpose) {
	/* Use new syntax */
	.grid { grid-flow: transpose; }
}

@supports not (grid-flow: transpose) {
	/* Fallback to old syntax */
	.grid { grid-auto-flow: column; }
}
```

**Step 2: Dual Declaration (Safest)**
```css
.grid {
	grid-auto-flow: column;  /* Fallback */
	grid-flow: transpose;    /* Enhanced */
}
```

**Step 3: Gradual Migration**
1. Add `grid-flow` alongside existing `grid-auto-flow`
2. Test in browsers with support
3. Monitor analytics for browser usage
4. Remove `grid-auto-flow` when safe

