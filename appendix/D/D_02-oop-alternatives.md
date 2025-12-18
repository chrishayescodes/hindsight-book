# Appendix D: Frequently Asked Questions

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

[← Errors & Null](D_01-errors-null.md) | [Next: Design & Status →](D_03-design-misc.md)
