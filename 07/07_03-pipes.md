# 7.5 Why Not Extension Methods?

Enterprise codebases often want to add methods to types they don't control. C# provides extension methods for this. Kotlin has the same feature. The appeal is clear: `myString.validate()` reads more naturally than `validate(myString)`.

But consider what happens with a type as common as `String`. Every function in a codebase that takes a `String` as its first parameter could become a method on `String`. Autocomplete becomes overwhelming. Name collisions multiply. Resolution rules grow complex.

```hindsight
fn validate(s: String) -> bool { ... }
fn sanitize(s: String) -> String { ... }
fn parse(s: String) -> i32 { ... }
fn log(s: String) -> () { ... }
fn hash(s: String) -> u64 { ... }
fn encrypt(s: String, key: Key) -> Bytes { ... }
// ... hundreds more in any real codebase
```

C# requires explicit `this` declarations to limit the problem. Go restricts methods to types in the same package. Rust uses impl blocks with orphan rules. Each solution adds complexity to manage a feature that seemed simple.

The observation that emerges: pipes might be simpler.

```hindsight
input
    |> validate
    |> sanitize
    |> save
```

The pipe operator inserts the left side as the first argument of the right side. No resolution rules. No collision management. No new concepts. The rule is exhaustive: `x |> f` becomes `f(x)`, and `x |> f(y)` becomes `f(x, y)`.

A clean separation emerges. Dot syntax accesses methods built into types—operations that are fundamental to the type's identity, defined by the standard library. Pipe syntax applies functions to values—operations defined in application code.

```hindsight
// Built-in methods (dot)
let len = myString.length();
let upper = myString.toUpperCase();

// Your functions (pipe)
let result = myString
    |> validate
    |> sanitize
    |> save;
```

The syntax itself communicates provenance. No mental lookup required.

---

[← Methods](07_02-methods.md) | [Next: Closures →](07_04-closures.md)
