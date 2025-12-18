# 7.11-7.12 No Function Overloading & Summary

## 7.11 No Function Overloading

Function overloading—multiple functions with the same name but different signatures—does not appear in this exploration.

The appeal of overloading is clear. A single `add` function could work on integers, floats, strings, and vectors. The compiler selects the right implementation based on argument types. Convenience.

But the cost emerges in complex codebases. "Which `add` am I calling?" becomes a question that requires reading multiple files, understanding implicit conversions, and reasoning about overload resolution rules. C++ programmers learn these rules as a specialized skill. IDE tooling exists specifically to answer "which overload was selected?"

```hindsight
// Instead of overloading:
fn add(a: i32, b: i32) -> i32
fn add(a: f64, b: f64) -> f64  // NOT ALLOWED

// Explicit alternatives:
fn addInt(a: i32, b: i32) -> i32
fn addFloat(a: f64, b: f64) -> f64

// Or a generic with constraints:
fn add<T: Numeric>(a: T, b: T) -> T
```

The generic version serves most legitimate use cases. When different types genuinely require different implementations, different names make the distinction visible.

---

> **A Casey Muratori fan might ask:**
>
> *"Show me the assembly. What's the actual cost of these generics versus hand-specialized code?"*
>
> Performance characteristics depend heavily on the compilation target—here, WebAssembly. Monomorphization (generating specialized code for each type) eliminates runtime dispatch but increases code size. The trade-offs differ from native x86 compilation. This exploration does not yet include benchmark data; the question deserves concrete answers before the approach could be recommended for performance-sensitive contexts.

---

## 7.12 What This Enables

The pieces connect in ways that may not be immediately obvious.

Union types mean functions declare their failure modes: `fn parse(s: String) -> i32 | ParseError`. Pattern matching means callers must handle those modes. Methods on variants mean state machines are checked at compile time. Pipes mean function composition without naming collision complexity.

An enterprise workflow might look like:

```hindsight
fn processOrder(request: OrderRequest) -> OrderConfirmation | OrderError {
    request
        |> validateItems
        |> checkInventory
        |> calculatePricing
        |> match {
            ValidOrder order => order
                |> createOrder
                |> chargePayment
                |> sendConfirmation,
            ValidationError e => OrderError.Invalid(e),
            InventoryError e => OrderError.OutOfStock(e),
            PricingError e => OrderError.PricingFailed(e),
        }
}
```

Each function in the pipeline declares its possible outcomes. The match handles them. The types flow through. Nothing is hidden.

Whether this scales to large codebases, whether the verbosity becomes burdensome, whether the approach holds up under real production pressure—these remain open questions. The exploration continues.

---

> **On Overloading and Indecision**
>
> Overloading is, in a sense, a form of indecision. Rather than choosing one implementation or giving different operations different names, the language accepts all options and resolves them implicitly.
>
> This connects to a pattern observed earlier. Indecision feels safe—it avoids the discomfort of commitment, the vulnerability of choosing wrong. But it accumulates. Each implicit resolution is a question future readers must answer. Each "the compiler figures it out" is cognitive load deferred.
>
> The observation, perhaps wrong, is that explicit choices compound into clarity the same way implicit choices compound into confusion.

---

## Summary

Functions in this exploration follow a principle: make the behavior visible. Types at boundaries declare contracts. Pipes show data flow direction. Explicit names distinguish operations that implicit resolution would blur.

A function has one signature. A method is just syntax for a function's first parameter. Methods on variants encode state machine rules in the type system. Closures handle partial application explicitly.

Whether these choices produce better outcomes than familiar alternatives—overloaded methods, extension syntax, implicit currying—remains to be seen in practice. The exploration proceeds from documented problems to possible responses, not from authority to prescription.

---

[← Parameters](07_07-parameters.md) | [Chapter 8: Errors & Faults →](../08/08_-errors-and-faults.md)
