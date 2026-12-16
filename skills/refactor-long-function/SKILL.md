---
name: refactor-long-function
description: Choose a C# extraction when control flow or intermediate state obscures a method's purpose.
---

# Long Function

Pick one stretch you can name by its result or effect. Mark the values it reads, the values later code needs, and any early exit. A return from an extracted helper returns to its caller, which can change what happens next.

- **Extract Function** for a coherent calculation or effect. Keep it at the same point in the caller and return a result explicitly. **Decompose Conditional** when a branch condition or branch body has a useful domain name. Keep short-circuit evaluation inside the predicate.
- **Replace Temp with Query** when a temporary blocks extraction and its calculation is pure, stable and cheap to repeat. Keep a snapshot when the value records a clock read, an enumeration, or state before a write. If several arguments already belong to one input, try **Preserve Whole Object** or **Introduce Parameter Object**.
- **Split Loop** when one traversal performs independent jobs and the source can be revisited without observable differences. **Replace Function with Command** fits a harder case where several steps genuinely share evolving work state. Allocate one command per invocation so concurrent calls keep separate state.

Trace one normal path and one early exit through the original entry point. Check which effects have happened when each returns or throws. Stop after the extraction gives the caller a readable outline.
