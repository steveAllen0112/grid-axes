## Appendix B: Real-World Examples

### Example 1: Stepper Component

This example shows three migration paths for a stepper component that needs both horizontal and vertical orientations.

#### Migration Path 1: Flexbox → Grid (Current Approach, No grid-flow)

**Starting Point - Flexbox (155 lines total):**
```css
/* Horizontal: 75 lines */
nav.stepper ol {
	display: flex;
	flex-direction: row;
}

/* Vertical: 80 lines - completely duplicated */
nav.stepper[data-orientation="vertical"] ol {
	display: flex;
	flex-direction: column;
}
/* ...all styling duplicated... */
```

**Migrating to Grid without grid-flow (150 lines total):**
```css
/* Horizontal: 75 lines */
nav.stepper ol {
	display: grid;
	grid-auto-flow: row;
	grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
}

/* Vertical: 75 lines - STILL DUPLICATED */
nav.stepper[data-orientation="vertical"] ol {
	display: grid;
	grid-auto-flow: column;
	grid-template-rows: repeat(auto-fit, minmax(100px, 1fr));
}
/* ...all styling duplicated... */
```

**Result:** Switching from flexbox to grid doesn't eliminate duplication. Still requires separate definitions for each orientation.

#### Migration Path 2: Flexbox → Grid with grid-flow (Best)

**Starting Point - Flexbox (155 lines):**
```css
/* Horizontal: 75 lines */
nav.stepper ol {
	display: flex;
	flex-direction: row;
}

/* Vertical: 80 lines */
nav.stepper[data-orientation="vertical"] ol {
	display: flex;
	flex-direction: column;
}
```

**Migrating to Grid with grid-flow (78 lines total):**
```css
/* Base definition: 75 lines */
nav.stepper ol {
	display: grid;
	grid-auto-flow: row;
	grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
}

nav.stepper li {
	display: grid;
	grid-template-columns: 30px 1fr auto;
	gap: var(--space-md);
}

/* ...single set of styling... */

/* Vertical variant: 3 lines */
nav.stepper[data-orientation="vertical"] ol {
	grid-flow: transpose;
	padding-left: var(--space-md);
	padding-right: var(--space-md);
}
```

**Reduction: 155 lines → 78 lines (50% reduction)**

#### Migration Path 3: Grid (Current) → Grid with grid-flow

**Starting Point - Grid without grid-flow (150 lines):**
```css
/* Horizontal: 75 lines */
nav.stepper ol {
	display: grid;
	grid-auto-flow: row;
	grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
}

nav.stepper li {
	display: grid;
	grid-template-columns: 30px 1fr auto;
}

/* Vertical: 75 lines - DUPLICATED */
nav.stepper[data-orientation="vertical"] ol {
	display: grid;
	grid-auto-flow: column;
	grid-template-rows: repeat(auto-fit, minmax(100px, 1fr));
}

nav.stepper[data-orientation="vertical"] li {
	display: grid;
	grid-template-rows: 30px 1fr auto;  /* Swapped from columns */
}
/* ...all styling duplicated... */
```

**Refactoring with grid-flow (78 lines):**
```css
/* Base definition: 75 lines */
nav.stepper ol {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
}

nav.stepper li {
	display: grid;
	grid-template-columns: 30px 1fr auto;
}

/* Vertical variant: 3 lines */
nav.stepper[data-orientation="vertical"] ol {
	grid-flow: transpose;
}
```

**Reduction: 150 lines → 78 lines (48% reduction)**

**Key Insight:** `grid-flow` provides value whether migrating from flexbox OR refactoring existing grid code. The benefit is eliminating orientation-based duplication, not the grid system itself.

### Example 2: Responsive Data Table

**HTML:**
```html
<table class="data-grid">
	<thead>
		<tr>
			<th>Name</th>
			<th>Email</th>
			<th>Role</th>
			<th>Status</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>John Doe</td>
			<td>john@example.com</td>
			<td>Admin</td>
			<td>Active</td>
		</tr>
		<tr>
			<td>Jane Smith</td>
			<td>jane@example.com</td>
			<td>User</td>
			<td>Active</td>
		</tr>
		<!-- More rows -->
	</tbody>
</table>
```

**CSS:**
```css
.data-grid {
	display: grid;
	grid-template-columns: 1fr 2fr 1fr 1fr;
	gap: 1px;
	background: var(--border-color);
	width: 100%;
}

.data-grid thead,
.data-grid tbody {
	display: contents;
}

.data-grid tr {
	display: grid;
	grid-template-columns: subgrid;
	grid-column: 1 / -1;
	gap: 1px;
}

.data-grid th,
.data-grid td {
	background: var(--surface-color);
	padding: var(--space-sm) var(--space-md);
}

.data-grid th {
	background: var(--surface-color-dark);
	font-weight: 600;
	text-align: left;
}

/* Transpose for mobile - rows become columns, better for narrow screens */
@media (max-width: 600px) {
	.data-grid {
		grid-flow: transpose;
		grid-template-columns: auto 1fr;  /* After transpose, becomes row template */
	}

	.data-grid tr {
		grid-template-columns: subgrid;
		grid-column: auto;  /* Each record is a column now */
	}

	/* Hide thead on mobile, use pseudo-elements for labels */
	.data-grid thead {
		display: none;
	}

	.data-grid td::before {
		content: attr(data-label);
		font-weight: 600;
		display: block;
	}
}
```

