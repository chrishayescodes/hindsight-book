# 7.6 Closures

Anonymous functions capture their environment:

```hindsight
let multiplier = 3;
let multiply = (x: i32) => x * multiplier;

multiply(5);  // 15
```

The closure borrows `multiplier` from its enclosing scope. Captures are immutable by default—the closure can read the value but not modify it.

Type annotations on closure parameters can often be inferred from context:

```hindsight
let numbers = [1, 2, 3, 4, 5];

let doubled = numbers.map(x => x * 2);
let evens = numbers.filter(x => x % 2 == 0);
```

Multi-line closures use braces:

```hindsight
let process = (x: i32) => {
    let y = x * 2;
    let z = y + 1;
    z
};
```

---

## No Special Partial Application

Some languages provide special syntax for partial application—applying some arguments now, the rest later. Haskell curries by default. Scala offers placeholder syntax. These features add convenience but introduce questions: What's the function's actual arity? Which arguments are applied?

The observation here is that closures already handle partial application explicitly:

```hindsight
fn add(a: i32, b: i32) -> i32 { a + b }

// Partial application via closure
let add5 = (b: i32) => add(5, b);

add5(3);  // 8
```

The closure makes the mechanism visible. No special rules about currying. No ambiguity about arity. The trade-off is verbosity; the benefit is clarity.

---

[← Pipes](07_03-pipes.md) | [Next: Higher-Order Functions →](07_05-higher-order.md)
