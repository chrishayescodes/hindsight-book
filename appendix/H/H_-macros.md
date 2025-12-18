# Appendix H: Macros

> *"With great power comes great unreadability."*

---

This appendix explores whether Hindsight should include a macro system, and if so, what kind.

## The Question

Should Hindsight have macros at all?

| For Macros | Against Macros |
|------------|----------------|
| Reduce boilerplate | Add complexity |
| DSL creation | Two languages to learn |
| Compile-time computation | Harder to debug |
| Code generation | Tooling challenges |

---

## Macro System Options

### Option A: No Macros

The language provides enough abstraction through:
- Generics
- Higher-order functions
- Union types
- Pattern matching

If something can't be expressed, extend the language instead of adding macros.

**Pros:** Simpler, consistent, tooling-friendly
**Cons:** Some patterns require verbose code or language changes

---

### Option B: Hygienic Macros (Scheme/Rust style)

```hindsight
macro_rules! try {
    ($expr:expr) => {
        match $expr {
            Ok(value) => value,
            Err(e) => return Err(e),
        }
    }
}
```

**Pros:** Powerful, prevents name collisions
**Cons:** Complex, new syntax to learn

---

### Option C: Procedural Macros (Rust style)

Macros as programs that transform AST:

```hindsight
#[derive(Debug, Eq)]
type Person = { name: String, age: i32 }
```

**Pros:** Very powerful, can generate any code
**Cons:** Compile-time cost, harder to understand

---

### Option D: Compile-Time Functions (Zig style)

No separate macro language—just functions that run at compile time:

```hindsight
comptime fn generateFields(count: i32) -> List<Field> {
    // Regular Hindsight code, executed at compile time
}
```

**Pros:** One language, familiar semantics
**Cons:** Limited without AST access

---

## Current Status: Unexplored

The decision on macros is deferred. The language may not need them.

## If Macros Are Added

Requirements:
1. **Hygienic** — No accidental name capture
2. **Typed** — Macro errors at macro site, not expansion site
3. **Tooling-friendly** — IDE can expand, step through
4. **Opt-in complexity** — Simple code stays simple

---

**Status:** Exploration - Not decided

---

[← Appendix G: Memory Model](../G/G_-memory.md)
