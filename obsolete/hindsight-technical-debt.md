# Hindsight: Technical Debt as Compiler-Tracked Annotations

**Date:** December 2025  
**Status:** Design Document  
**Source:** Collaborative design session

---

## The Insight

Every exception traces to physics — CPU overflow, network failure, disk limits. The type system makes these explicit through union return types. You must handle them.

But sometimes you can't handle them right now. You need an escape hatch.

**Hindsight allows escape hatches, but they cannot be silent.**

Every shortcut becomes a tracked annotation. Technical debt becomes compiler-visible.

---

## The Mechanism

### Without Annotation: Warning

```hindsight
match sqlQuery {
    QueryResult results => process(results),
    _ => return,
}
```

```
WARNING: Pattern match ignores failure cases
  --> orders.hs:42:5
   |
42 |     _ => return,
   |     ^ ignores: ConnectionError, TimeoutError, QueryError
   |
   You are discarding these possible states:
     - ConnectionError: Database connection failed
     - TimeoutError: Query exceeded time limit  
     - QueryError: SQL execution failed
   
   If intentional, acknowledge with #[allow(incomplete_match, reason: "...")]
```

### With Annotation: Acknowledged

```hindsight
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic is built")]
match sqlQuery {
    QueryResult results => process(results),
    _ => return,
}
```

Warning silenced. Decision documented. Debt tracked.

---

## Annotation Types

| Escape Hatch | What You're Ignoring |
|--------------|---------------------|
| `incomplete_match` | Unhandled union variants (physics states) |
| `panic` | Arithmetic overflow via `+!` `-!` `*!` |
| `wrap` | Silent overflow via `+%` `-%` `*%` |
| `saturate` | Clamped overflow via `+\|` `-\|` `*\|` |
| `unwrap` | Forcing a value that might be `None` |
| `unsafe_cast` | Type coercion that might fail |

Each annotation requires a reason. No reason, no compilation:

```
ERROR: #[allow(incomplete_match)] requires a reason
  --> orders.hs:41:1
   |
41 | #[allow(incomplete_match)]
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^ missing reason
   |
HELP: Add a reason explaining why this is intentional:
      #[allow(incomplete_match, reason: "...")]
```

---

## What Gets Captured

Every annotation records:

| Field | Value |
|-------|-------|
| Location | File, line, column |
| Type | What kind of escape hatch |
| Reason | Developer's justification |
| Date | When annotation was added (via git) |
| Author | Who added it (via git) |
| Ignored States | What specific failures are being ignored |

```hindsight
#[allow(incomplete_match, reason: "FIXME: handle ConnectionError after DB retry logic ships")]
match dbQuery {
    Results r => process(r),
    _ => return None,
}

// Compiler knows:
//   - Location: src/api/orders.hs:47
//   - Type: incomplete_match
//   - Reason: "FIXME: handle ConnectionError after DB retry logic ships"
//   - Ignores: ConnectionError, TimeoutError, QueryError
//   - Added: 2024-03-15 (from git blame)
//   - Author: alice@company.com (from git blame)
```

---

## The Debt Dashboard

```bash
$ hindsight debt

Technical Debt Report
=====================

Summary:
  Total annotations:     70
  Added (30 days):       12
  Resolved (30 days):     4
  Net change:            +8

By Type:
  incomplete_match       47
  panic                  12
  unwrap                  8
  unsafe_cast             3
  
By Reason Pattern:
  "TODO"                 31
  "HACK"                 18
  "FIXME"                14
  "temporary"             7
  
By File (top 5):
  src/legacy/import.hs        23 ← problem area
  src/api/orders.hs           12
  src/payments/stripe.hs       9
  src/reports/export.hs        7
  src/auth/oauth.hs            5

By Age:
  < 30 days              12
  30-90 days             28
  90-180 days            19
  > 180 days             11 ← aging debt
  
Oldest:
  src/legacy/import.hs:47  (267 days)
  "TODO: handle edge cases"
```

---

## Queries and Filters

### By Type

```bash
$ hindsight debt --type panic

src/math/finance.hs:23
  #[allow(panic, reason: "HACK: assuming positive values, need Quantity type")]
  let total = qty +! price;

src/index/search.hs:89
  #[allow(panic, reason: "TODO: bounds check before this point")]
  let idx = base +! offset;
```

### By Reason Pattern

```bash
$ hindsight debt --reason "retry"

src/api/orders.hs:47
  #[allow(incomplete_match, reason: "TODO: handle ConnectionError after retry logic is built")]

src/api/payments.hs:92
  #[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]

src/api/shipping.hs:31
  #[allow(incomplete_match, reason: "FIXME: needs retry wrapper")]
```

When retry logic ships, you find every annotation waiting for it.

### By Age

```bash
$ hindsight debt --older-than 90d

WARNING: 23 debt annotations older than 90 days

src/legacy/import.hs:47  (267 days)
  "TODO: handle edge cases"
  
src/reports/export.hs:112  (183 days)
  "HACK: assuming UTC timezone"
  
src/auth/oauth.hs:34  (156 days)
  "FIXME: refresh token handling"
```

### By Author

```bash
$ hindsight debt --author alice

alice@company.com: 14 annotations

  src/api/orders.hs        5
  src/payments/stripe.hs   4
  src/reports/export.hs    3
  src/auth/oauth.hs        2
```

### By Ignored State

