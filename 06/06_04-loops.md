# 6.4 Loops: Only `for`

The cognitive load argument applies to iteration as directly as it does to branching. Most languages offer a menu:

- `for` with initialization, condition, increment
- `for...in` or `foreach` for collections
- `while` for condition-based loops
- `do...while` for at-least-once
- `loop` or `forever` for infinite iteration
- Recursion as an alternative to all of the above

Each has advocates. Each appears in style guides with rules about when to prefer which. Each creates another decision point, another axis for inconsistency.

One loop construct might suffice:

```hindsight
for item in items {
    process(item)
}

for i in 0..10 {
    print(i)
}

for (key, value) in map {
    print("{key}: {value}")
}
```

`while` and `loop` might not be keywords at all. The parser could reject them with messages explaining alternatives:

```
ERROR: 'while' is not a keyword
  --> source.hs:5:1
   |
 5 | while count < 10 {
   | ^^^^^ unknown keyword
   |
HELP: Use iterator methods or restructure as a 'for' loop.
      For infinite iteration, use forever() from std.
```

The reasoning: `while` enables a category of bugs—off-by-one errors, infinite loops from forgotten increments—that `for` over iterators does not. Whether this restriction helps more than it hinders is part of what is being explored.

---

## Infinite Iteration

For event loops, servers, and other infinite iteration patterns:

```hindsight
for _ in forever() {
    let event = waitForEvent()
    match event {
        Shutdown => break,
        _ => handle(event),
    }
}
```

The `forever()` function from the standard library returns an iterator that never terminates. The pattern is explicit: this loop runs until broken. No condition to forget, no increment to miss.

However, infinite loops are a code smell more often than they are intentional. The compiler generates a warning:

```
WARNING: Infinite iteration with forever()
  --> source.hs:12:14
   |
12 | for _ in forever() {
   |          ^^^^^^^^^ this loop never terminates naturally
   |
NOTE: Infinite loops are appropriate for event loops, servers, and
      similar patterns. If this is intentional, acknowledge with:

      #[allow(infinite_loop)]
      for _ in forever() { ... }
```

The warning requires explicit acknowledgment. This is the same principle applied to wrapping arithmetic operators—the escape hatch exists, but using it should be a conscious decision, documented in the code. A reviewer seeing `#[allow(infinite_loop)]` knows the author considered the implications. A `forever()` without the annotation suggests the author may not have.

---

## Break and Continue

```hindsight
for item in items {
    when item.shouldSkip { continue }
    when item.isDone { break }
    process(item)
}
```

---

## Iterator Methods Over Loop Expressions

When a loop should produce a value, iterator methods are preferred:

```hindsight
// Finding
let found = items.find(|x| x.matches(query))

// Transforming
let doubled = items.map(|x| x * 2)

// Filtering
let valid = items.filter(|x| x.isValid)

// Testing
let hasValid = items.any(|x| x.isValid)
let allValid = items.all(|x| x.isValid)
```

These are expressions. Loops are statements. The distinction is intentional—it makes visible whether iteration is for effect or for value.

The lambda syntax (`|x| ...`) and the design of these iterator methods are explored further in Chapter 7: Functions.

---

> **On the History of Nesting**
>
> The problem is not new. Others have noticed and responded:
>
> **Dijkstra's structured programming (1968)** eliminated `goto` but introduced nesting as the alternative. The cure created its own disease.
>
> **Swift's `guard` (2014)** recognized the early-exit pattern and gave it syntax. Apple's engineers saw the same pyramid in Objective-C codebases and responded with a construct that could only exit scope.
>
> **Rust's `?` operator** addresses error propagation specifically—unwrap-or-return without nesting. A targeted solution to a common case.
>
> **Go's explicit error handling** takes yet another approach—errors as values, checked explicitly, with `if err != nil { return err }` as convention. The pattern remains flat because convention demands it.
>
> Each response reflects a different philosophy. What is explored here is one among several. Whether it is the right one depends on context, preference, and what tradeoffs matter most.

---

[← When & Ternary](06_03-when-ternary.md) | [Next: Blocks & Returns →](06_05-blocks-returns.md)
