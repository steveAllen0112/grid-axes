# Grid-Flow Proposal: Cleanup Issues

## CRITICAL ISSUES

1. Major/minor axis terminology confusion

Map `inline-direction` and `block-direction` as: `inline-direction` = "writing" axis even under transposition (i.e. the first fill direction, aka the "primary"). `block-direction` = "wrap" axis even under transposition (i.e. the second fill direction, aka the "secondary").  These will of course swap with transpose, but that's the whole point.  You'd still specify them in the same order.  "fill and wrap".  We could even allow aliases of "fill" and "wrap", but that might muddy up the whole thing.

Make a footnote, though, about how these map to the math concepts of minor and major axis respectively, how we know that's potentially confusing, but how it will make more sense when seen in light of the grid-order proposal, but not to worry for now as we'll use inline and block instead, which are already well known concepts.

2. Accessibility limitation buried

Move/Integrate it into the What Transpose Does and Does Not Do section.  Particularly the DOES NOT section.

3. Order property behavioral change not highlighted

Note the behavioral discrepancy, and reference the Open Question.  In the Open Questions, go into the reason why, which is that every other flex and grid placement consumes in order order with DOM as the tie-breaker, so it would return to consistency.

4. Misleading equivalence with grid-auto-flow

Rework the section to avoid this, and if necessary make a note of it.

5. Formal grammar not in CSS notation

Switch to formal CSS notation.

## IMPORTANT ISSUES

6. Missing explanation: why grid-auto-flow doesn't solve reversals

Expand the section to demonstrate.

7. Broken forward reference: dense keyword

Change the reference text.  The behavior is fine as is.

8. Template areas example unclear

Mixing NAMED template areas is fine, as it's mostly visual anway.  The plethora of other ways of defining areas are highly confusing as it is, let alone when throwing in axis swaps.  So maybe updating the sanity warning to reflect this distinction would be a good idea.

9. Open question #10 structure confusing

Get rid of the idea of extending grid-auto-flow.  I don't think that makes any sense any more, given the behavioral change around ignoring or honoring order.

10. Inconsistent terminology: "swap" vs "transpose"

I want the readers to understand the synonym, since it will help them understand the formal term.  So just using both strategically is best.

11. `auto` keyword questionable

Not an issue.  Keep as-is.

12. Missing: browser DevTools impact

If I had to give my opinions (add to the Implementation Notes):

  > How would the computed grid structure be displayed in the grid inspector?
	- I think a small legend with a couple of arrows would do the trick.  Kind of like a compass on a map, or vector normals. I'd suggest coloration as the means of mapping the arrow to what it signifies, if space is a problem.  Keeping the colors accessible and contrast-sensitive of course.

  > Would DevTools show pre-transpose or post-transpose values?
	- post, of course.  Or maybe give a toggle.  If the indicators are small and visually local to the block element, then why would we want to see pre-transpose?  I'd want to see what _is_.  Now, perhaps a transposition indicator just to emphasize that they are in fact transposed would be in order.

  > How would grid line numbers be displayed after transposition?
 	- ordered in axis direction.  Essentially showing the coordinate system of the grid as transposed.

However, this does seem a really good candidate for community, so reference it and open the floor for it in the Open Questions section.

13. Missing: error handling specification

Spec should state: "Invalid values or combinations cause the entire declaration to be ignored per standard CSS parsing rules."

14. Missing: CSS OM interface (JavaScript API)

This is a non-issue and will follow standard behavior.

15. Missing: computed value algorithm

This is a non-issue and will follow standard behavior.

16. Subgrid interaction unclear

Subgrid fully inherits the parent's orientation (even if transposed or reversed etc.).  A declaration of grid-flow: will change things relative to the orientation and directions of the parent grid.  In fact, *ALERT* we should change the entire document to reflect that it's the parent grid, not the writing orientation and direction.  For the top-level grid, of course, that's relative to the writing orientation and direction.

And grid-flow: reset will reset all the way back to the writing orientation and direction, since resetting to the parent would not make any sense, and resetting to the grandparent is doable through another transpose.  Add as an open question whether to allow `grid-flow: reset to [nearest matching ancestor selector]`.

17. Gap shorthand unclear

I think the intuitive thing would be to have it map "row" to "inline" and "column" to "block",
effectively redefining it as `gap: [inline-gap] [block-gap]`.

18. Code reduction claim lacks evidence

Remove all reference to Circle design system. Remove all performance claims in favor of performance expectations/hopes based on reasoning.

19. Community demand citations missing

Remove all references to community demand.

20. Current workarounds section verbose

Convert to table format for compactness.

21. Boustrophedon joke out of place

Leave it where it is.

## NICE-TO-HAVE IMPROVEMENTS

22. Missing quick start section

Add Quick Start section.

23. Mathematical foundation disrupts flow

I chose the placement of this carefully.  Do add the "you can skip this if you don't care about math" note, though.

24. "What Transpose Does/Does Not Do" could be table

Make it a table.

25. Inconsistent example format

Working as intended.

26. Conclusion weak

Add a confident concluding paragraph in the third person declarative.  Check document for appropriate grammatical person usage.

27. Missing: interactive demos

I'd like polyfill-based demos, but they will have to be developed separately.  I'd _love_ to see a CSS-Tricks article on it.  LOL  But if wishes were horses...

28. Missing comparisons (transform: matrix, masonry layout)

Add brief explanations.  Perhaps in terms of an imagined Q&A.  "Developer: Can't I just...?  Answer: No, because..."

29. Navigation example uses non-standard HTML

Leave this alone.

30. Dense packing examples thin

Revise the dense packing examples in the catalog to show:
  - Normal dense vs. transpose dense comparison
  - Dense with directional reversals
  - Emphasize how the packing algorithm respects the transposed/reversed axes

31. Stepper example confuses two changes

Give
  - flex -> grid (old)
  - flex -> grid-flow
  - grid (old) -> grid-flow

## PATTERNS

- Defensive language ("Regrettably", "hopefully")

Update to be more direct.

- Forward references disrupt flow

Leave them.
