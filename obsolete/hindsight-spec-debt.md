# Hindsight Technical Debt Specification

**Date:** December 2025  
**Status:** Design Document  
**Parent:** [Hindsight Philosophy](hindsight-philosophy.md)

---

## Overview

Escape hatches exist. They cannot be silent.

Every shortcut is tracked: location, type, reason, date, author. Debt is visible at creation, not discovered in crisis.

---

## The Mechanism

### Without Annotation: Warning

```hindsight
match apiCall {
    Success s => process(s),
    _ => return,
}

// WARNING: Incomplete match. Ignoring: Timeout, HttpError, MappingError
// Add #[allow(incomplete_match, reason: "...")] to acknowledge
```

The compiler warns. You can't ignore failure modes silently.

### With Annotation: Acknowledged

```hindsight
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
match apiCall {
    Success s => process(s),
    _ => return,
}

// No warning. But tracked.
```

The annotation silences the warning. The compiler tracks it as debt.

---

## Annotation Types

| Annotation | What It Allows | Risk Level |
|------------|----------------|------------|
| `incomplete_match` | Ignoring union variants | Medium |
| `panic` | Using panic! or similar | High |
| `unwrap` | Force unwrapping Option/Result | High |
| `unchecked_arithmetic` | Skipping overflow checks | Medium |
| `unchecked_index` | Skipping bounds checks | High |
| `unsafe_cast` | Type coercion | High |
| `raw_pointer` | Raw pointer manipulation | Critical |
| `deprecated` | Using deprecated APIs | Low |

---

## What Gets Captured

Every annotation records:

```hindsight
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
```

Tracked data:
- **Location**: `src/api/orders.hs:47`
- **Type**: `incomplete_match`
- **Reason**: "TODO: handle timeout after retry logic ships"
- **Date**: 2024-03-15
- **Author**: jane@example.com
- **Ignored states**: `[Timeout, HttpError, MappingError]`
- **Git commit**: abc123

---

## The Debt Dashboard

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
  3-6 months          15
  > 6 months          10  ← Oldest debt

Oldest:
  src/legacy/import.hs:47  (267 days)
  Reason: "TODO: handle edge cases"
  Type: incomplete_match
  Author: former-employee@example.com
```

---

## Queries and Filters

### By Type

```bash
$ hindsight debt --type=panic

panic annotations (12 total):
─────────────────────────────
src/migration.hs:23    "Migration is one-time, panic OK"
src/startup.hs:45      "Can't start without config"
src/startup.hs:67      "Required service unavailable"
...
```

### By Reason Pattern

```bash
$ hindsight debt --reason="TODO"

Annotations with "TODO" in reason (31 total):
────────────────────────────────────────────
src/api/orders.hs:47    "TODO: handle timeout after retry logic ships"
src/api/users.hs:89     "TODO: validation after schema finalized"
src/batch/import.hs:12  "TODO: handle large files"
...
```

### By Age

```bash
$ hindsight debt --older-than=90d

Annotations older than 90 days (25 total):
─────────────────────────────────────────
src/legacy/import.hs:47     267 days  incomplete_match
src/legacy/export.hs:23     234 days  panic
src/integration/sync.hs:89  198 days  unwrap
...
```

### By Author

```bash
$ hindsight debt --author="jane@"

Jane's debt (8 total):
──────────────────────
src/api/orders.hs:47    incomplete_match  23 days
src/api/orders.hs:89    incomplete_match  23 days
src/api/users.hs:12     unwrap            45 days
...
```

### By Ignored State

```bash
$ hindsight debt --ignores="Timeout"

Annotations ignoring Timeout (15 total):
───────────────────────────────────────
src/api/orders.hs:47    also ignores: HttpError, MappingError
src/api/users.hs:89     also ignores: HttpError
src/batch/sync.hs:23    only ignores: Timeout
...
```

---

## Trend Tracking

```bash
$ hindsight debt --trend

Debt Trend (last 12 weeks):
───────────────────────────
Week 1:   45 ████████████████████
Week 2:   48 █████████████████████
Week 3:   52 ███████████████████████
Week 4:   51 ██████████████████████
Week 5:   55 ████████████████████████  ← Sprint deadline
Week 6:   49 █████████████████████     ← Debt cleanup sprint
Week 7:   47 ████████████████████
Week 8:   50 ██████████████████████
Week 9:   53 ███████████████████████
Week 10:  58 █████████████████████████
Week 11:  62 ███████████████████████████
Week 12:  70 ██████████████████████████████ ← Now

