# Chapter 6: Control Flow

> *"Deep nesting has hidden bugs for fifty years. The syntax that enables it can be removed."*

---

## The Problem Is Known

Open any production codebase of sufficient age and a pattern emerges. Functions begin flat, then descend into nested conditions. Each `if` begets another. Validation wraps validation. The actual work—the reason the function exists—hides somewhere in the center, indented five or six levels deep.

This is not speculation. It is observed, documented, and lamented. Style guides universally advise "prefer early returns." Linters measure cyclomatic complexity and nesting depth. The terms "arrow code" and "pyramid of doom" exist because the shape is recognizable. Code reviewers repeat "can you flatten this?" across decades and languages.

The pattern has a name because it is common. It is common because `if/else` enables it. And `if/else` exists in nearly every language designed in the past fifty years.

A question emerges: if `if/else` enables the problem, what happens when it is simply unavailable?

---

## Booleans Are Union Types

Before exploring what might replace `if/else`, it is worth asking: what *is* `if/else`?

Consider: a boolean is not a primitive. It is a union type with exactly two variants:

```hindsight
type Bool = true | false
```

If that is true, then `if condition { a } else { b }` is not a distinct construct. It is syntactic sugar for:

```hindsight
match condition {
    true => a,
    false => b,
}
```

The `if/else` keywords do not do anything that `match` does not already do. They are a shortcut—a way to avoid writing out the pattern match explicitly.

Shortcuts have costs. They hide what is actually happening. A developer who learns `if/else` as a primitive concept must later unlearn it when they encounter pattern matching. They must realize that boolean branching was always just a special case of discriminated union matching—the union happens to have two variants named `true` and `false`.

What if the shortcut did not exist? What if branching on booleans looked like what it actually is—pattern matching on a two-variant type?

This is the philosophical foundation for removing `if/else`. It is not merely that `if/else` enables nesting (though it does). It is that `if/else` is redundant in a language with exhaustive pattern matching on union types.

---

> **On Booleans and Union Types**
>
> The insight that `Bool = true | false` is not new. ML recognized this in 1973. Haskell made it explicit. Rust's `bool` is a primitive for performance, but conceptually it behaves like an enum with two variants.
>
> What is less common is taking the insight seriously at the syntax level. Most languages treat boolean branching as special—a dedicated construct with its own keywords and rules. Pattern matching is something else, learned later, applied to "complex" types.
>
> This creates a conceptual gap. Beginners learn `if/else` as fundamental. Later they learn pattern matching. The connection between them—that `if` is just pattern matching on a two-variant type—often never becomes explicit. Two mental models coexist where one would suffice.
>
> What if there were no gap? What if boolean branching looked like what it is from the start?
>
> The cost is verbosity. `match x { true => a, false => b }` is longer than `if x { a } else { b }`. The benefit, perhaps, is a simpler mental model—one concept (pattern matching) instead of two (pattern matching plus boolean branching).
>
> Whether this tradeoff is worthwhile depends on how much the initial verbosity costs versus how much the unified model helps. This is speculation. The conventional wisdom—that `if/else` is essential syntax—has fifty years of momentum. But conventional wisdom has been wrong before.

---

## Fewer Constructs, Less to Think About

A counterintuitive property emerges when constructs are removed: cognitive load decreases.

Consider what a developer must decide when writing a conditional in a typical language:

- Should this be `if/else` or a ternary?
- Should this be `if/else if/else` or a `switch`?
- Should I use early returns or nested conditions?
- Is this simple enough for a ternary or too complex?
- Should I use `while`, `for`, `foreach`, or recursion?

Each decision costs attention. Each decision can be second-guessed in code review. Each decision creates inconsistency across a codebase as different developers choose differently.

When the options narrow, the decisions disappear:

| Need | Options in typical language | Options explored here |
|------|----------------------------|----------------------|
| Branch on value | `if`, `else if`, `switch`, ternary, pattern match | `match` |
| Conditional side effect | `if` without else, ternary with dummy | `when` |
| Simple binary choice | `if/else`, ternary | ternary |
| Iterate | `for`, `while`, `do-while`, `foreach`, recursion | `for` |

The loop row deserves attention. Most languages accumulate loop constructs over time: `for` for counted iteration, `while` for condition-based, `do-while` for at-least-once, `foreach` for collections, plus recursive alternatives. Each has a use case. Each adds to the decision space.

