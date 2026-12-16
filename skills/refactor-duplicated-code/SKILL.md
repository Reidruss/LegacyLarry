---
name: refactor-duplicated-code
description: Unify C# fragments that implement the same rule and should change together.
---

# Duplicated Code

Put two occurrences side by side. Compare inputs, short-circuit conditions, side effects and exceptions. Identify a requirement that would force both copies to change. Two similar formulas owned by different policies can legitimately diverge.

- **Extract Function** when the same expression or block implements one decision. Extract it at one site, run that path, then substitute the call at the other site. Pass the input the helper needs. Passing an eagerly computed property can defeat a guard that previously skipped the read.
- **Slide Statements** when unrelated lines interrupt the shared fragment. Move across a neighbor only when neither statement changes what the other reads, which exception occurs first, or when an effect runs. Otherwise extract a smaller common fragment.
- **Pull Up Method** when sibling types already share a suitable base and perform the same operation using the same member contracts. Align the signatures first and check dispatch through the base type. If the only difference is a meaningful constant, **Parameterize Function** can express it without introducing a hierarchy.

Exercise both original entry points, including a case where the shared rule rejects the input before touching its remaining fields.
