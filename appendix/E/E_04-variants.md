# E.5 Methods on Variants: The Go Connection

## Go's Receiver Functions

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

---

## The Key Difference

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

---

## Hindsight's Synthesis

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

---

## Comparison Table

| Aspect | Go | Hindsight |
|--------|-----|-----------|
| Receiver syntax | `func (r Type) Name()` | `fn (r: Type) name()` |
| Methods on defined types | Yes | Yes |
| Sum types | No (use interfaces) | Yes (first-class) |
| Method restricts to variant | N/A | Yes — compile-time enforcement |
| Invalid call | Runtime panic or silent wrong behavior | Compile error |

---

## What This Replaces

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

---

## Rust Comparison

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

[← The Honest Assessment](E_03-assessment.md) | [Next: Summary →](E_05-summary.md)
