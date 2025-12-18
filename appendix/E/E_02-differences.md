# E.3 What's Actually Different

## No if/else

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

---

## Built-in Actor Model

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

---

## Explicit Async State Machines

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

---

## Richer Type Constraints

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

---

## Methods on Union Variants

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

This is explored further in [Methods on Variants](E_04-variants.md).

---

## DSLs for Boundaries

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

---

## Target Audience

F# is general-purpose, targeting the .NET ecosystem. It's used for finance, data science, web development, and more.

Hindsight is laser-focused on enterprise web development. This narrower scope allows more opinionated defaults—but limits applicability.

---

[← The F# Question](E_01-fsharp.md) | [Next: The Honest Assessment →](E_03-assessment.md)
