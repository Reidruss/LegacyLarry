---
name: refactor-insider-trading
description: Reduce coupling when C# modules or related classes rely on each other's internal representations or protocols.
---

# Insider Trading

Find the detail that leaks. For example, a caller may know it must update a balance before an index, even though both belong to another object. Identify which owner can make that operation indivisible from the caller's perspective.

- **Move Function** when the protocol can become one operation on the owner. Use **Move Field** when the state lives apart from the behavior that keeps it consistent. During migration, keep a single authoritative copy and route the old access through it.
- **Hide Delegate** when several clients depend on the same private relationship. If both modules independently depend on a coherent shared concept, **Extract Class** can give that concept its own owner. Check whether the new type actually reduces the information exchanged.
- When the leak runs through protected members, **Replace Superclass with Delegate** fits a child borrowing an implementation. **Replace Subclass with Delegate** fits a parent that can own a replaceable variation. Preserve base-type uses and external extension points while assessing feasibility.

Verify the original sequence through each participating module. Inspect which state observers can see after each step, particularly on failure or when notifications run synchronously.
