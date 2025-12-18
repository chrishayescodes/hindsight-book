# 6.2 Match Expression

When branching is needed, `match` makes all paths explicit:

```hindsight
let message = match status {
    Active => "User is active",
    Inactive => "User is inactive",
    Banned { reason } => "Banned: {reason}",
}
```

Every branch returns a value. Every case must be handled:

```hindsight
type Status = Active | Inactive | Pending

let message = match status {
    Active => "active",
    Inactive => "inactive",
    // Compiler error: Non-exhaustive match. Missing: Pending
}
```

The compiler enforces completeness. A wildcard handles remaining cases:

```hindsight
let message = match status {
    Active => "active",
    _ => "not active",
}
```

---

## Guards

Guards add conditions to patterns. The `when` keyword appears here as well—it means "this arm applies when the condition holds":

```hindsight
let category = match age {
    n when n < 13 => "child",
    n when n < 20 => "teenager",
    n when n < 65 => "adult",
    _ => "senior",
}
```

The symmetry is intentional: `when` always means conditional execution, whether in a match arm or as a standalone statement.

---

## Binary Conditions

This is where the union type insight becomes concrete. A boolean is `true | false`. Matching on it looks like matching on any other union:

```hindsight
match user.isAdmin {
    true => showAdminPanel(),
    false => showUserPanel(),
}
```

This is not a special case. It is the same pattern matching used for `Result`, for `Option`, for any discriminated union. The boolean just happens to have two variants named `true` and `false`.

This is more verbose than `if user.isAdmin { ... } else { ... }`. That verbosity is the point—it reveals that boolean branching is pattern matching, not something fundamentally different. The developer sees the same syntax whether branching on a boolean, an error type, or a payment method. One mental model applies everywhere.

---

> **A Rob Pike fan might ask:**
>
> "Go has `if/else` and the code is fine. The problem isn't the construct—it's discipline. Good programmers write flat code. You're punishing everyone for the mistakes of the undisciplined."
>
> The counterargument: discipline scales poorly. In a team of ten, one might lack it. In a codebase of ten years, discipline erodes. In an industry with high turnover, discipline walks out the door.
>
> Go's own style guide recommends "prefer early returns"—an admission that the problem exists and requires external constraint. Hindsight explores what happens when the constraint is structural rather than cultural.
>
> Whether the tradeoff is worth it depends on context. Perhaps not.

---

## Predicate Order: Complex to Default

Pattern matching has an inherent structure: the first matching pattern wins. This creates a natural ordering from most specific to most general—from complex predicates to default behavior.

Consider how traditional `if/else` chains handle a pricing calculation:

```javascript
function getDiscount(customer) {
    if (customer.isEmployee && customer.yearsOfService > 10) {
        return 0.30;
    } else if (customer.isEmployee) {
        return 0.20;
    } else if (customer.isPremium && customer.totalPurchases > 10000) {
        return 0.15;
    } else if (customer.isPremium) {
        return 0.10;
    } else {
        return 0.0;
    }
}
```

The ordering matters. If the general "employee" case came before the "senior employee" case, the specific logic would never execute. This ordering is implicit—enforced by programmer discipline, easy to get wrong.

With union types and guards, the same logic becomes:

```hindsight
fn getDiscount(customer: Customer) -> Decimal {
    match customer {
        Employee { yearsOfService } when yearsOfService > 10 => 0.30,
        Employee _ => 0.20,
        Premium { totalPurchases } when totalPurchases > 10000 => 0.15,
        Premium _ => 0.10,
        _ => 0.0,
    }
}
```

The structure is the same, but something has changed: the union type makes the categories explicit. An `Employee` is not a `Premium` is not a regular customer. The pattern matching ensures every category is addressed.

The compiler can warn when patterns overlap unnecessarily or when a more general pattern shadows a more specific one. The ordering becomes visible and verifiable.

---

[← Fewer Constructs](06_01-fewer-constructs.md) | [Next: When & Ternary →](06_03-when-ternary.md)