What if one construct sufficed? The `for` loop over iterators handles counted iteration (`for i in 0..10`), collection traversal (`for item in items`), and with iterator adapters, nearly everything else. The `while` pattern—"loop until condition"—becomes `for _ in forever()` with an internal `break`, or simply restructuring around the data. It is more restrictive. It is also one less thing to think about.

This choice is explored further in the Loops section below. There is only `match`. The developer does not debate `while` versus `for`. There is only `for`. The cognitive overhead of "which construct should I use here?" vanishes.

This is the same principle behind Go's decision to have one loop construct, Rust's decision to make mutability explicit, and Python's "one obvious way to do it." Constraints eliminate decision fatigue.

---

> **On Freedom and Constraint**
>
> Every degree of freedom is an axis along which inconsistency can occur. If a team of ten developers can each choose between `if/else` and `match` based on personal preference, the codebase becomes a patchwork of styles. Code review becomes style negotiation. New team members must learn multiple patterns for the same concept.
>
> Constraints communicate. When there is one way to branch, every branch looks the same. When there is one way to loop, every loop looks the same. The code becomes self-consistent not through discipline but through the absence of alternatives.
>
> This is counterintuitive to developers accustomed to rich toolboxes. More options feel like more power. But options have costs that compound over time, across teams, across years of maintenance.
>
> What if the freedom was never needed? What if the options existed not because they were necessary but because each language designer added their favorite without removing the previous? What if fifty years of accumulated syntax is debt, not wealth?
>
> This might be wrong. Perhaps the flexibility is genuinely useful. Perhaps developers know when to use each construct and the variety serves them. Perhaps the constraint feels suffocating in practice.
>
> But the question is worth asking: how much of what a language provides is essential, and how much is historical accident?

---

## The Exploration

What might a language look like if `if/else` were removed entirely? This is not obviously correct—it is an exploration of what might follow if the enabling syntax were eliminated.

Three constructs might remain:

| Need | Construct | Can Nest? |
|------|-----------|-----------|
| Multi-way branching | `match` | Yes (but verbose) |
| Conditional side effect | `when` | No |
| Inline binary choice | `? :` | No |

Two of three constructs structurally cannot nest. The one that can (`match`) is verbose enough that deep nesting feels like work rather than default.

But something more fundamental might address the validation problem: the type system itself.

---

> **On the Shape of Functions**
>
> In enterprise codebases, a pattern of nesting emerges around a specific concern: validation. An HTTP request arrives. The handler must validate the request format, authenticate the user, authorize the action, parse the body, validate the parsed data, fetch related entities, validate business rules against those entities, perform the actual operation, handle any errors, format and return the response.
>
> Each step can fail. Each failure needs handling. In languages with `if/else`, each check introduces potential nesting. By step seven, the actual business logic is buried under layers of defensive code.
>
> What if validation did not belong in functions at all?
>
> If types enforce their own constraints at construction—if a `Quantity` cannot be negative because the type will not construct with negative values—then functions receiving `Quantity` need not validate. The validation happened at the boundary, once, when raw data became typed data. The function's parameter list becomes its guard clause.
>
> This is the insight behind Domain-Driven Design's value objects, expressed in syntax. Whether it scales to all the validation a typical enterprise application requires remains to be seen.

---

## Match Expression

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

### Guards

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

### Binary Conditions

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

## When Statement

For conditional side effects, `when` provides a one-way branch:

```hindsight
when debug { log("Debug mode active") }
when user.isAdmin { audit("Admin access") }
when config.verbose { printDetails(data) }
```

`when` has no else block. It either runs or does not. Then execution continues.

The difference from `if` is structural: `when` cannot nest because there is nothing to nest into. No else, no chain, no pyramid.

| `match` | `when` |
|---------|--------|
| Expression (returns value) | Statement (side effects only) |
| Must be exhaustive | Runs or does not |
| All paths explicit | One path, conditional |

---

> **A Rich Hickey fan might ask:**
>
> "Is this actually simpler? You have removed one concept but the complexity went somewhere. Now there is `match`, `when`, ternary, plus a type system that pushes validation to boundaries. That is not fewer concepts—it is different concepts."
>
> This tension is real. The response might be that `if/else` is one construct with many uses—branching, validation, early returns, side effects—while these constructs separate concerns into distinct forms with distinct purposes.
>
> Whether that is simpler or just differently complex is a matter of perspective. The Clojure community might reasonably conclude this is overengineering. The exploration proceeds anyway, to see where it leads.

---

## Ternary Expression

