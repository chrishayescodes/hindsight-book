# Hindsight Philosophy

**Date:** December 2025  
**Status:** Design Document  
**Source:** Collaborative design sessions

---

## The Zen of Hindsight

```
Names mean something.
Not Address. USPostalAddress.
Not String. EmailAddress.
Not Number. Money.

The direct path forces education.
The first addition teaches overflow.
The first absence teaches None.
The first boundary teaches failure.

If it can fail, the type says so.
If it can't, the type proves it.

Constraints are features.
What you can't do protects you.

Helping and hiding are not the same.
Abstractions should elevate, not obscure.

Sugar is convenience, not concealment.
See what it becomes. Always.

Boundaries force failure planning.
Physics doesn't care about your deadline.

There is no exception.
Only known failure modes and DSL bugs.

Escape hatches exist.
They cannot be silent.

Debt is visible at creation.
Not discovered in crisis.

Simple, not easy.
A beginner learns the real model.
An expert uses more of it.

If a pattern is common, it's a feature.
If a tool is required, the language failed.

We will get things wrong.
Replace. Don't patch. Learn.

We are not masters of every domain.
Provide tools. Welcome experts.

Don't ship what we can't get right.
If wrong, start fresh.

The book before the language.
Think it through, or don't build it.

DSLs version. The language doesn't.
We control one. Protocols control the other.

There are faults we can type.
There are faults we cannot.
Protocol faults: type them.
Process death: design for it.

Timeout is not failure.
Timeout is uncertainty.
Retry on failure is safe.
Retry on uncertainty needs idempotency.

Standards exist. Proprietary exists.
The name tells the truth.
Lock-in is visible.

Every domain has decades of knowledge.
We cannot master them all.
Framework from us. Expertise from experts.
A DSL is not a weekend project.

Constraints enable optimization.
The compiler knows more, not less.

Every language has a trapdoor.
Ours is explicit, documented, auditable.
Use it when needed. Own it.

Hindsight: because we know better now.
And tomorrow, we'll know more.
```

---

## The Principles Explained

### Names Mean Something

Bad names lie. `Address` implies all addresses are the same. They're not — they're locale-specific. `String` implies any text is fine. It's not — domain values have rules.

Good names teach. `USPostalAddress` teaches that addresses are locale-specific. `EmailAddress` teaches that not all strings are emails. `Money` teaches that currency math has rules.

The language teaches by example. When we provide `USPostalAddress`, developers learn to write `CompanyAddress` with their own constraints.

→ *See: [Type System Spec](hindsight-spec-types.md)*

### The Direct Path Forces Education

Other languages hide complexity to seem "easy." Developers build wrong mental models. Production breaks.

Hindsight exposes reality from day one. The first addition teaches overflow. The first absence teaches None. The first boundary teaches failure.

A beginner learns the same model as an expert. The expert just uses more of it. No "training wheels" that break later.

→ *See: [Type System Spec](hindsight-spec-types.md)*

### Types Are Truth

If it can fail, the type says so. If it can't, the type proves it. The signature IS the documentation.

No hidden exceptions. No "check the docs to see what throws."

→ *See: [Type System Spec](hindsight-spec-types.md)*

### Constraints Are Features

What you can't do is what protects you. No null prevents null pointer exceptions. No inheritance prevents the diamond problem. No exceptions prevent hidden control flow. Immutable by default prevents spooky action at a distance.

These aren't limitations. They're protections.

→ *See: [Type System Spec](hindsight-spec-types.md)*

### Helping and Hiding Are Not the Same

Each abstraction layer hid more. Each layer helped more. We conflated the two.

Machine code programmers knew registers were finite, overflow was real, I/O could fail. Abstractions hid these truths. Productivity increased. Understanding decreased.

Hindsight's principle: abstractions should elevate, not obscure. Help with syntax, naming, composition. Never hide what the hardware knows. Never hide what physics dictates.

→ *See: [Type System Spec](hindsight-spec-types.md)*

### Sugar Is Convenience, Not Concealment

Syntactic sugar makes code shorter. It should never hide what's happening. When sugar fails, errors show what you wrote, what it expanded to, and where it broke.

No magic. No mystery. Convenience without concealment.

→ *See: [Type System Spec](hindsight-spec-types.md)*

### Boundaries Force Failure Planning

Physics doesn't negotiate. HTTP touches network cards and cables. Files touch disks. Databases touch remote machines. These aren't "edge cases." They're reality.

The type system reflects this. Boundary calls return `T | Error | Uncertain`. You cannot ignore physics. You can only acknowledge it.

→ *See: [Boundaries Spec](hindsight-spec-boundaries.md)*

### There Is No Exception

"Exception" conflates two different things: known failure modes (HTTP timeout, disk full) and truly exceptional events (cosmic ray, CPU on fire).

Known failures aren't exceptional. They're expected. The type should say so. Truly exceptional events kill the process. That's correct.

→ *See: [Boundaries Spec](hindsight-spec-boundaries.md), [Faults Spec](hindsight-spec-faults.md)*

### Escape Hatches Exist — They Cannot Be Silent

Sometimes you can't handle a failure right now. That's fine. But you must acknowledge it. Every escape hatch is documented, tracked, and visible.

→ *See: [Technical Debt Spec](hindsight-spec-debt.md)*

### Debt Is Visible At Creation

Every `#[allow(...)]` annotation is tracked. Location, type, reason, date, author. Debt doesn't hide until crisis. It's visible from day one.

→ *See: [Technical Debt Spec](hindsight-spec-debt.md)*

### Simple, Not Easy

Easy hides complexity. Seems friendly. Breaks later.

