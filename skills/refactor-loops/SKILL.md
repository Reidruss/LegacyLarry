---
name: refactor-loops
description: Refactor a C# loop when its traversal hides collection intent or interleaves independent jobs.
---

# Loops

Trace one element through the loop. Note selection, transformation, accumulation, early exit and any effect between them. Identify whether the source can be consumed twice and what happens for empty input.

- **Replace Loop with Pipeline** for a clear sequence operation. Translate one stage at a time, such as a filter to `Where`. Choose a terminal operation that matches the original, including its empty result, short-circuiting and overflow behavior. Match when the old code produced its result.
- **Split Loop** when two independent calculations force the reader to track unrelated state. Check first whether a second traversal is valid and whether the original interleaving of effects matters. A one-shot reader or ordered stream can make a split incorrect.
- **Extract Function** when the existing loop has important state, disposal, or early exits. A named operation can reveal the purpose while retaining the traversal that already works.

Check when enumeration starts, how often the source is consumed, and when it is disposed. For a first-match loop, try a source that yields a match then throws if advanced again. Also check the result for no match.
