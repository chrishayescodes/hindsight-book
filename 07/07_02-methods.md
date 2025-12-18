# 7.3-7.4 Methods as Syntax & Methods on States

## 7.3 Methods as Syntax

An early question in this exploration was whether methods should be a separate concept from functions. Languages handle this differently. Java makes methods the primary unit; standalone functions don't exist. Haskell treats everything as functions; methods are implemented through type classes. Go splits the difference with receiver syntax.

The simplest answer might be: methods are just functions with a convenient calling convention.

```hindsight
// These are equivalent:
fn fullName(p: Person) -> String {
    "{p.firstName} {p.lastName}"
}

fn (self: Person) fullName() -> String {
    "{self.firstName} {self.lastName}"
}
```

The second form places the first parameter before the function name, enabling dot-call syntax:

```hindsight
let name = person.fullName();
```

The compiler treats `person.fullName()` identically to `fullName(person)`. No new concept is introduced. No separate method resolution system exists. It is functions all the way down.

### Mutable Receivers

When a method modifies its receiver, `mut` makes this explicit:

```hindsight
fn (self: mut Counter) increment() {
    self.value = self.value + 1;
}
```

Without `mut`, the receiver is borrowed immutably. The signature communicates intent: calling `increment` will change state.

---

## 7.4 Methods on States

Something interesting emerges when methods target specific union variants rather than entire types. Consider an order workflow:

```hindsight
type Order =
    | Draft { items: List<Item>, customer: Customer }
    | Submitted { items: List<Item>, customer: Customer, submittedAt: Instant }
    | Paid { items: List<Item>, customer: Customer, submittedAt: Instant, payment: PaymentInfo }
```

Methods can attach to specific states:

```hindsight
fn (self: Draft) submit() -> Submitted {
    Submitted { ..self, submittedAt: Instant.now() }
}

fn (self: Submitted) pay(info: PaymentInfo) -> Paid {
    Paid { ..self, paidAt: Instant.now(), payment: info }
}

fn (self: Paid) refund() -> Refunded {
    Refunded { ..self, refundedAt: Instant.now() }
}
```

The type system now encodes state machine transitions. Calling `submit()` on a `Paid` order doesn't just fail at runtime—it fails to compile. Calling `pay()` on a `Draft` is not a logic error to catch in testing; it's a type error caught before the code runs.

This pattern appears in academic literature under names like "typestate" or "session types." The observation here is that no special machinery is required. Union types combined with variant-specific methods produce the behavior naturally.

---

> **A Rust community member might ask:**
>
> *"How are lifetimes handled? What about borrowing semantics?"*
>
> This is a fair question that exposes a scope limitation. The exploration targets WebAssembly with garbage collection, where ownership and lifetimes have different characteristics than systems programming contexts. Rust's borrow checker solves real problems in memory-unsafe environments; whether the same complexity is justified when targeting WASM-GC remains an open question this exploration does not fully resolve.

---

[← Function Declaration](07_01-declarations.md) | [Next: Pipes →](07_03-pipes.md)
