# 13.9-13.11 Sprint Planning & Summary

## 13.9 Sprint Planning With Data

```bash
$ hindsight debt --summary

Sprint Planning Summary
══════════════════════

Quick wins (< 1 hour each):
  12 unwrap annotations → convert to match

Medium effort (1-4 hours each):
  15 incomplete_match in API layer

Recommended allocation:
  2 story points: Quick wins (20 annotations)
  5 story points: API error handling (15 annotations)
```

Real data. Real estimates.

---

## 13.10 Three Kinds of Hindsight

| Type | What It Means |
|------|---------------|
| Language Hindsight | Learning from 50 years of language mistakes |
| Runtime Hindsight | Full context when errors occur |
| Technical Hindsight | Knowing what was deferred and why |

The compiler is source of truth for all three.

---

## 13.11 Summary

| Principle | Implementation |
|-----------|----------------|
| Escape hatches exist | `#[allow(...)]` annotations |
| Cannot be silent | Compiler enforces reason |
| Debt is tracked | Location, type, reason, date, author |
| Debt is queryable | Filter by any dimension |
| Trends visible | Week-over-week tracking |
| CI enforces limits | Fail builds at threshold |

**Key Principle:** You can defer handling. You cannot defer documenting why.

---

[← Trends & CI](12_03-trends-ci.md) | [Chapter 13: Optimization →](../13/13_-optimization.md)
