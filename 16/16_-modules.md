# Chapter 16: Modules & Visibility

> *"A name without a home is a name without meaning."*

---

This chapter defines how code is organized, what's visible where, and how dependencies are declared.

## Sections

| Section | Topic |
|---------|-------|
| [Introduction](16_00-intro.md) | Why Modules Matter |
| [16.1 Module Declaration](16_01-declaration.md) | Defining Modules |
| [16.2 Imports & Exports](16_02-imports-exports.md) | Dependency Declaration |
| [16.3 Visibility](16_03-visibility.md) | Public, Private, Internal |
| [16.4 Namespacing](16_04-namespacing.md) | Naming & Qualification |
| [16.5 Summary](16_05-summary.md) | Module System Reference |

---

## Open Questions

- [ ] Module-per-file or explicit module declarations?
- [ ] Default visibility: private or public?
- [ ] Re-exports: allowed? syntax?
- [ ] Circular dependencies: prevented at compile time?
- [ ] How do modules interact with the package system (Ch15)?

---

## Design Constraints

The module system must:
1. Make dependencies explicit (no implicit globals)
2. Support IDE tooling (go-to-definition, find-references)
3. Enable dead code elimination
4. Work with WASM module boundaries

---

**Status:** Stub - Needs specification

---

[← Chapter 15: Package Management](../15/15_-packages.md) | [Appendix A: Grammar Reference →](../appendix/A/A_-grammar.md)
