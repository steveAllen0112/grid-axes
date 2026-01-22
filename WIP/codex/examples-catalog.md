# Grid-Axes Proposal — Example Catalog (Codex)

## Quick Start Navigation & Map Overlay (grid-axes-proposal.md:22)
- **Summary:** Demonstrates baseline horizontal navigation using `grid-auto-flow: column` and introduces `grid-axes: transpose`/aliases to flip orientation and reverse flow; ends with a map overlay example using physical directions.
- **Opinion:** Conceptually on-point but mixing legacy `grid-auto-flow` with the new property muddies the "beautiful" story—consider replacing the baseline with `grid-axes: normal` so the transformation is purely within the new syntax and tighten the custom property usage for polish.
- **Next actions:** Present current-state nav CSS (duplicate horizontal/vertical rules using aria-orientation), then contrasting proposal using grid-axes; pair with simple Before/After SVG showing pill layout shift. Keep HTML identical aside from orientation attribute. Lean, no extra data attrs.


## Auto-Flow Limitation Illustration (grid-axes-proposal.md:99)
- **Summary:** Contrasts `.horizontal` vs `.vertical` classes using `grid-auto-flow` to show that placement direction alone does not transpose internal structure.
- **Opinion:** Pedagogically solid; could be prettier by replacing terse comments with a clearer before/after visualization (e.g., using ASCII layout) and aligning brace style for readability.
- **Next actions:** Replace with conceptual SVG showing auto-flow mismatch (flow vs wrap axes), then concrete example (e.g., card layout) demonstrating duplicated CSS / need for transforms. Present current workaround first, proposal after.


## Direction Reversal Workaround Failure (grid-axes-proposal.md:120)
- **Summary:** Shows attempts to reverse flow with `direction: rtl` and highlights absence of block-axis control.
- **Opinion:** Effective at exposing pain points, though the example would benefit from concrete markup and a note that `direction` alters inline content order, reinforcing why it is unsuitable.
- **Next actions:** Fold into the auto-flow limitations example—ensure the concrete scenario covers failed direction reversals before presenting the grid-axes fix. Revisit later to confirm no standalone gap.


## Shorthand Syntax Teaser (grid-axes-proposal.md:148)
- **Summary:** Presents the proposed `grid-axes` value grammar in shorthand form.
- **Opinion:** Useful as a quick reference; consider formatting as prose plus BNF in the spec section to avoid this lonely one-liner feeling like placeholder code.

## Omission Rules Samples (grid-axes-proposal.md:252, 258, 264)
- **Summary:** Three micro-snippets demonstrating defaulting behavior when inline/block values are omitted.
- **Opinion:** Helpful but visually noisy—reshaping into a single table or aligned comment block would make the takeaway clearer.
- **Next actions:** Replace repeated code fences with a compact table mapping shorthand declarations to their computed orientation/inline/block values and dense flag. Include examples for omitted orientation, omitted block, and full defaults.


## Invalid Declaration Examples (grid-axes-proposal.md:279)
- **Summary:** Shows four invalid `grid-axes` declarations inside a `.grid` rule.
- **Opinion:** Clear and direct; elevating the failure rationale into comments per line (instead of trailing) would improve scannability.
- **Next actions:** Introduce a validity table (perpendicular axis combos vs conflicts) ahead of the invalid examples, then present the invalid cases as concise two-column entries. Ensure invalid direction section follows table for narrative flow.


## Invalid Direction Combinations (grid-axes-proposal.md:295)
- **Summary:** Outlines cases where inline and block directions resolve to the same axis, marked as invalid.
- **Opinion:** Strong coverage, though mixing comment blocks and declarations without consistent spacing interrupts flow—could be reformatted into a commented list for "beautiful" styling.
- **Next actions:** After the validity table, reframe invalid direction combinations as table rows with inline/block resolution and failure reason. Follow with concise code snippets if needed for emphasis.


## Valid Direction Combinations (grid-axes-proposal.md:316)
- **Summary:** Provides valid permutations demonstrating perpendicular axes and logical alias usage.
- **Opinion:** Complements the previous block nicely; adding a brief lead-in sentence outside the code would make the purpose unmistakable.
- **Next actions:** Replace code block with a visual pivot table (inline dirs as columns, block dirs as rows) marking valid perpendicular combinations; complement with brief note on logical alias cases.


