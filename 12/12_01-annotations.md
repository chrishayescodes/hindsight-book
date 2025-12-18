# 13.3-13.4 Annotation Types & What Gets Captured

## 13.3 Annotation Types

| Annotation | What It Allows | Risk Level |
|------------|----------------|------------|
| `incomplete_match` | Ignoring union variants | Medium |
| `panic` | Using panic! | High |
| `unwrap` | Force unwrapping | High |
| `unchecked_arithmetic` | Skipping overflow checks | Medium |
| `unchecked_index` | Skipping bounds checks | High |
| `unsafe_cast` | Type coercion | High |
| `raw_pointer` | Raw pointer manipulation | Critical |
| `deprecated` | Using deprecated APIs | Low |

---

## 13.4 What Gets Captured

Every annotation records:

- **Location**: `src/api/orders.hs:47`
- **Type**: `incomplete_match`
- **Reason**: "TODO: handle timeout after retry logic ships"
- **Date**: 2024-03-15
- **Author**: jane@example.com
- **Ignored states**: `[Timeout, HttpError, MappingError]`
- **Git commit**: abc123

This metadata enables querying, trending, and accountability. When the retry logic ships six months later, the annotation is still there—waiting to be addressed or explicitly renewed.

---

[← Philosophy & Mechanism](12_00-intro.md) | [Next: Dashboard →](12_02-dashboard.md)
