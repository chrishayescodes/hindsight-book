# Appendix F: Standard Library Reference

> *"What's built-in shapes what's built."*

---

This appendix defines what's available without imports—the foundation every Hindsight program stands on.

## Sections

| Section | Topic |
|---------|-------|
| [Primitive Types](F_01-primitives.md) | Numbers, Strings, Booleans |
| [Collections](F_02-collections.md) | List, Map, Set |
| [Core Types](F_03-core-types.md) | Result, Option, Domain Primitives |
| [Built-in Functions](F_04-functions.md) | Print, Assert, Debug |

---

## Design Philosophy

The standard library follows these principles:

1. **Small core** — Only include what almost every program needs
2. **No legacy** — No backwards compatibility with past mistakes
3. **Domain-aware** — Include types that enterprise code always needs (Money, DateTime)
4. **Correct defaults** — Built-in types model their domains correctly

---

## What's In vs. What's Blessed

| Category | Standard Library | Blessed Collection |
|----------|------------------|-------------------|
| Primitives | Yes | — |
| Collections | Yes | Extended collections |
| HTTP Client | No | Yes |
| JSON | No | Yes |
| Database | No | Yes (DSLs) |
| Crypto | No | Yes |

The standard library is what's *always* available. The Blessed Collection (Ch15) is what's *trusted and maintained*.

---

## Open Questions

- [ ] What numeric types? i32, i64, f64, BigInt, Decimal?
- [ ] String encoding: UTF-8 only? Validation at construction?
- [ ] Collection implementations: immutable by default?
- [ ] Prelude: what's imported automatically?

---

**Status:** Stub - Needs specification

---

[← Appendix E: Language Comparison](../E/E_-language-comparison.md) | [Appendix G: Memory Model →](../G/G_-memory.md)