## Grid-Template-Areas Transposition (grid-axes-proposal.md:349)
- **Summary:** Compares original template areas with the transposed interpretation in comments, illustrating behavior.
- **Opinion:** Pedagogically rich but slightly verbose—the explanatory comment could be replaced with an explicit second code block titled "After transpose" to improve clarity.
- **Next actions:** Replace comment-heavy code with embedded transpose-diagram SVG (and planned set of 8 variants with animation). Use diagram to illustrate before/after grids instead of duplicating CSS blocks.


## APL Foundations (grid-axes-proposal.md:432, 457)
- **Summary:** Uses APL operators to show transpose vs. reversals and their independence.
- **Opinion:** Niche but valuable; if we keep it, we should format comments explaining the output or include rendered matrices to help readers unfamiliar with APL.
- **Next actions:** Supersede table with expanded transpose SVG set (8 variants + animation). Retain concise legend mapping ⍉, ⊖, ⌽ to meanings beside the diagram.


## Horizontal Gallery Example (grid-axes-proposal.md:480)
- **Summary:** Illustrates switching gallery orientation with `grid-axes` tied to a data attribute.
- **Opinion:** Good candidate for beautification—consider adding accompanying HTML and adopting consistent CSS variable usage to make it feel production-ready.
- **Next actions:** Expand into paired "before"/"after" visuals (with CSS + SVG wireframe) showing duplicated columns vs single `grid-axes` toggle. Maintain established CSS/SVG presentation pattern.


## Grid-Order Synergy Snippets (grid-axes-proposal.md:503, 521)
- **Summary:** Demonstrate how `grid-order` interacts before and after transposition.
- **Opinion:** Conceptually important, yet embedded in the `grid-axes` doc feels slightly redundant; could be condensed or moved to a shared examples appendix to avoid repetition between proposals.
- **Next actions:** Replace duplicated code with single visual callout (e.g., table diagram) showing `grid-order: 2 desc` before/after transpose; link to enriched example in `grid-order` proposal instead of repeating code.


## Masonry Interplay (grid-axes-proposal.md:643)
- **Summary:** Combines masonry auto-flow with `grid-axes: transpose` for orientation swaps.
- **Opinion:** Nice showcase; polishing by using custom properties for repeat counts and annotating output would enhance the "beautiful" factor.
- **Next actions:** Provide before/after masonry CSS paired with SVG illustrating auto-flow packing; highlight how transpose swaps strict vs masonry axis without duplicating rules.


## Fallback & Feature Detection (grid-axes-proposal.md:897, 905)
- **Summary:** Provides a fallback `.stepper` rule with `grid-auto-flow` and an `@supports` guard for `grid-axes`.
- **Opinion:** Pragmatic but visually plain—could benefit from a compact, modern component example (e.g., progress tracker) with accompanying HTML.
- **Next actions:** Reassess necessity; if retained, limit to overlapping capabilities and note that core transpose/reversal features lack graceful CSS fallbacks. Consider replacing with concise migration guidance instead of code.


## Reset-to-Ancestor Thought Experiment (grid-axes-proposal.md:989)
- **Summary:** Hypothetical syntax for resetting to a specific ancestor in nested grids.
- **Opinion:** Interesting open question, but the example feels speculative; if retained, label it explicitly as pseudo-syntax to avoid implying current support.
- **Next actions:** Consider removing or clearly labeling as speculative pseudo-syntax; if kept, accompany with explanatory diagram instead of code to avoid implying availability.

- **Note:** Intentional speculative snippet in Open Questions; leave as-is unless the proposal scope changes.


## Real-World Form Comparison (grid-axes-proposal.md:1058–1105)
- **Summary:** JavaScript data setup, grid-based markup, table comparison, and final CSS showing how `grid-axes: transpose` solves the form comparison use case.
- **Opinion:** Excellent narrative example; to elevate it, we should extract inline styles into a cohesive stylesheet, add semantic HTML (e.g., `dl`), and include before/after visuals or SVGs.

## Longhand Mapping Example (grid-axes-proposal.md:1337)
- **Summary:** Shows how the shorthand expands into longhand properties (`grid-orientation`, `grid-inline-flow`, etc.).
- **Opinion:** Effective but terse; wrapping it in a fenced diff or adding context text would highlight its role in the Appendix.
