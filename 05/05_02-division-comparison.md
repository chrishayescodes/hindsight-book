# Chapter 5: Operators

## 5.2 Division and Modulo

Division has its own physics problem: what happens when the divisor is zero?

```hindsight
let ratio = total / count;  // Returns f64 | DivisionError
```

The same pattern applies:

| Operator | Returns |
|----------|---------|
| `/` | `T \| DivisionError` |
| `%` | `T \| DivisionError` |
| `/!` | `T` (panics on zero) |
| `%!` | `T` (panics on zero) |

---

## 5.3 Comparison Operators

Comparison is straightforward—no union returns, no physics boundaries:

| Operator | Operation |
|----------|-----------|
| `==` | Equal |
| `!=` | Not equal |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal |
| `>=` | Greater than or equal |

### No `===` Operator

Without implicit type coercion, `==` has unambiguous strict semantics. There's nothing for `===` to distinguish from.

### Chained Comparisons

```hindsight
// Instead of: x >= min && x <= max
let valid = min <= x <= max;

// Instead of: a < b && b < c
let ordered = a < b < c;
```

Chained comparisons desugar to `&&` expressions. The intermediate value (`x`, `b`) is evaluated once.

### Forbidden Chains

```hindsight
// COMPILE ERROR — misleading semantics
a < b > c     // Mixed directions: what does this mean?
a != b != c   // Doesn't mean "all different"
```

Python allows `a != b != c`, but it means `a != b && b != c`, which permits `a == c`. This is surprising enough to warrant rejection.

---

[← Arithmetic Handling](05_01-arithmetic.md) | [Next: Logical & Nullable →](05_03-logical-nullable.md)
