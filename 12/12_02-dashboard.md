# 13.5-13.6 The Debt Dashboard & Queries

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

Every dimension captured is a dimension you can query. The data exists—the tooling makes it accessible.

---

[← Annotations](12_01-annotations.md) | [Next: Trends & CI →](12_03-trends-ci.md)
