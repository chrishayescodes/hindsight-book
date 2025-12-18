# Chapter 3: Variables & Mutability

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

[← Declarations](03_01-declarations.md) | [Next: Shadowing →](03_03-shadowing.md)
