# Chapter 3: Variables & Mutability

> *"If you shouldn't do it, you can't do it."*

---

Hindsight's position on variables borrows from Rust and functional programming: immutable by default, mutation when explicitly requested. This isn't novel—it's a deliberate adoption of patterns that have proven themselves elsewhere.

This is what "hindsight" means in practice: not just learning from mistakes, but recognizing what worked. Rust got this right. So did ML, Haskell, and others in the functional tradition. When a pattern has a decade of production use proving its value, the hindsight move is adoption, not reinvention.

What did Rust's decade of production use teach?

- **Immutable by default catches bugs.** When mutation requires `mut`, every mutable binding becomes visible. Code reviewers can scan for `mut` and ask "why does this need to change?" The default forces justification.

- **Explicit mutation communicates intent.** A function signature with `&mut` tells readers something important: this function changes things. Without that signal, readers must trace through implementation to understand what might be modified.

- **The compiler becomes an ally.** Rust's borrow checker is famously strict—but developers who push through the learning curve report catching entire categories of bugs at compile time that would have been runtime mysteries in other languages.

Hindsight doesn't adopt Rust's ownership model (that's for systems programming, not enterprise web development). But the lesson about mutability defaults transfers directly.

What follows is how these ideas manifest in practice.

---

## 3.1 Design Philosophy

Immutability by default. Mutation when explicitly requested.

Most bugs come from unexpected mutation — someone changed a value you thought was stable. Hindsight makes the safe choice the default choice.

---

[← Chapter Index](03_-variables.md) | [Next: Declarations →](03_01-declarations.md)
