---
name: refactor-global-data
description: Contain widely writable C# state when it is hard to identify who changed a value.
---

# Global Data

Trace one unexpected read back to the available writers. Include mutations through aliases, such as callers retaining the list returned by a static getter. A read-only reference can still expose a writable object.

- **Encapsulate Variable** is the first move for an exposed global. Give its reads and writes a single owner, initially backed by the same storage. Migrate known users incrementally and narrow direct access when the contract permits it. Replacing a public field with a property can break compiled clients and callers using it by reference.
- **Encapsulate Collection** when callers mutate the contents behind the owner's back. Add the operations they actually use and migrate writers first. Determine whether readers require a live view or a snapshot before changing what escapes.
- **Replace Query with Parameter** when a calculation only needs a value from the global. Read it at the existing boundary and pass it to the calculation. **Move Field** fits when the writers already belong to a narrower owner with the right lifetime.

Verify a write through one existing path followed by a read through another. Preserve sharing, initialization order, synchronization and the number of reads wherever callers can observe them.
