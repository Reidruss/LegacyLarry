---
name: refactor-repeated-switches
description: Consolidate repeated C# dispatch when a new variant requires edits to the same decision in multiple places.
---

# Repeated Switches

Compare two dispatch sites. Match their discriminators, cases, guard order, defaults and fall-through behavior. Independent decisions about the same enum may have different owners.

- **Extract Function** when multiple switches compute the same result. Give that decision one name and redirect a second caller to it. A shared lookup or predicate can settle the problem in one step.
- **Replace Conditional with Polymorphism** when each case owns several related behaviors and each new case changes all of the switches. Isolate one operation, implement it on the existing variants, and redirect one caller. Keep the default behavior until every supported path has an equivalent.
- **Replace Type Code with Subclasses** when the variants exist only as codes and their behavior justifies types. Select the variant in one place. If the discriminator can change during the object's lifetime, consider a replaceable behavior object so the enclosing identity stays stable.

Make a case-by-operation grid from actual callers. Verify the migrated operation for each case, including null, unknown values, or overlapping pattern guards if the current dispatch handles them.
