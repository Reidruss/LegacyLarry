---
name: refactor-primitive-obsession
description: Introduce a domain type when C# callers repeatedly supply the meaning or rules of a scalar.
---

# Primitive Obsession

Trace one primitive from input to comparison, calculation or display. Which rule gets repeated or applied inconsistently? A currency code, for example, may carry comparison and formatting conventions that an arbitrary string cannot express.

- **Replace Primitive with Object** when a single value carries domain behavior. Wrap the current representation behind its owner first. Move one existing operation into the type, migrate a reader, and preserve the representation at storage or API boundaries.
- **Extract Class** when the concept spans several primitives, such as an amount and its unit. Keep existing precision, rounding, equality and accepted inputs. If choosing a C# value type, account for its default value and how it behaves as a dictionary key.
- **Replace Type Code with Subclasses** followed by **Replace Conditional with Polymorphism** fits a code that repeatedly selects different behavior. Establish a single construction or selection point, then move one case at a time. A code used only as a label rarely pays for that structure.

Round-trip representative values across the original boundary. Include an unusual but accepted representation such as a leading zero, mixed case, or an unnamed enum value when relevant.
