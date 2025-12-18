# 6.3 When Statement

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

[← Match Expression](06_02-match.md) | [Next: Loops →](06_04-loops.md)
