# 16.3 Visibility

<!-- TODO: This section needs to be written -->

## Visibility Levels

What levels of visibility should exist?

| Level | Visible To | Keyword? |
|-------|-----------|----------|
| Private | Same module only | (default?) |
| Internal | Same package | `internal`? |
| Public | Anyone who imports | `pub`? |

---

## Default Visibility

A critical decision: what happens when no visibility is specified?

### Option A: Private by Default (Rust approach)

```hindsight
fn helper() { ... }           // Private - only this module
pub fn processOrder() { ... } // Public - exported
```

**Pros:** Encapsulation by default, explicit public API
**Cons:** More annotation required

### Option B: Public by Default (Go approach)

```hindsight
fn helper() { ... }           // Public (lowercase = private in Go)
fn ProcessOrder() { ... }     // Public
```

**Pros:** Less annotation
**Cons:** Accidental exposure, harder to change later

### Recommendation

Private by default aligns with Hindsight's "constraints over freedom" philosophy.

---

## Type Visibility

Can a type be public but its constructors private?

```hindsight
pub type Email = {
    value: String  // Can external code access this field?
}

// Private constructor forces use of validated factory
fn (self: String) toEmail() -> Email | InvalidEmail { ... }
```

---

## Open Questions

- [ ] Default visibility?
- [ ] Visibility keyword(s)?
- [ ] Field visibility separate from type visibility?
- [ ] `internal` level needed, or just public/private?

---

**Status:** Stub - Needs specification

---

[← Imports & Exports](16_02-imports-exports.md) | [Next: Namespacing →](16_04-namespacing.md)