Trend: +25 annotations (+55%)
Average age: 67 days
```

---

## CI Integration

### Debt Limits

```yaml
# hindsight.config

ci:
  debt_limits:
    total: 100           # Fail if > 100 annotations
    by_type:
      panic: 20          # Max 20 panic annotations
      unwrap: 30         # Max 30 unwrap annotations
      incomplete_match: 50
    max_age_days: 180    # Fail if any debt > 6 months
    
  debt_warnings:
    total: 80            # Warn at 80 annotations
    max_age_days: 90     # Warn if debt > 3 months
```

### PR Comments

When CI runs, it comments on PRs:

```markdown
## Technical Debt Change

| Type | Before | After | Change |
|------|--------|-------|--------|
| incomplete_match | 47 | 49 | +2 |
| panic | 12 | 12 | — |
| unwrap | 8 | 7 | -1 |

**Net change: +1 annotation**

### New debt added:
- `src/api/payments.hs:34` incomplete_match
  Reason: "TODO: handle refund edge cases"
  
- `src/api/payments.hs:67` incomplete_match  
  Reason: "TODO: handle partial captures"

### Debt retired:
- `src/api/users.hs:45` unwrap (was 34 days old)
```

---

## Code Review Changes

### Before (Traditional)

```typescript
// Somewhere in a 2000-line file
try {
  const result = await api.call();
  // handle success
} catch (e) {
  // TODO: handle this properly
  console.log(e);
}
```

Hidden. No tracking. Discovered in production at 3am.

### After (Hindsight)

```hindsight
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
match apiCall {
    Success s => process(s),
    _ => return,
}
```

Explicit. Tracked. Queryable. Visible in dashboards.

---

## Sprint Planning With Data

Instead of guessing about tech debt:

```bash
$ hindsight debt --summary

Sprint Planning Summary
══════════════════════

Total debt: 70 annotations

Quick wins (< 1 hour each):
  12 unwrap annotations → convert to proper match
  8 deprecated API calls → update to new API

Medium effort (1-4 hours each):
  15 incomplete_match in API layer → add error handling

Larger projects:
  src/legacy/import.hs → 23 annotations, needs redesign
  src/integration/sync.hs → 12 annotations, needs retry logic

Recommended sprint allocation:
  2 story points: Quick wins (20 annotations)
  5 story points: API error handling (15 annotations)
  Total potential reduction: 35 annotations (50%)
```

Real data. Real estimates. Real prioritization.

---

## Debt Retirement Workflow

### Find Related Debt

```bash
$ hindsight debt --reason="retry logic"

3 annotations waiting for retry logic:
──────────────────────────────────────
src/api/orders.hs:47    incomplete_match  45 days
src/api/users.hs:89     incomplete_match  45 days
src/api/products.hs:23  incomplete_match  45 days
```

### Fix and Remove Annotations

```hindsight
// Before
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
match apiCall {
    Success s => process(s),
    _ => return,
}

// After (retry logic shipped)
match apiCall {
    Success s => process(s),
    Timeout t => retry(t),
    HttpError e => handleHttp(e),
    MappingError e => handleMapping(e),
}
// No annotation needed — all cases handled
```

### Verify Debt Reduction

```bash
$ hindsight debt --diff HEAD~1

Debt changes in this commit:
────────────────────────────
Retired:
  - src/api/orders.hs:47    incomplete_match (was 45 days old)
  - src/api/users.hs:89     incomplete_match (was 45 days old)
  - src/api/products.hs:23  incomplete_match (was 45 days old)

Net change: -3 annotations
```

---

## Three Kinds of Hindsight

The language provides three types of historical knowledge:

### Language Hindsight

Learning from 50 years of language mistakes to prevent them.

### Runtime Hindsight

Knowing what happened when errors occur. Full context preserved.

### Technical Hindsight

Knowing what we deferred and why. Debt is visible at creation.

**The compiler is source of truth for all three.**

---

## Summary

| Principle | Implementation |
|-----------|----------------|
| Escape hatches exist | `#[allow(...)]` annotations |
| They cannot be silent | Compiler enforces reason |
| Debt is tracked | Location, type, reason, date, author |
| Debt is queryable | By type, age, author, ignored states |
| Debt has trends | Week-over-week visibility |
| CI enforces limits | Fail builds when debt exceeds thresholds |
| Sprint planning uses data | Real numbers, not guesses |

**Tagline:** "You can defer handling physics. You cannot defer documenting why."
