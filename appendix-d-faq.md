# Appendix D: Frequently Asked Questions

> *"Hindsight: Learning from what came before. And tomorrow, more will be known."*

---

## Why "Hindsight"?

The name reflects the approach: building a language with the benefit of knowing what worked and what didn't in 50 years of programming language design.

It's also a commitment to learning. The tape of 50 years of language design is being reviewed, trying to understand what worked and what didn't, and asking what might be done differently.

If something is wrong, it's wrong. Learning and trying again is the path. The name is a reminder that hindsight is always clearer than foresight—and that tomorrow's hindsight will judge today's choices.

---

## Why Target WebAssembly?

WebAssembly provides:
- Near-native performance
- Memory safety by design
- Platform independence
- Growing ecosystem

---

## Why So Opinionated?

Because the author has written the same boilerplate, debugged the same categories of bugs, and fought the same language limitations for 17 years of enterprise web development. Every opinion comes from pain, not theory.

This is a language for building web applications — React apps, line-of-business tools, CRUD interfaces, APIs. Not game engines. Not operating systems. Not scientific computing.

If you've ever:
- Traced a null pointer through six layers of code
- Added `async` to one function and watched it infect your codebase
- Written a try/catch that catches Exception because you don't know what throws
- Refactored deeply nested if/else into something readable
- Configured webpack for three hours before writing any code

...then this language is for you.

---

## Why No Exceptions?

Exceptions create hidden control flow. Any function might throw, callers might catch (or not), and the compiler can't help you.

Hindsight uses:
- `T | None` for "might be absent"
- `T | Error` for "might fail with reason"
- Panic (crash) for "program is wrong"

Every failure mode is visible in the type signature. No surprises.

---

## What About Panics?

Panic is for unrecoverable situations: out of memory, violated invariants. **Panic is not catchable.** The process terminates.

This is intentional — if your invariants are violated, continuing is dangerous.

At FFI boundaries, panics become an explicit `Panic` type that must be handled.

---

## Why No Null?

Tony Hoare called null his "billion dollar mistake." Non-nullable by default eliminates an entire class of bugs.

When absence is possible, it must be explicitly modeled with `T?` (sugar for `T | None`).

---

## Why No Inheritance?

Inheritance creates tight coupling and fragile base class problems. Composition via types with function properties provides the same capabilities with better modularity.

---

## Why Pipes Instead of Extension Methods?

Extension methods and UFCS let you call `x.foo()` for any function `foo(x)`. This creates autocomplete chaos on primitives.

Pipes are explicit: `x |> foo` means `foo(x)`. No resolution rules. No collisions. Dots are for stdlib methods only.

---

## Why No Interfaces/Traits?

Types with function properties do the job:

```hindsight
type Repository<T> = {
    getById: (i32) => T | NotFound,
    save: (T) => () | Error,
}
```

This is an "interface" — just a type. Implement it by constructing a value. Mock it by constructing with test functions. No `implements`, no ceremony.

---

## How Do I Do Dependency Injection?

Pass dependencies as function arguments:

```hindsight
fn createService(
    fetch: (i32) => Data | Error,
    save: (Data) => () | Error,
) -> Service { ... }

// Production
let service = createService(db.fetch, db.save);

// Test
let service = createService(mockFetch, mockSave);
```

No framework. No container. No annotations. Just functions.

---

## What About Design Patterns?

Most patterns exist because languages lack primitives:

| Pattern | Exists Because | Hindsight Has |
|---------|----------------|---------------|
| Strategy | No first-class functions | `(A) => B` |
| Command | No first-class functions | `() => ()` |
| Observer | No first-class functions | `List<(T) => ()>` |
| Factory | No fallible constructors | `named X = T where` |
| Null Object | No sum types | `T \| None` |
| Visitor | No pattern matching | `match` on unions |

---

## Why Safe Arithmetic by Default?

Because integer overflow is a bug. CPUs are finite. `a + b` returns `i32 | OverflowError`.

If you've proven it's safe, use `a +! b` with a required reason annotation.

---

## Why No if/else?

`if/else` enables deep nesting. Most developers have seen 7-level-deep conditionals.

Use:
- `match` for multi-way branching
- `when` for conditional side effects
- `? :` for simple binary choices

---

## Is This Language Production-Ready?

No. This is a design document. The language doesn't exist yet.

The book is being written before building the language. When the book is right, implementation follows.

---

## How Can I Contribute?

Challenge the design. Find holes in the reasoning. Propose alternatives.

The best contribution is finding a flaw before implementation, not after.

---

[← Appendix C: Historical Pain Points](appendix-c-history.md) | [Back to Index →](README.md)