Simple exposes complexity clearly. Harder at first. Correct forever.

A beginner who learns the simple model has the same understanding as an expert. They just use less of it at first.

### Common Patterns Become Features

Null checks everywhere? Non-nullable default with `T | None`. Value objects? `named` types with `where`. State machines? Union types. Error handling? Pattern matching.

If everyone writes the same boilerplate, the language should provide it.

### Tools Indicate Failure

Linters compensate for languages that allow bad code. Type checkers compensate for languages without types. Formatters compensate for no standard style.

These tools exist because languages failed. Hindsight aims to not need them.

### We Will Get Things Wrong

The language is named for learning from mistakes. That includes our own.

We don't version. We don't patch. We don't accumulate cruft. If we get something wrong: admit it, replace it, start fresh.

No V2 will fix it. If we can't get it right, we don't ship it.

### We Are Not Masters of Every Domain

We provide `USPostalAddress`. We don't provide medical codes, financial instruments, aviation standards. Those come from domain experts, not us.

We provide the framework. Experts provide the knowledge.

### The Book Before The Language

You can only "get it right up front" if you think it through up front.

Write the book. Debate the book. When the book is right, implement it. Implementation matches book — or implementation is wrong.

The book forces the thinking. The thinking prevents the mistakes. The lack of mistakes makes "No V2" viable.

### DSLs Version, The Language Doesn't

The language core doesn't version. Replace or get it right.

DSLs version because protocols evolve. HTTP/2 → HTTP/3. Postgres 15 → 16. Not our control. We adapt.

→ *See: [Boundaries Spec](hindsight-spec-boundaries.md)*

### Faults Have Layers

Protocol faults (HTTP timeout, SQL error): we can type them.
Process death (OOM, killed): we cannot type them. We design for restart.
Infrastructure failure (node down, region outage): outside our process.

We type what we can catch. We can't catch our own death.

→ *See: [Faults Spec](hindsight-spec-faults.md)*

### Timeout Is Uncertainty

Connection refused: we know it failed. HTTP 500: we know it failed. Timeout: we stopped waiting. We don't know what happened.

The type distinguishes Success, Failure, and Uncertain. Retry on failure is safe. Retry on uncertainty needs idempotency.

→ *See: [Faults Spec](hindsight-spec-faults.md)*

### Standards vs Proprietary

`sql.iso` is portable. `sql.sqlserver` is Microsoft. The name tells the truth. Lock-in is visible, searchable, quantified.

→ *See: [Boundaries Spec](hindsight-spec-boundaries.md)*

### Domain Expertise Required

Every domain has decades of hard-won knowledge. HTTP retries need jitter. DOM events bubble and capture. SQL has isolation levels. WebSockets need heartbeats.

A DSL is not a weekend project. It's encoded expertise.

→ *See: [Boundaries Spec](hindsight-spec-boundaries.md)*

### Constraints Enable Optimization

No null means no null checks. No exceptions means no exception tables. No inheritance means direct dispatch. Immutable by default means safe parallelization.

The compiler knows more, not less. Zero-cost abstractions come from constraints.

→ *See: [Optimization Spec](hindsight-spec-optimization.md)*

### Every Language Has a Trapdoor

Python escapes to C. Rust escapes to unsafe. C escapes to assembly.

Hindsight's trapdoor: `#[allow(...)]`. Explicit, documented, auditable. Use it when needed. Own it.

→ *See: [Optimization Spec](hindsight-spec-optimization.md)*

---

## Our Commitments

| Commitment | What It Means |
|------------|---------------|
| Get it right up front | Don't ship what we can't get right |
| Replace, not patch | Wrong? Start fresh. No cruft. |
| Public admission | When we're wrong, we say so clearly |
| Scoped expertise | Only ship what we can master |
| Community domains | Welcome experts for domains we can't own |
| Rationale documentation | Every decision has a "why" that can be challenged |

## What We Don't Commit To

| Non-Commitment | Why |
|----------------|-----|
| Versioned primitives | Accumulates mistakes. Replace instead. |
| Backward compatibility | Sometimes we're wrong. Replacing matters more. |
| Mastering every domain | Experts exist. We're not them. |
| Permanent decisions | Evidence can change our minds. |
| Patching mistakes | We replace. We start fresh. We learn. |

---

## Specification Documents

| Document | Content |
|----------|---------|
| [hindsight-spec-types.md](hindsight-spec-types.md) | Type system, named types, unions, state machines, spread operator |
| [hindsight-spec-boundaries.md](hindsight-spec-boundaries.md) | DSLs, protocols, failure modes, standards vs proprietary |
| [hindsight-spec-faults.md](hindsight-spec-faults.md) | Fault layers, timeouts, uncertainty, retry strategies |
| [hindsight-spec-debt.md](hindsight-spec-debt.md) | Technical debt tracking, escape hatches, annotations |
| [hindsight-spec-async.md](hindsight-spec-async.md) | Async as state machines, actors, messages, serialization |
| [hindsight-spec-configuration.md](hindsight-spec-configuration.md) | Configuration layers, defaults, progressive disclosure |
| [hindsight-spec-optimization.md](hindsight-spec-optimization.md) | Constraints enable optimization, trapdoors |

---

## The Tagline

**Hindsight: because we know better now. And tomorrow, we'll know more.**

Through naming, typing, and constraints — we teach what we know.
Through scoping, replacing, and humility — we acknowledge what we don't.
Through writing the book first — we refuse to build what we haven't thought through.
Through framework and expertise — we let domain experts encode their decades of knowledge.

**Helping and hiding are not the same. We refuse to conflate them.**
