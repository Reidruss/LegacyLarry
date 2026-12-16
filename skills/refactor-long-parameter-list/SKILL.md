---
name: refactor-long-parameter-list
description: Simplify a C# signature when callers must reconstruct related arguments or decode a mode flag.
---

# Long Parameter List

Inspect several call sites before changing the declaration. Note which arguments callers choose independently, which they derive, and whether an argument expression has observable effects.

- **Preserve Whole Object** when callers repeatedly unpack the same object and the callee can reasonably depend on it. Start with an overload that delegates using the original property reads. Preserve their timing, especially across validation or mutation.
- **Introduce Parameter Object** when independently supplied values form one domain concept across calls. Give that concept a type and migrate one caller at a time. If a family of functions also shares behavior around those inputs, **Combine Functions into Class** can put the operations beside their data.
- **Replace Parameter with Query** when every caller supplies exactly the value the callee can already obtain reliably from its inputs. Keep the argument if callers supply overrides, a snapshot, or a dependency that keeps the function deterministic.
- **Remove Flag Argument** when literal flags select distinct operations. Give each operation a named entry point. Inspect callers that compute the flag dynamically before removing the original dispatcher.

Check overload resolution, optional defaults, and named arguments at the callers. Exercise each old calling mode, including an independently chosen value if the API permits one.
