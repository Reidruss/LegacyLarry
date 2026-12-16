---
name: refactor-mysterious-name
description: Choose a C# rename when a caller cannot infer what an operation does or what a value represents.
---

# Mysterious Name

Read a caller aloud using the proposed name. It should communicate a fact you can establish from the implementation or domain. For a billing helper, `AmountDueAfterDiscount` makes a stronger promise than `CalculateAmount`. Check the return value actually fulfills it.

- **Rename Variable** when the mystery is a local or parameter. Start at the smallest scope. Rename the symbol and inspect each use. If the name fits only half of them because the variable gets repurposed, use **Split Variable** at the assignment where its meaning changes.
- **Rename Field** when every reader has to decode the same stored value. Trace construction, serialization, binding and reflection before renaming it. Keep an established external field name at the boundary when the internal name changes.
- **Change Function Declaration** when the method name misleads callers. Migrate callers by symbol. For a published method, a forwarding member can preserve the old entry point. Renaming a public parameter also affects callers using named arguments.

Build the affected callers and check a representative call with the new name. If the implementation still does two unrelated jobs, a broader name would simply hide that fact.
