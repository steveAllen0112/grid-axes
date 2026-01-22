## Appendix A: Complete Syntax Examples

### Basic Orientation

```css
/* Default - no transposition */
.grid { grid-flow: normal; }
.grid { grid-flow: auto; }  /* Alias */

/* Transposed */
.grid { grid-flow: transpose; }
```

### Directional Control

```css
/* Major axis reversed */
.grid { grid-flow: reverse; }
.grid { grid-flow: normal reverse; }  /* Explicit */

/* Minor axis reversed */
.grid { grid-flow: forward reverse; }
.grid { grid-flow: normal forward reverse; }  /* Explicit */

/* Both axes reversed */
.grid { grid-flow: reverse reverse; }
.grid { grid-flow: normal reverse reverse; }  /* Explicit */
```

### Transposition with Direction

```css
/* Transposed, default directions */
.grid { grid-flow: transpose; }
.grid { grid-flow: transpose forward forward; }  /* Explicit */

/* Transposed, major axis reversed */
.grid { grid-flow: transpose reverse; }
.grid { grid-flow: transpose reverse forward; }  /* Explicit */

/* Transposed, minor axis reversed */
.grid { grid-flow: transpose forward reverse; }

/* Transposed, both axes reversed */
.grid { grid-flow: transpose reverse reverse; }
```

### Dense Packing

```css
/* Normal with dense */
.grid { grid-flow: dense; }
.grid { grid-flow: normal dense; }  /* Explicit */
.grid { grid-flow: normal forward forward dense; }  /* Fully explicit */

/* Transposed with dense */
.grid { grid-flow: transpose dense; }
.grid { grid-flow: transpose forward forward dense; }  /* Explicit */

/* Reversed with dense */
.grid { grid-flow: reverse reverse dense; }

/* Transposed and reversed with dense */
.grid { grid-flow: transpose reverse reverse dense; }
```

### Special Values

```css
/* Inherit from parent */
.grid { grid-flow: inherit; }
.grid { grid-flow: transpose inherit; }  /* Transpose, inherit directions */
.grid { grid-flow: normal inherit inherit; }  /* Normal, inherit both directions */

/* Reset to defaults */
.grid { grid-flow: reset; }
.grid { grid-flow: transpose reset; }  /* Transpose, reset directions to forward */
```

### Practical Combinations

```css
/* RTL layout support */
[dir="rtl"] .grid {
	grid-flow: reverse;  /* Respects RTL context */
}

/* Bottom-to-top vertical flow */
.grid-bottom-up {
	grid-flow: normal reverse;
}

/* Vertical timeline (transposed) */
.timeline-vertical {
	grid-flow: transpose;
}

/* Magazine layout with custom flow */
.magazine {
	grid-flow: normal forward reverse dense;  /* Fill L→R, wrap B→T, pack dense */
}

/* Transposed masonry */
.masonry-columns {
	grid-flow: transpose dense;  /* Vertical columns with dense packing */
}
```

