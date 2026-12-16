---
name: refactor-temporary-field
description: Remove C# instance state that belongs to one operation or models a recurring special case.
---

# Temporary Field

Trace where the field first becomes meaningful and when the value stops being valid. Check reuse, reentrancy, and failure partway through the operation. A genuine optional domain fact can have an object-wide lifetime.

- **Extract Function** when only one calculation needs the field. Start with a local variable and pass or return it at the operation boundary. Check whether any later call intentionally observes the previous result.
- **Extract Class** and **Move Function** when several steps share temporary state. Create a work object per invocation and move just those fields and steps into it. Keep the original method as the entry point and leave long-lived dependencies with their owner.
- **Introduce Special Case** when clients keep testing the same absent state and agreeing on its behavior. Centralize the check and give that case the existing default behavior. Preserve explicit nulls, exceptions or identity checks at public boundaries.

Exercise two consecutive calls with different inputs and a failing call followed by a successful one. If overlapping calls are supported, check their independence. Capture an existing stale-state defect separately from the refactor.
