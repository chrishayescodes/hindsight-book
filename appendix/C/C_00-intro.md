# Appendix C: Historical Pain Points

> *"If a pattern is common, it might belong in the language."*

What other languages have taught. Every "solution" traces back to a root cause.

---

## Patterns and Language Features

Some GoF patterns address needs that newer languages handle differently.

| Pattern | Exists Because | If Language Had |
|---------|----------------|-----------------|
| Factory | Constructors can't fail | Fallible construction (`T \| None`) |
| Builder | Too many constructor params | Named arguments + defaults |
| Singleton | Global state needs ceremony | Module-level constants |
| Strategy | No first-class functions | `(A) => B` |
| Command | No first-class functions | `() => ()` |
| Observer | No first-class functions | `List<(T) => ()>` |
| Visitor | No pattern matching | `match` on sum types |
| Null Object | No sum types | `T \| None` |
| State | No sum types | Union types + match |
| Decorator | Can't extend without inheritance | Function composition |

---

## The Pattern Behind Patterns

The Gang of Four patterns emerged from Smalltalk and C++ in the 1990s. They codified solutions to problems those languages created.

**Factory** exists because constructors in Java and C++ must return an instance or throw. If construction can fail gracefully—returning `Some(value)` or `None`—the pattern becomes unnecessary.

**Visitor** exists because adding operations to class hierarchies requires modifying every class. With sum types and pattern matching, new operations are just new functions with exhaustive matches.

**State** exists because objects need runtime polymorphism to change behavior. With union types, state is explicit in the type and behavior follows from pattern matching.

These patterns are valuable in languages that need them. They're unnecessary in languages that don't.

---

## Not Criticism, Observation

The GoF book remains influential and valuable. These patterns solved real problems and continue to solve them in languages where they're needed.

The observation is simpler: when a pattern appears in every codebase, it might indicate a missing language feature. The pattern is developers routing around a limitation.

Hindsight asks: what if the limitation didn't exist?

---

[← Appendix Index](C_-history.md) | [Next: Frameworks & Tools →](C_01-frameworks-tools.md)
