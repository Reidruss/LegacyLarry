---
name: refactor-divergent-change
description: Separate C# responsibilities when unrelated requirements repeatedly change different parts of one module.
---

# Divergent Change

Name two independent changes and locate the members each touches. For example, a new wire format and a new discount rule should lead to recognizable, different edits. Look for the data that crosses between them.

- **Split Phase** when one job finishes by producing the input for the next. Isolate the consumer first, make its input explicit, then have the producer return that input. Keep the intermediate representation just large enough to carry the original information.
- **Extract Function** and **Move Function** when the responsibilities alternate within a method. Isolate one coherent operation and move it to the component that already owns its inputs. Leave the existing entry point delegating during migration.
- **Extract Class** when a group of fields and operations changes together independently of its neighbors. Move a cohesive field and its behavior incrementally. Preserve who owns the new object and how long it lives.

Check both reasons to change through the original API. If input is streamed, check when the first output appears. Materializing all input before applying any rules can move failures and effects across the new phase boundary.
