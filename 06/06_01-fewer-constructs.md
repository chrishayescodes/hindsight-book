# 6.1 Fewer Constructs, Less to Think About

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

[← Introduction](06_00-intro.md) | [Next: Match Expression →](06_02-match.md)
