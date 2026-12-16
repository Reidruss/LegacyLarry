---
name: refactor-large-class
description: Split a C# class when distinct groups of fields and behavior represent separable responsibilities.
---

# Large Class

Group members by what they read and write, then compare with the subsets used by real callers. Find one responsibility with a recognizable name and lifecycle. File size alone gives no guidance about where to cut.

- **Extract Class** for a coherent component. Keep the original public member forwarding while you move one field and its corresponding operations to the component. Preserve shared identity and who owns disposal or subscriptions.
- **Extract Function** when apparent size comes mainly from repeated fragments inside methods. Remove that repetition first, then reassess whether a separate class would clarify the remaining behavior.
- **Extract Superclass** when multiple existing types have truly interchangeable operations and a stable shared contract. **Replace Type Code with Subclasses** fits a class whose groups of behavior follow established variants. Verify that the project can accommodate the hierarchy and that a variant can be selected at the required time.

Use paths from two different client groups. For example, changing contact details should still be visible to a billing operation that previously read those details from the same instance.
