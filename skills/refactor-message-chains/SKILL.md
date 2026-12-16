---
name: refactor-message-chains
description: Shorten client dependencies on a C# object graph when relationship changes leak across callers.
---

# Message Chains

Follow the chain to its final use. A client formatting a manager's name may need a display value, while a client reassigning that manager may genuinely need the manager object. Check which hops can be absent or trigger loading.

- **Hide Delegate** when several clients need the same relationship and its owner can name it. Introduce one member for the required relationship, migrate one caller, then check whether callers still need the intermediate object.
- **Extract Function** followed by **Move Function** when the client navigates the chain to perform the same operation each time. Put the operation on an object that already knows the route. Returning its result can avoid exposing another mutable object.
- Stop when callers are insulated from the relationship that actually changes. Adding a forwarding property for every hop can turn the owner into a Middle Man. Fluent builders and LINQ pipelines alone do not establish object-graph coupling.

Exercise a populated path and an absent intermediate object. Preserve the behavior of null-conditional access, lazy loads, and any distinction between a missing result and an exception.
