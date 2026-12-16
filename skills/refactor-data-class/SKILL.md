---
name: refactor-data-class
description: Move C# domain behavior to a data holder when callers duplicate its rules or manage coupled writes.
---

# Data Class

Trace one property's readers and writers. Look for a client performing a calculation with several properties, or two setters that clients must call together. An immutable transport or result record can be exactly the right representation.

- **Encapsulate Record** when exposed fields or raw data let clients bypass the object's rules. Add meaningful access to the existing representation, migrate known callers and check serialized names, materialization, and binding before restricting access.
- **Extract Function** and **Move Function** when a client owns a rule whose inputs belong to the data object. Move a single calculation or update, keep the same arithmetic and notifications, and redirect the client to the operation.
- **Remove Setting Method** for a value that should only be established during construction and whose callers already use it that way. Find deserializers, object initializers and mappers before narrowing the setter. A construction-only contract needs a working construction path.

Verify the rule through an original client. If this type crosses a persistence or wire boundary, round-trip an existing payload and check that consumers still observe the same values.
