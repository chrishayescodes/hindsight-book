# Chapter 3: Variables & Mutability

> *"If you shouldn't do it, you can't do it."*

---

Hindsight's position on variables borrows from Rust and functional programming: immutable by default, mutation when explicitly requested. This isn't novel—it's a deliberate adoption of patterns that have proven themselves elsewhere.

This is what "hindsight" means in practice: not just learning from mistakes, but recognizing what worked. Rust got this right. So did ML, Haskell, and others in the functional tradition. When a pattern has a decade of production use proving its value, the hindsight move is adoption, not reinvention.

What did Rust's decade of production use teach?

- **Immutable by default catches bugs.** When mutation requires `mut`, every mutable binding becomes visible. Code reviewers can scan for `mut` and ask "why does this need to change?" The default forces justification.

- **Explicit mutation communicates intent.** A function signature with `&mut` tells readers something important: this function changes things. Without that signal, readers must trace through implementation to understand what might be modified.

- **The compiler becomes an ally.** Rust's borrow checker is famously strict—but developers who push through the learning curve report catching entire categories of bugs at compile time that would have been runtime mysteries in other languages.

Hindsight doesn't adopt Rust's ownership model (that's for systems programming, not enterprise web development). But the lesson about mutability defaults transfers directly.

What follows is how these ideas manifest in practice.

---

## 3.1 Design Philosophy

Immutability by default. Mutation when explicitly requested.

Most bugs come from unexpected mutation — someone changed a value you thought was stable. Hindsight makes the safe choice the default choice.

---

## 3.2 Variable Declarations

### Immutable Binding (Default)

```hindsight
let x = 5;
x = 6;  // ERROR: Cannot reassign immutable binding
```

`let` creates an immutable binding. The value cannot be changed after initialization.

### Mutable Binding (Opt-In)

```hindsight
let mut counter = 0;
counter = counter + 1;  // OK: explicitly mutable
```

`let mut` creates a mutable binding. The `mut` keyword signals "this value will change" to readers.

### Inference and Explicit Types

```hindsight
let x = 5;           // Inferred as i32
let y: i64 = 5;      // Explicit type annotation
let z: String = "";  // Required when inference is ambiguous
```

Type inference is used where unambiguous. Explicit annotations are required when:
- The type cannot be inferred
- You want to document the intent
- You want a different type than would be inferred

---

## 3.3 No Uninitialized Variables

```hindsight
let x: i32;      // ERROR: Variable must be initialized
let x: i32 = 0;  // OK: explicitly initialized
```

Every variable must have a value at declaration. This prevents:
- Use-before-initialization bugs
- Null/undefined-like states
- "Maybe it has a value, maybe not" ambiguity

---

## 3.4 Nullability Model

There is no `null`. Absence is explicit via union types:

```hindsight
// Instead of nullable types
let name: String | None = None;

// Pattern match to use
match name {
    String s => print("Hello, {s}"),
    None => print("Hello, stranger"),
}
```

### Optional Shorthand

```hindsight
// These are equivalent:
let name: String? = None;
let name: String | None = None;
```

The `?` suffix is sugar for `| None`.

### Safe Access

```hindsight
let user: User | None = findUser(id);

// Must handle None case
let displayName = match user {
    User u => u.name,
    None => "Anonymous",
};

// Or use conditional access (returns T | None)
let maybeName = user?.name;  // String | None
```

---

### Sidebar: The Billion-Dollar Mistake in Practice

Tony Hoare called null his "billion-dollar mistake"—a feature he added to ALGOL in 1965 simply because it was easy to implement. Sixty years later, null pointer exceptions remain one of the most common sources of production bugs.

This section is what "no null" looks like in practice. Not a philosophical stance, but actual syntax.

The `String | None` union type forces the question: what happens when there's no value? The compiler won't allow the question to be ignored. Every code path that might produce absence must be handled—not by convention, not by code review, but by the type system itself.

Is this more verbose than nullable types? Sometimes. The `match` expression requires more keystrokes than assuming a value exists.

But the verbosity is the point. It makes absence visible. It forces the conversation about what should happen when data is missing. That conversation happens at write time, in the editor, with compiler feedback—not at runtime, in production, with customer impact.

---

## 3.5 Shadowing Rules

Shadowing is allowed — a new binding can reuse a name:

```hindsight
let x = "hello";
let x = x.length();  // x is now i32, not String
let x = x * 2;       // x is now 10
```

### Why Allow Shadowing?

- Transforms without inventing names (`x`, `x2`, `x3`... is noise)
- Clear intent: "I'm done with the old value"
- Immutability preserved: each `let` is a new binding

### Shadowing vs Mutation

```hindsight
// Shadowing — creates new binding
let x = 5;
let x = 6;   // New x, old x is gone

// Mutation — changes existing binding
let mut x = 5;
x = 6;       // Same x, different value
```

Shadowing creates a new value. Mutation changes an existing value. They're different operations with different semantics.

---

### A Note on Shadowing Debates

Some style guides prohibit shadowing, viewing it as confusing—"wait, which `x` are we talking about?" This is a reasonable concern.

Hindsight allows shadowing because the alternative is often worse: inventing meaningless names (`x`, `x2`, `xParsed`, `xValidated`) that add noise without adding clarity. When a value is transformed and the old version is no longer needed, reusing the name can be cleaner than the proliferation of suffixes.

The key distinction: shadowing preserves immutability. Each `let` creates a new binding. The old value isn't mutated; it's replaced. This is different from `let mut`, where the same binding holds different values over time.

Whether this tradeoff is correct is a matter of taste. Hindsight's position: shadowing is allowed, but mutation requires `mut`.

---

## 3.6 Block Scoping

Variables are scoped to their enclosing block:

```hindsight
let x = 1;
{
    let x = 2;        // Shadows outer x
    let y = 3;        // Only visible in this block
    print(x);         // 2
}
print(x);             // 1
print(y);             // ERROR: y not in scope
```

---

## 3.7 Constants

Compile-time constants use uppercase convention:

```hindsight
const MAX_RETRIES = 3;
const API_ENDPOINT = "https://api.example.com";
const TIMEOUT_MS = 30000;
```

Constants must be:
- Compile-time evaluable
- Immutable (always, no `mut` option)
- Used for configuration that never changes at runtime

---

## 3.8 Summary

| Feature | Syntax | Notes |
|---------|--------|-------|
| Immutable | `let x = value` | Default, cannot reassign |
| Mutable | `let mut x = value` | Explicitly opt into mutation |
| Optional | `T?` or `T \| None` | No null, explicit absence |
| Shadowing | Allowed | New binding, same name |
| Constants | `const NAME = value` | Compile-time, always immutable |

**Key Principle:** The default is safe. Escape to unsafe explicitly.

---

[← Chapter 2: Philosophy](02_-philosophy.md) | [Chapter 4: Type System →](04-types.md)
