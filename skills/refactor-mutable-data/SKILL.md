---
name: refactor-mutable-data
description: Reduce C# mutation when writes invalidate assumptions, duplicate derived state, or escape their owner.
---

# Mutable Data

Identify a specific write, a reader affected by it, and what that reader expects. Distinguish a stored fact from a value derived from other facts. Changing the handling of a captured price, for example, can silently reprice an old order.

- **Replace Derived Variable with Query** when the original inputs fully determine the value at the time of reading. Compute the candidate result alongside the stored one in a test across updates. Switch readers only after they agree, then remove the redundant writes.
- **Split Variable** when successive assignments give a local different meanings. For operations that inspect and mutate, **Separate Query from Modifier** can make a hidden write explicit. Preserve the order and atomicity of operations such as dequeueing and returning one item.
- **Encapsulate Variable** when writes come from many places. Use **Remove Setting Method** for values fixed at construction. **Change Reference to Value** fits when readers expect independent immutable values. Check aliases, equality and hash keys before changing identity.
- **Slide Statements** and **Extract Function** can isolate a pure calculation from a write. For several calculations over the same data, **Combine Functions into Class** keeps updates with their owner. **Combine Functions into Transform** fits an explicit snapshot whose derived values need no later synchronization.

Choose a check with two readers or two successive updates. Observe the intermediate state as well as the final result.
