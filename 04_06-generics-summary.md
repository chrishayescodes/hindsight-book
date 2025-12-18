# Chapter 4: Type System

## 4.10 Generics

```hindsight
type List<T> = Empty | Cons { head: T, tail: List<T> };

type Result<T, E> = Ok { value: T } | Err { error: E };

type Map<K, V> = { entries: List<(K, V)> };

fn first<T>(list: List<T>) -> T | None {
    match list {
        Cons { head, .. } => head,
        Empty => None,
    }
}
```

---

## 4.11 Naming Convention

Bad names lie. Good names teach.

| Bad Name | Lie | Good Name | Truth |
|----------|-----|-----------|-------|
| `Address` | All addresses are the same | `USPostalAddress` | Addresses are locale-specific |
| `String` | Any text is fine | `EmailAddress` | Not all strings are emails |
| `number` | Just a number | `Money` | Currency math has rules |
| `Date` | Time is simple | `Instant` / `ZonedDateTime` | Time has different concepts |
| `Error` | Something went wrong | `HttpError` / `SqlError` | Errors have sources |

When the language provides `USPostalAddress`, developers learn to write `CompanyAddress` with their own constraints. The name teaches the pattern.

---

### Sidebar: A String Is Never Just a String

This chapter's opening line—"A string is never just a string"—is perhaps Hindsight's most fundamental claim about types.

Consider what gets stored as strings in typical enterprise code:

- Email addresses
- Phone numbers
- URLs
- SQL queries
- JSON payloads
- User IDs
- API keys
- File paths
- Currency amounts (the horror)

Each of these has structure. Each has validation rules. Each has operations that make sense for it and operations that don't. But when they're all `String`, the type system can't help. A function that expects an email can receive a phone number. A SQL query can be concatenated with user input. An API key can be logged to stdout.

"A string is never just a string" means: if data has meaning, the type should reflect that meaning. Not because abstraction is good, but because abstraction that matches reality prevents bugs.

The named types throughout this chapter—`Email`, `OrderId`, `USPostalAddress`—are this principle in action. They're not bureaucratic ceremony. They're encoding knowledge into the type system so the compiler can enforce it.

---

## 4.12 Summary

| Concept | Implementation |
|---------|----------------|
| Named types | `named OrderId = UUID` — domain meaning, zero cost |
| Records | `type Person = { name: String }` — product types |
| Unions | `type Result = Ok \| Err` — sum types |
| Constraints | `where . > 0` — validation at construction |
| State machines | Methods on variants — valid transitions only |
| Spread | `{ ..source, field: value }` — transformation |
| Generics | `List<T>`, `Result<T, E>` — parameterized types |

**Key Principle:** The type proves properties. If you have the type, the properties are guaranteed.

---

[← Spread & Primitives](04_05-spread-primitives.md) | [Chapter 5: Operators →](05-operators.md)
