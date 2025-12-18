# Chapter 13: Technical Debt

> *"Escape hatches exist. They cannot be silent."*

---

## 13.1 Philosophy

Escape hatches exist. They cannot be silent.

Every shortcut is tracked: location, type, reason, date, author. Debt is visible at creation, not discovered in crisis.

---

## 13.2 The Mechanism

### Without Annotation: Warning

```hindsight
match apiCall {
    Success s => process(s),
    _ => return,
}

// WARNING: Incomplete match. Ignoring: Timeout, HttpError, MappingError
// Add #[allow(incomplete_match, reason: "...")] to acknowledge
```

### With Annotation: Acknowledged

```hindsight
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
match apiCall {
    Success s => process(s),
    _ => return,
}

// No warning. But tracked.
```

---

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

---

## 13.5 The Debt Dashboard

```bash
$ hindsight debt

Technical Debt Report
=====================
Total annotations: 70

By Type:
  incomplete_match    47  ████████████████████
  panic               12  █████
  unwrap               8  ███
  unchecked_arithmetic 3  █

By Age:
  < 1 week             5
  1-4 weeks           12
  1-3 months          28
  > 6 months          10  ← Oldest debt

Oldest:
  src/legacy/import.hs:47  (267 days)
  Reason: "TODO: handle edge cases"
```

---

## 13.6 Queries and Filters

```bash
# By type
$ hindsight debt --type=panic

# By reason pattern
$ hindsight debt --reason="TODO"

# By age
$ hindsight debt --older-than=90d

# By author
$ hindsight debt --author="jane@"

# By ignored state
$ hindsight debt --ignores="Timeout"
```

---

## 13.7 Trend Tracking

```bash
$ hindsight debt --trend

Debt Trend (last 12 weeks):
───────────────────────────
Week 1:   45 ████████████████████
Week 5:   55 ████████████████████████  ← Sprint deadline
Week 6:   49 █████████████████████     ← Cleanup sprint
Week 12:  70 ██████████████████████████████ ← Now

Trend: +25 annotations (+55%)
```

---

## 13.8 CI Integration

```yaml
# hindsight.config
ci:
  debt_limits:
    total: 100
    by_type:
      panic: 20
      unwrap: 30
    max_age_days: 180
```

### PR Comments

```markdown
## Technical Debt Change

| Type | Before | After | Change |
|------|--------|-------|--------|
| incomplete_match | 47 | 49 | +2 |

**Net change: +1 annotation**

### New debt:
- `src/api/payments.hs:34` incomplete_match
  Reason: "TODO: handle refund edge cases"
```

---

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

[← Chapter 12: Configuration](12-configuration.md) | [Chapter 14: Optimization →](14-optimization.md)
