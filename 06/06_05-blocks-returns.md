# 6.5 Block Expressions

Blocks produce values. The last expression becomes the block's value:

```hindsight
let result = {
    let a = computeA()
    let b = computeB()
    combine(a, b)  // This is the block's value
}
```

---

## Early Exit with `give`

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

[← Loops](06_04-loops.md) | [Next: Summary →](06_06-summary.md)
