---
name: refactor-shotgun-surgery
description: Bring a C# policy together when one requirement forces coordinated edits across multiple modules.
---

# Shotgun Surgery

Trace one real change across its edit sites. Identify the rule that needs one owner and the local details that should stay with their callers.

- **Move Function** and **Move Field** when an existing module is already the natural owner. Redirect one affected path at a time. For scattered calculations over a shared record, **Combine Functions into Class** puts the rule beside the live data.
- **Combine Functions into Transform** when several consumers need the same derived snapshot. Compute it at their common boundary and keep the original input intact. **Split Phase** fits when several producers together prepare one input for a later operation.
- **Inline Function** or **Inline Class** can reunite fragments that were split in the wrong place. Start with one private forwarding layer, then extract around the shared rule once its full behavior is visible. Account for overrides and externally used entry points.

Exercise the same policy through at least two of its original entry points, including any intentional difference between them. Confirm that the next policy change has one implementation to edit.
