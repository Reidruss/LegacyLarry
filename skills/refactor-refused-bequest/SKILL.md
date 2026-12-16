---
name: refactor-refused-bequest
description: Refactor a C# inheritance mismatch when a subtype rejects inherited operations or members belong only to selected branches.
---

# Refused Bequest

Find a call through the base type, then determine what happens with the suspect subtype. An unused protected helper is weak evidence. A base operation that clients must special-case around exposes a much clearer mismatch.

- **Push Down Method** or **Push Down Field** when the member belongs only to particular children and callers do not need it on the base contract. Move it to those children and check construction, overrides and protected access. Shared members used by all children stay on the base.
- **Replace Superclass with Delegate** when a type wants another type's implementation but cannot serve as that type. Introduce the collaborator, migrate each supported operation, and inspect assignments, generic constraints and patterns that depend on the inheritance link.
- **Replace Subclass with Delegate** when clients need a stable base abstraction but specialized behavior can live in a component it owns. Move one override into the component and keep the public dispatch path working. Check factory and runtime type consumers before removing the subtype.

Exercise the base-typed call for accepting and refusing variants. Keep existing errors visible. Making a formerly unsupported operation succeed or removing a published base-type relationship requires a separate contract decision.
