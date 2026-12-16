---
name: refactor-middle-man
description: Simplify C# forwarding APIs when a delegate does the work and the intermediary adds no relevant policy.
---

# Middle Man

Compare the forwarder with its target. Inspect authorization, exception translation, synchronization, virtual dispatch and the lifetime of the delegate. A one-line method may still enforce an important boundary.

- **Remove Middle Man** when clients legitimately use the delegate and changes to its API currently force duplicate edits. Expose an appropriately narrow view, migrate one caller and remove only forwarders whose clients have moved. Check whether callers can now mutate anything they previously could not reach.
- **Inline Function** when only one private forwarding method is redundant. Keep the rest of the boundary. Preserve argument evaluation and the timing of delegate lookup, particularly when the target can be replaced.
- If inheritance exists chiefly to provide forwarding or a small variation, **Replace Superclass with Delegate** can contain the reused implementation. **Replace Subclass with Delegate** can move the variation behind the existing abstraction. Establish which type substitutions clients need before proposing either.

Compare a successful call and a target failure through the migrated path. Retain any wrapper that carries a contract consumers would otherwise have to implement themselves.
