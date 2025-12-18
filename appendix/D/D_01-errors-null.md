# Appendix D: Frequently Asked Questions

## Why No Exceptions?

Exceptions create hidden control flow. Any function might throw, callers might catch (or not), and the compiler can't help you.

Hindsight uses:
- `T | None` for "might be absent"
- `T | Error` for "might fail with reason"
- Panic (crash) for "program is wrong"

Every failure mode is visible in the type signature. No surprises.

---

## What About Panics?

Panic is for unrecoverable situations: out of memory, violated invariants. **Panic is not catchable.** The process terminates.

This is intentional — if your invariants are violated, continuing is dangerous.

At FFI boundaries, panics become an explicit `Panic` type that must be handled.

---

## Why No Null?

Tony Hoare called null his "billion dollar mistake." Non-nullable by default eliminates an entire class of bugs.

When absence is possible, it must be explicitly modeled with `T?` (sugar for `T | None`).

---

[← Introduction](D_00-intro.md) | [Next: OOP Alternatives →](D_02-oop-alternatives.md)
