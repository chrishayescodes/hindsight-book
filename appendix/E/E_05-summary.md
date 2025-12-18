# E.6 Summary

| Language | Relationship to Hindsight |
|----------|---------------------------|
| **F#** | Parent. Core type system is essentially F# with different syntax. |
| **Rust** | Sibling. Shares `let`/`let mut`, pattern matching, no null. Diverges on ownership (Hindsight doesn't have it) and method syntax. |
| **Go** | Inspiration for receiver syntax. No sum types means Go can't express variant-specific methods. |
| **TypeScript** | Shares union types, structural typing intuitions. Hindsight is more restrictive (nominal named types). |
| **Haskell** | Grandparent. ML lineage. Hindsight is less pure, more pragmatic. |
| **Erlang/Elixir** | Inspiration for actor model and "let it crash" philosophy. |

---

Hindsight is a synthesis. The goal isn't novelty—it's combining proven ideas in a coherent package optimized for a specific domain.

**The ideas aren't new. The combination might be.**

---

[← Methods on Variants](E_04-variants.md) | [Back to Appendix E](E_-language-comparison.md)
