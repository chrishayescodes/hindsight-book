# 7.2 Function Declaration

Functions require explicit types for parameters and return values:

```hindsight
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn greet(name: String) -> String {
    "Hello, {name}!"
}

fn log(message: String) -> () {
    print(message);
}
```

The syntax follows a consistent pattern: `fn name(param: Type, ...) -> ReturnType { body }`. Parameters require type annotations—no inference at function boundaries. Return types are explicit, with `()` indicating functions that return nothing. The last expression is returned, or `return` enables early exit.

The types at the boundary tell the story: what goes in, what comes out. When a signature includes a union type like `i32 | CalculationError`, the function's failure modes become part of its contract rather than a surprise buried in documentation or discovered at runtime.

```hindsight
fn calculateOrderTotal(
    items: List<LineItem>,
    discounts: List<Discount>,
) -> Money | CalculationError {
    let subtotal = items
        |> map(item => item.price * item.quantity)
        |> sum();

    let discountAmount = discounts
        |> filter(d => d.appliesTo(items))
        |> map(d => d.calculate(subtotal))
        |> sum();

    match subtotal - discountAmount {
        result where result >= Money.zero() => result,
        _ => CalculationError.NegativeTotal,
    }
}
```

---

[← What History Teaches](07_00-intro.md) | [Next: Methods →](07_02-methods.md)
