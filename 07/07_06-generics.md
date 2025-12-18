# 7.8 Generic Functions

Functions can be parameterized over types:

```hindsight
fn identity<T>(x: T) -> T {
    x
}

fn first<T>(list: List<T>) -> T | None {
    match list {
        Cons { head, .. } => head,
        Empty => None,
    }
}

fn map<A, B>(list: List<A>, f: fn(A) -> B) -> List<B> {
    match list {
        Empty => Empty,
        Cons { head, tail } => Cons {
            head: f(head),
            tail: map(tail, f)
        },
    }
}
```

The type parameters appear in angle brackets after the function name. Constraints on type parameters—requiring that `T` supports certain operations—would use a mechanism explored in a later chapter.

---

[← Higher-Order Functions](07_05-higher-order.md) | [Next: Parameters →](07_07-parameters.md)
