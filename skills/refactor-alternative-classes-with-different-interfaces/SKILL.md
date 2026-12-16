---
name: refactor-alternative-classes-with-different-interfaces
description: Align interchangeable C# operations when callers need class-specific invocation code.
---

# Alternative Classes with Different Interfaces

Pick one client that wants to substitute either class. Write down the operation it needs, the units and defaults it passes, what counts as success, and how failures or cancellation surface. Names that sound alike do not establish equivalent behavior.

- **Change Function Declaration** when behavior already matches and the difference is a method name, parameter order, or return convention that can be translated faithfully. Migrate through a forwarding entry point when existing callers depend on the old signature.
- **Move Function** when one class makes its caller complete a step the other already performs. Put just that common operation behind the aligned entry point. Preserve any intentionally different defaults for existing clients.
- **Extract Superclass** when the aligned types also share a meaningful implementation and both can serve as the base type. An existing interface can already provide the required substitution. Avoid creating a base just to hold matching signatures.

Exercise the same client scenario against both implementations. Include a failure or boundary input. If one implementation cannot honor the proposed operation, narrow the common contract to what both actually guarantee.
