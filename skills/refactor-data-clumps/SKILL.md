---
name: refactor-data-clumps
description: Model related C# values that repeatedly travel together through fields or method calls.
---

# Data Clumps

Find two signatures or sets of fields carrying the same group. Name the concept and check its units, ownership and valid combinations. Make sure similar-looking groups really mean the same thing.

- **Preserve Whole Object** when callers already unpack a suitable object into its parts. Let an overload accept that object and delegate to the current signature. Avoid coupling the callee to a large unrelated object for the sake of saving two arguments.
- **Introduce Parameter Object** when the group has no home. Start with exactly the values callers supply today. Migrate one caller, read the members inside the method, then migrate the rest. Adding validation that rejects a previously accepted combination is a separate change.
- **Extract Class** when the group already lives as fields with a common lifecycle. Move the fields behind the existing owner's API, then move the operations that enforce their relationship. Check whether replacing fields with an object introduces a new null or aliasing state.

Exercise a normal group and a boundary combination accepted by the existing code. Verify units, defaults, serialization where applicable, and whether callers see subsequent updates.
