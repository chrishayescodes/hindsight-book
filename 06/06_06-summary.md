# 6.6 Summary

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

[← Blocks & Returns](06_05-blocks-returns.md) | [Chapter Index](06_-control-flow.md) | [Chapter 7: Functions →](../07/07_-functions.md)