```bash
$ hindsight debt --ignores TimeoutError

12 annotations ignore TimeoutError:

  src/api/orders.hs:47     incomplete_match
  src/api/payments.hs:92   incomplete_match
  src/api/shipping.hs:31   incomplete_match
  ...
```

Find everywhere that ignores a specific failure mode.

---

## Trend Tracking

```bash
$ hindsight debt --trend 6m

Debt Over Time
==============

     80 │                              ╭───
        │                         ╭────╯
     60 │                    ╭────╯
        │               ╭────╯
     40 │          ╭────╯
        │     ╭────╯
     20 │ ────╯
        │
      0 └────────────────────────────────────
        Jul   Aug   Sep   Oct   Nov   Dec

Net Change by Month:
  Jul:  +8
  Aug:  +12
  Sep:  +6
  Oct:  -3  ← debt cleanup sprint
  Nov:  +9
  Dec:  +4

Current: 70 annotations
```

---

## CI Integration

### Debt Limits

```yaml
# hindsight.yaml
debt:
  limits:
    total: 100           # Fail build if > 100 annotations
    panic: 20            # Fail if > 20 panic annotations
    per_file: 15         # Fail if any file has > 15
    
  warnings:
    older_than: 90d      # Warn on debt older than 90 days
    added_per_pr: 5      # Warn if PR adds > 5 annotations
```

```bash
$ hindsight debt --check

ERROR: Debt limit exceeded
  
  panic annotations: 21 (limit: 20)
  
  Newest panic annotations:
    src/math/finance.hs:23  (added today)
    
  Remove 1 panic annotation or increase limit.
```

### PR Comments

```
## Technical Debt Change

This PR adds 3 debt annotations:

+ src/api/orders.hs:47
  incomplete_match: "TODO: handle timeout after retry logic ships"
  Ignores: TimeoutError

+ src/api/orders.hs:89  
  incomplete_match: "HACK: assuming success for demo"
  Ignores: ConnectionError, QueryError

+ src/payments/charge.hs:23
  panic: "FIXME: validate amount is positive"

Total debt: 67 → 70
```

Reviewer sees exactly what debt is being added.

---

## Code Review Changes

### Before (Traditional)

```typescript
// TODO: handle error
const result = await api.call();
```

Reviewer might catch it. Might not. No enforcement.

### After (Hindsight)

```hindsight
#[allow(incomplete_match, reason: "TODO: handle ConnectionError after retry ships")]
match apiCall {
    Success s => process(s),
    _ => return None,
}
```

Reviewer sees:
- The decision is explicit
- The reason is documented
- What's being ignored is listed
- The debt is trackable

Reviewer asks: "Is this truly blocked on retry, or can we handle it now?"

---

## Sprint Planning With Data

```
PM: "How much tech debt do we have?"

Dev: $ hindsight debt --summary

     Total: 70 annotations
     Critical (panic, unsafe): 15
     Moderate (incomplete_match): 47
     Minor (unwrap): 8

PM: "What's the oldest?"

Dev: $ hindsight debt --older-than 180d

     11 annotations older than 6 months
     Oldest: src/legacy/import.hs (267 days)

PM: "Let's allocate 20% of the sprint to debt older than 180 days."

Dev: $ hindsight debt --older-than 180d --export debt-sprint.md

     Exported 11 items to debt-sprint.md
```

Debt isn't a vague feeling. It's a number. It can be planned against.

---

## Debt Retirement Workflow

### Find Related Debt

```bash
# Retry logic is finally shipping
$ hindsight debt --reason "retry"

Found 8 annotations mentioning "retry":
  src/api/orders.hs:47
  src/api/payments.hs:92
  src/api/shipping.hs:31
  ...
```

### Fix and Remove Annotations

```hindsight
// Before
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
match apiCall {
    Success s => process(s),
    _ => return None,
}

// After — annotation removed, cases handled
match apiCall {
    Success s => process(s),
    TimeoutError => retry(3),
    ConnectionError => reconnect(),
    QueryError e => Err(e),
}
```

### Verify Debt Reduction

```bash
$ hindsight debt --summary

  Total: 62 (was 70)
  Resolved this session: 8
```

---

## The Philosophy

### Traditional Debt

```
Created     →  Invisible  →  Forgotten  →  Discovered in crisis
            ↓
         No tracking
         No tooling
         No accountability
```

### Hindsight Debt

```
Created     →  Annotated  →  Tracked    →  Planned  →  Resolved
            ↓              ↓              ↓           ↓
         Compiler       Dashboard      Sprint      Verified
         enforced       visible        planning    removed
```

---

## Three Kinds of Hindsight

| Kind | What It Provides |
|------|------------------|
| **Language Hindsight** | Learn from 50 years of mistakes → prevent them |
| **Runtime Hindsight** | Know what happened → debug anything |
| **Technical Hindsight** | Know what we deferred → manage debt |

The compiler is the source of truth for all three.

---

## Summary

**Escape hatches exist. They cannot be silent.**

Every time you ignore physics (an error state), you must:
1. Acknowledge it with `#[allow(...)]`
2. Explain why with `reason: "..."`

This creates:
- Automatic debt tracking
- Searchable annotations  
- Measurable debt load
- Visible code review changes
- CI-enforceable limits
- Sprint-plannable backlog

**Technical debt stops being invisible the moment it's created.**

---

## Tagline

```
Traditional:  Debt is invisible until it hurts
Hindsight:    Debt is visible at creation

You can defer handling physics.
You cannot defer documenting why.
```
