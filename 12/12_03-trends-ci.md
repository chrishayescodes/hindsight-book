# 13.7-13.8 Trend Tracking & CI Integration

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

Trends reveal patterns. Sprint deadlines accumulate debt. Cleanup sprints reduce it. The data tells the story.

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

Every PR shows its debt impact. No surprises at the end of the quarter.

---

[← Dashboard & Queries](12_02-dashboard.md) | [Next: Planning & Summary →](12_04-planning-summary.md)
