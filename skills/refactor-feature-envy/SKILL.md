---
name: refactor-feature-envy
description: Relocate C# behavior when a calculation follows another object's data and rules.
---

# Feature Envy

Pick the calculation that reaches into another object. List the members it reads, the local state it still needs, and who owns the rule. A reporting policy can have a good reason to live outside the entity it describes.

- **Move Function** when the target object already has the data and responsibility for the whole operation. Implement it there using its own members, then forward from the old entry point while migrating callers. Pass only the remaining inputs.
- **Extract Function** first when just one part envies the other object. For example, a report may format a row but ask a line item to calculate its own net price. Leave report-specific formatting with the report.
- If the move requires the target to reach back repeatedly into the source, reconsider the boundary. An existing strategy may deliberately keep a varying policy separate from stable data.

Compare calls through the old entry point with a representative target and a missing or invalid target where supported. Preserve conditional property reads, rounding, and the point at which access can fail.
