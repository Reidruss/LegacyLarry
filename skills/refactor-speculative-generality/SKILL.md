---
name: refactor-speculative-generality
description: Simplify unused C# extension points when maintaining them costs more than any supported use warrants.
---

# Speculative Generality

Identify the extra mode, parameter, hook, or type. Look for real consumers, including configuration, dependency injection, plugins and public contracts. A search of production C# callers alone can miss convention-based use.

- **Change Function Declaration** when a private parameter serves no supported variation. Migrate callers while preserving effects from its argument expression. A discarded call to a clock, counter or validator may still have been observable.
- **Inline Function** or **Inline Class** when an unused seam only forwards to the sole supported implementation. **Collapse Hierarchy** when adjacent types add no distinction and runtime type identity is immaterial.
- **Remove Dead Code** when the path is demonstrably unreachable or unreferenced. Tests that are the only direct callers are a clue to investigate. Determine whether they protect an external contract before treating the code as dead.

Run the existing supported path through its usual entry point. If an external extension contract is still in use or its consumers cannot be established, preserve that boundary and narrow the recommendation to the proven private machinery.
