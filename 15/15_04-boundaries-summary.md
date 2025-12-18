# 16.8-16.10 What Boundaries Replace & Summary

## 16.8 What Boundaries Replace

Remember: boundaries are DSLs, not packages.

```
npm packages that disappear:
  axios, fetch, got       → http DSL (built-in)
  fs-extra, graceful-fs   → file DSL (built-in)
  pg, mysql, sequelize    → sql DSL (built-in)
  amqplib, bull           → amqp DSL (built-in)

What remains as packages:
  Pure computation libraries
  Domain-specific logic
  UI components
  Algorithms
```

The attack surface shrinks dramatically. Most of what you'd install from npm is already built into Hindsight's boundary DSLs. What remains are pure computation packages—which need no capabilities and can't do damage even if compromised.

---

## 16.9 Open Questions

| Question | Status |
|----------|--------|
| How does blessed curation work? | TBD |
| What's the vetting process? | TBD |
| How are transitive deps handled? | TBD |
| Version conflict resolution? | TBD |
| Migration from npm ecosystem? | TBD |

This chapter is marked DRAFT for a reason.

---

## 16.10 Summary

| Principle | Implementation |
|-----------|----------------|
| No public registry | Blessed + named sources only |
| Explicit trust | You choose who to trust |
| Capabilities | Packages declare what they need |
| WASM sandbox | Can't escape without capability |
| Boundaries are built-in | Most "packages" are DSLs |

**Key Principle:** You don't trust "the internet." You trust specific sources explicitly.

---

[← Trust Hierarchy](15_03-trust.md) | [Appendix A: Grammar Reference →](../appendix-a-grammar.md)
