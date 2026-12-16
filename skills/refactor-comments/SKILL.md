---
name: refactor-comments
description: Make C# code express the intent a comment has to translate while retaining rationale the code cannot convey.
---

# Comments

Read the comment beside the implementation. Determine whether it names a business operation, describes an assumption, or records knowledge outside the code. Preserve an explanation of a vendor constraint, historical decision, or surprising requirement.

- **Extract Function** when a comment labels a coherent block. Try the label as a method name, extract at the block's current position and read the caller again. For a complicated subexpression, **Extract Variable** can give it a local name without introducing another method.
- **Change Function Declaration** when a comment above an existing method tells callers what its name ought to say. Check the comment against the code and callers. If they disagree, establish which behavior exists before changing the wording.
- **Introduce Assertion** for a genuine internal invariant when the predicate has no side effects and the project's assertion behavior is appropriate. Keep existing runtime validation for bad inputs. Promoting a hopeful comment to a new thrown exception changes the contract.

Exercise the example or boundary the comment describes. Remove only the words now carried by the code. A comment explaining why an exact threshold exists can still be valuable beside a clearly named predicate.
