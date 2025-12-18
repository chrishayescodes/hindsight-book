# Appendix E: Language Comparison

> *"Good artists copy, great artists steal."*
> — Attributed to Picasso (probably misattributed)

---

## E.1 The F# Question

A reasonable question when reading this specification: "Didn't you just reinvent F#?"

The honest answer: **substantially, yes**. But also no, in some interesting ways.

---

## E.2 What's Essentially F#

The core of Hindsight is ML-family DNA, and F# is the most mainstream language in that lineage for enterprise development:

| Hindsight | F# |
|-----------|-----|
| `type Order = Draft \| Submitted \| Paid` | Discriminated unions (F# popularized the term) |
| `let x = 5` (immutable default) | Same |
| `let mut x = 5` | `let mutable x = 5` |
| `T \| None` / `T?` | `Option<T>` |
| `T \| Error` return types | `Result<T, Error>` |
| Pattern matching + exhaustiveness | Same, since ML (1973) |
| No null | Same (mostly—F# has some .NET interop leakage) |
| Pipe operator | F#'s signature feature |
| Type inference | Same |
| No function overloading | Same |
| Named types wrapping primitives | Single-case discriminated unions |

The "make illegal states unrepresentable" philosophy cited in Chapter 4 comes from Yaron Minsky, speaking about OCaml at Jane Street. Scott Wlaschin's *Domain Modeling Made Functional*—referenced throughout this book—is an F# book.

This isn't coincidental. F# got these things right. Hindsight's position is that these ideas should be the *default* in more languages, not confined to the ML family.

---

## E.3 What's Actually Different

### No if/else

F# has if/else. Hindsight forbids it entirely.

```fsharp
// F# — allowed
let message = if age < 18 then "minor" else "adult"
```

```hindsight
// Hindsight — use match or when
let message = match age {
    _ where age < 18 => "minor",
    _ => "adult",
};

// Or ternary for simple cases
let message = age < 18 ? "minor" : "adult";
```

F# kept if/else for pragmatism. Hindsight takes the "match is better" position to its logical extreme, arguing that if/else encourages nesting while match encourages flat, exhaustive case analysis.

### Built-in Actor Model

F# doesn't have actors natively. Enterprise F# projects use libraries like Akka.NET or roll their own.

Hindsight makes actors first-class:

```hindsight
actor OrderProcessor(id: OrderId) {
    state: OrderState,

    fn receive(msg: OrderMessage) -> OrderState {
        match (state, msg) {
            (Draft d, Submit) => Submitted { ..d, submittedAt: Instant.now() },
            // ...
        }
    }
}
```

The argument: if state machines are the right model for business processes (they often are), the language should support them directly rather than through library ceremony.

### Explicit Async State Machines

F# uses computation expressions (async workflows), which are ergonomically similar to async/await:

```fsharp
// F#
async {
    let! a = step1()
    let! b = step2(a)
    return b
}
```

Hindsight's position is that this hides the state machine:

```hindsight
// Hindsight — state is explicit
type ProcessState =
    | NotStarted
    | Step1Complete { a: A }
    | Step2Complete { a: A, b: B }
    | Failed { error: Error, at: ProcessState }

fn process(state: ProcessState) -> ProcessState {
    match state {
        NotStarted => Step1Complete { a: step1() },
        Step1Complete { a } => Step2Complete { a, b: step2(a) },
        // ...
    }
}
```

Whether this verbosity is worth the explicitness is genuinely debatable. F#'s approach is more ergonomic; Hindsight's approach makes persistence and resumption trivial.

### Richer Type Constraints

F#'s type constraints are limited to generic constraints. Hindsight's `where` clauses embed validation directly:

```fsharp
// F# — use a private constructor + smart constructor
type PositiveInt = private PositiveInt of int
module PositiveInt =
    let create n = if n > 0 then Some (PositiveInt n) else None
```

```hindsight
// Hindsight — constraint in the type
named PositiveInt = i32 where . > 0;
```

The Hindsight version is terser, but the F# version is more explicit about where validation happens. Both achieve the same goal: if you have a `PositiveInt`, it's positive.

### Methods on Union Variants

This is perhaps the most syntactically novel feature. F# doesn't support methods on specific discriminated union cases:

```fsharp
// F# — method on the union type, must handle all cases or guard
type Order = Draft of DraftData | Submitted of SubmittedData | Paid of PaidData

// Can't do: member (Draft d).Submit() = ...
// Must do:
module Order =
    let submit order =
        match order with
        | Draft d -> Submitted { ... }
        | _ -> failwith "Can only submit drafts"  // Runtime check
```

```hindsight
// Hindsight — method on the variant
fn (d: Draft) submit() -> Submitted {
    Submitted { ..d, submittedAt: Instant.now() }
}

// Can't call submit() on Paid — compile error
```

This is explored further in Section E.5.

### DSLs for Boundaries

Hindsight's `http { }`, `sql { }`, and similar blocks with typed failure modes don't have a direct F# equivalent:

```hindsight
let result = http {
    POST "/orders"
    body: order
    timeout: 30s
    retry: conservative
};
// Returns: Order | HttpError | Uncertain
```

F# has type providers for compile-time safety (SQL type providers are excellent), but the syntax and failure mode typing are different. Hindsight's DSLs are more prescriptive; F#'s type providers are more flexible.

### Target Audience

F# is general-purpose, targeting the .NET ecosystem. It's used for finance, data science, web development, and more.

Hindsight is laser-focused on enterprise web development. This narrower scope allows more opinionated defaults—but limits applicability.

---

## E.4 The Honest Assessment

Hindsight is an opinionated F# variant that:

- **Removes** features F# kept for pragmatism (if/else, classes, .NET interop)
- **Adds** opinions F# left to libraries (actors, retry strategies, circuit breakers)
- **Includes** ergonomic sugar F# lacks (spread operator, inline `where` clauses)
- **Targets** a narrower domain (enterprise web, not general-purpose)

If F# and Rust had a child raised by a DDD consultant, it would look a lot like Hindsight.

That's not a criticism—F# is excellent, and being in the same family is a compliment. The question is whether Hindsight's differences justify a new language or whether they're library and linting concerns on top of F#.

Arguments for a new language:
- Syntax matters for adoption; F#'s ML heritage can feel foreign
- Some features (methods on variants, DSL blocks) require language-level support
- A clean slate avoids .NET baggage

Arguments against:
- F# already exists and has a mature ecosystem
- Most differences could be libraries + style guides
- Starting from scratch means rebuilding everything

This book doesn't resolve that question. It explores what the language *would* look like if built. Whether it *should* be built is a different conversation.

---

## E.5 Methods on Variants: The Go Connection

### Go's Receiver Functions

Hindsight's method syntax borrows from Go:

```go
// Go — method with receiver
func (d Draft) Submit() Submitted {
    return Submitted{Items: d.Items, SubmittedAt: time.Now()}
}

// Called as
order.Submit()
```

Go's approach: define methods on types using a receiver parameter before the function name. Clean, explicit, no inheritance.

### The Key Difference

Go doesn't have sum types. `Draft` and `Submitted` would be separate struct types with no compile-time relationship:

```go
type Draft struct { Items []Item }
type Submitted struct { Items []Item; SubmittedAt time.Time }
type Paid struct { /* ... */ }

// No way to say "Order is one of these"
// Simulate with an interface:
type Order interface {
    isOrder()
}
func (d Draft) isOrder() {}
func (s Submitted) isOrder() {}
func (p Paid) isOrder() {}
```

The interface marker works, but it's a convention—nothing stops you from calling `Submit()` on a `Paid` order if you have access to a `Paid` value.

### Hindsight's Synthesis

Hindsight combines Go's receiver syntax with ML's discriminated unions:

```hindsight
type Order =
    | Draft { items: List<Item> }
    | Submitted { items: List<Item>, submittedAt: Instant }
    | Paid { ... }

fn (d: Draft) submit() -> Submitted {
    Submitted { ..d, submittedAt: Instant.now() }
}
```

The compiler knows `Draft` is a variant of `Order`. The method `submit()` exists only on `Draft`. Calling `submit()` on a `Paid` order isn't a runtime error—it's a compile error. The method doesn't exist on that variant.

### Comparison Table

| Aspect | Go | Hindsight |
|--------|-----|-----------|
| Receiver syntax | `func (r Type) Name()` | `fn (r: Type) name()` |
| Methods on defined types | Yes | Yes |
| Sum types | No (use interfaces) | Yes (first-class) |
| Method restricts to variant | N/A | Yes — compile-time enforcement |
| Invalid call | Runtime panic or silent wrong behavior | Compile error |

### What This Replaces

In traditional OOP, state-specific behavior uses runtime guards:

```csharp
class Order {
    public OrderStatus Status { get; set; }

    public void Submit() {
        if (Status != OrderStatus.Draft)
            throw new InvalidOperationException("Can only submit drafts");
        Status = OrderStatus.Submitted;
        SubmittedAt = DateTime.Now;
    }
}
```

Problems:
- The guard is runtime—wrong calls compile fine
- The exception is hidden control flow
- Every method needs its own guard
- Nothing prevents adding a `Ship()` call that forgets the guard

Hindsight's approach makes the guard structural:

```hindsight
fn (d: Draft) submit() -> Submitted { ... }
fn (s: Submitted) pay(payment: PaymentInfo) -> Paid { ... }
fn (p: Paid) ship(tracking: TrackingNumber) -> Shipped { ... }
```

- Invalid transitions don't compile
- No guards to write or forget
- The type system *is* the state machine
- Adding a new transition means adding a method to the right variant

### Rust Comparison

Rust has both enums (sum types) and impl blocks, but doesn't allow implementing methods on specific variants:

```rust
enum Order {
    Draft { items: Vec<Item> },
    Submitted { items: Vec<Item>, submitted_at: Instant },
}

impl Order {
    fn submit(self) -> Order {
        match self {
            Order::Draft { items } => Order::Submitted {
                items,
                submitted_at: Instant::now()
            },
            _ => panic!("Can only submit drafts"),  // Runtime
        }
    }
}
```

Rust requires matching inside the method. The method exists on all `Order` values; it just panics on wrong variants.

Hindsight's variant methods are syntactic sugar that the compiler could desugar to something similar—but the sugar matters. It makes the valid transitions visible in the type signature, not hidden in match arms.

---

## E.6 Summary

| Language | Relationship to Hindsight |
|----------|---------------------------|
| **F#** | Parent. Core type system is essentially F# with different syntax. |
| **Rust** | Sibling. Shares `let`/`let mut`, pattern matching, no null. Diverges on ownership (Hindsight doesn't have it) and method syntax. |
| **Go** | Inspiration for receiver syntax. No sum types means Go can't express variant-specific methods. |
| **TypeScript** | Shares union types, structural typing intuitions. Hindsight is more restrictive (nominal named types). |
| **Haskell** | Grandparent. ML lineage. Hindsight is less pure, more pragmatic. |
| **Erlang/Elixir** | Inspiration for actor model and "let it crash" philosophy. |

Hindsight is a synthesis. The goal isn't novelty—it's combining proven ideas in a coherent package optimized for a specific domain.

The ideas aren't new. The combination might be.

---

[← Appendix D: FAQ](appendix-d-faq.md)
