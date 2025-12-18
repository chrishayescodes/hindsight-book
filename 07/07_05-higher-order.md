# 7.7 Higher-Order Functions

Functions that take or return other functions appear frequently in functional programming:

```hindsight
fn applyTwice(f: fn(i32) -> i32, x: i32) -> i32 {
    f(f(x))
}

let double = (x: i32) => x * 2;
applyTwice(double, 5);  // 20
```

Functions can return functions:

```hindsight
fn makeMultiplier(n: i32) -> fn(i32) -> i32 {
    (x: i32) => x * n
}

let triple = makeMultiplier(3);
triple(5);  // 15
```

Function types are written as `fn(ParamTypes) -> ReturnType`:

```hindsight
type UnaryOp = fn(i32) -> i32;
type BinaryOp = fn(i32, i32) -> i32;
type Effect = fn() -> ();

type Handler = {
    name: String,
    process: fn(Event) -> Response,
}
```

---

[← Closures](07_04-closures.md) | [Next: Generic Functions →](07_06-generics.md)
