# Chapter 16: Modules & Visibility

## 16.0 Introduction

<!-- TODO: This section needs to be written -->

### Why Modules Matter

In enterprise codebases, organization is not optional. A function's meaning depends on where it lives. A type's purpose is clarified by its neighbors. Code that can access everything will eventually access everything—discipline erodes, boundaries blur.

The module system answers fundamental questions:
- What code can see what other code?
- How are dependencies declared?
- What constitutes a "unit" of code?

### The Problem with Implicit Access

<!-- TODO: Examples from other languages -->

```javascript
// JavaScript: everything in scope is accessible
// No explicit declaration of what this file depends on
// No way to hide implementation details

function processOrder(order) {
    // Can call anything. Touch anything. Break anything.
}
```

### What This Chapter Covers

1. **Module Declaration** — How to define a module boundary
2. **Imports & Exports** — Explicit dependency declaration
3. **Visibility** — What's public, what's private, what's internal
4. **Namespacing** — How names are qualified and resolved

---

**Status:** Stub - Needs specification

---

[← Chapter Index](16_-modules.md) | [Next: Module Declaration →](16_01-declaration.md)