### Example 3: Form Layout Switcher

**HTML:**
```html
<form class="settings-form" data-layout="horizontal">
	<div class="form-field">
		<label for="username">Username</label>
		<input type="text" id="username" name="username">
	</div>
	<div class="form-field">
		<label for="email">Email</label>
		<input type="email" id="email" name="email">
	</div>
	<div class="form-field">
		<label for="role">Role</label>
		<select id="role" name="role">
			<option>Admin</option>
			<option>User</option>
		</select>
	</div>
	<div class="form-actions">
		<button type="submit">Save</button>
		<button type="reset">Cancel</button>
	</div>
</form>
```

**CSS:**
```css
.settings-form {
	display: grid;
	grid-template-columns: 1fr;
	gap: var(--space-lg);
	max-width: 600px;
}

.form-field {
	display: grid;
	grid-template-columns: 150px 1fr;
	gap: var(--space-md);
	align-items: center;
}

.form-field label {
	text-align: right;
	font-weight: 500;
}

.form-field input,
.form-field select {
	padding: var(--space-sm);
	border: 1px solid var(--border-color);
	border-radius: 4px;
}

/* Vertical layout */
.settings-form[data-layout="vertical"] .form-field {
	grid-flow: transpose;
	gap: var(--space-xs);
}

.settings-form[data-layout="vertical"] .form-field label {
	text-align: left;
}

/* Responsive */
@media (max-width: 500px) {
	.form-field {
		grid-flow: transpose;
		gap: var(--space-xs);
	}

	.form-field label {
		text-align: left;
	}
}
```

### Example 4: Magazine Grid with Custom Flow

**HTML:**
```html
<div class="magazine-layout">
	<article class="feature">Feature Story</article>
	<article class="story">Story 1</article>
	<article class="story">Story 2</article>
	<article class="ad large">Advertisement</article>
	<article class="story">Story 3</article>
	<article class="story">Story 4</article>
	<article class="ad">Ad</article>
	<article class="story">Story 5</article>
</div>
```

**CSS:**
```css
.magazine-layout {
	display: grid;
	grid-template-columns: repeat(3, 1fr);
	grid-auto-rows: 200px;
	gap: var(--space-md);
	grid-flow: normal forward reverse dense;  /* Fill L→R, wrap B→T, dense pack */
}

.magazine-layout .feature {
	grid-column: span 2;
	grid-row: span 2;
}

.magazine-layout .large {
	grid-column: span 2;
}

/* For RTL languages, automatically reverses */
[dir="rtl"] .magazine-layout {
	grid-flow: reverse forward reverse dense;  /* Fill R→L, wrap B→T, dense */
}
```

### Example 5: Timeline Component

**HTML:**
```html
<div class="timeline" data-orientation="horizontal">
	<article class="event">
		<time datetime="2024-01">Jan 2024</time>
		<h3>Event Title</h3>
		<p>Event description</p>
	</article>
	<article class="event">
		<time datetime="2024-03">Mar 2024</time>
		<h3>Another Event</h3>
		<p>Event description</p>
	</article>
	<!-- More events -->
</div>
```

**CSS:**
```css
.timeline {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
	gap: var(--space-xl);
	position: relative;
}

.timeline::before {
	content: "";
	position: absolute;
	background: var(--border-color);
	width: 100%;
	height: 2px;
	top: 50%;
	left: 0;
	transform: translateY(-50%);
}

.timeline .event {
	position: relative;
	padding: var(--space-md);
	border: 2px solid var(--border-color);
	border-radius: 8px;
	background: var(--surface-color);
}

.timeline .event::before {
	content: "";
	position: absolute;
	width: 12px;
	height: 12px;
	border-radius: 50%;
	background: var(--primary-color);
	border: 2px solid var(--surface-color);
	left: 50%;
	top: -8px;
	transform: translateX(-50%);
}

/* Vertical timeline */
.timeline[data-orientation="vertical"] {
	grid-flow: transpose;
	grid-template-columns: 1fr;  /* After transpose, becomes single column */
	max-width: 400px;
}

.timeline[data-orientation="vertical"]::before {
	width: 2px;
	height: 100%;
	left: 50%;
	top: 0;
	transform: translateX(-50%);
}

.timeline[data-orientation="vertical"] .event::before {
	left: -8px;
	top: 50%;
	transform: translateY(-50%);
}
```