For simple inline choices that produce a value:

```hindsight
let status = isActive ? "active" : "inactive"
let discount = isPremium ? 0.20 : 0.0
```

Ternary is an expression, not a statement. It cannot nest in practice—the syntax becomes unreadable:

```hindsight
// Technically valid but clearly wrong
let x = a ? b ? c : d : e ? f : g
```

For anything beyond binary choice, `match` is appropriate.

---

## Loops: Only `for`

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

### Infinite Iteration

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

### Break and Continue

```hindsight
for item in items {
    when item.shouldSkip { continue }
    when item.isDone { break }
    process(item)
}
```

### Iterator Methods Over Loop Expressions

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

## Block Expressions

Blocks produce values. The last expression becomes the block's value:

```hindsight
let result = {
    let a = computeA()
    let b = computeB()
    combine(a, b)  // This is the block's value
}
```

### Early Exit with `give`

To exit a block early with a value:

```hindsight
let result = {
    let value = tryCompute()
    match value {
        None => give defaultValue,  // Exit block with this value
        Some v => transform(v),
    }
}
```

`give` exits the immediately enclosing block. `return` exits the function. The distinction prevents confusion that arises in languages where blocks and functions share syntax.

---

## Return Semantics

### Explicit Return

```hindsight
fn compute(x: i32) -> i32 {
    return x * 2
}
```

### Implicit Return (Last Expression)

```hindsight
fn compute(x: i32) -> i32 {
    x * 2  // No semicolon—this is returned
}
```

### The Semicolon Rule

A semicolon makes a statement; its value is discarded. Without a semicolon, an expression's value is returned:

```hindsight
fn example() -> i32 {
    let x = 5      // Statement
    x * 2          // Expression—returned
}

fn example2() -> () {
    let x = 5
    x * 2;         // Semicolon—value discarded, returns ()
}
```

---

> **On Discipline vs. Structure**
>
> Many things in programming are possible but inadvisable. Style guides say "prefer early returns." Linters enforce nesting limits. Code reviewers flag arrow code.
>
> All of these are discipline—external constraints applied after the fact. They work when followed. They fail when not.
>
> What happens when the constraint is structural? When the code that produces arrow anti-patterns simply cannot be written?
>
> This is not obviously correct. Discipline has worked for decades. But discipline requires everyone to follow it, everywhere, always. Structure requires only that the language be designed a certain way, once.
>
> In enterprise codebases with high turnover—where the original authors' discipline cannot be assumed, where deadline pressure erodes standards, where "we'll fix it later" becomes permanent—structural constraints may compound into guarantees that discipline cannot provide.
>
> Or perhaps not. Perhaps the restrictions feel suffocating in practice. Perhaps developers find workarounds that are worse than the original problem. Perhaps the cure is worse than the disease.
>
> This is what is being explored.

---

> **A Casey Muratori fan might ask:**
>
> "Show me the assembly. All this type validation at boundaries—what does it cost? In a hot loop processing thousands of requests, is there overhead from these constructor checks?"
>
> The concern is valid in some domains. For enterprise web applications—the context this exploration assumes—the boundary is crossed once per HTTP request. The validation that would have been scattered through functions is instead concentrated at the edge. The total work is similar; the distribution differs.
>
> The boundary is crossed once per request, not once per iteration.
>
> But for other domains—game development processing millions of entities per frame, systems programming with microsecond budgets—the model might be unacceptable. This is not designed for that context.

---

## Summary

| Construct | Purpose | Returns Value? | Can Nest? |
|-----------|---------|----------------|-----------|
| `match` | Multi-way branching | Yes | Yes (verbose) |
| `when` | Conditional side effect | No | No |
| `? :` | Inline binary choice | Yes | Impractical |
| `for` | Iteration | No | N/A |
| `{ }` | Block expression | Yes | N/A |

The absence of `if/else` is one part of what might be explored. The type system that makes validation structural is another. Together, they aim to produce code where branching is explicit (all paths visible in `match`), side effects are obvious (`when` stands out), validation is concentrated (at boundaries, not scattered), and domain logic is pure (functions receive valid types).

Whether this produces better outcomes than discipline-based approaches—whether the restrictions feel liberating or suffocating—remains to be seen.

What is known is that deep nesting causes problems and scattered validation obscures intent. What is explored is whether structural constraints and type-level guarantees are the right response.

---

[← Chapter 5: Operators](05-operators.md) | [Chapter 7: Functions →](07-functions.md)
