---
name: refactor-lazy-element
description: Remove a C# layer when following it adds work and its name, behavior, or boundary adds little.
---

# Lazy Element

Inspect what each caller gains from the element. A small adapter may still translate errors, enforce permissions, manage resources, or serve as a public contract. Identify exactly which indirection can disappear.

- **Inline Function** for a private wrapper whose body reads as clearly at the call site. Substitute one call at a time. Inlining must still evaluate each argument once, even if the body uses the parameter repeatedly or conditionally.
- **Inline Class** when nearly all of a type's work belongs to one neighboring owner. Route clients through that owner, migrate the remaining data and behavior, then remove the empty type after checking construction and lifetime.
- **Collapse Hierarchy** when adjacent types no longer represent meaningful differences. Move the remaining members into the surviving type and check virtual dispatch, type tests, serializers and callers using the old type.

Verify a call that supplies an argument with an observable evaluation, or a call through the former base type, according to the chosen move. Keep an element whose boundary still saves its callers meaningful work.
