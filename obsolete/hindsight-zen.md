# The Zen of Hindsight

**Date:** December 2025  
**Status:** Design Document  
**Source:** Collaborative design session

---

## The Principles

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

Hindsight: because we know better now.
And tomorrow, we'll know more.
```

---

## Names Mean Something

The language teaches through naming. Every name is a lesson.

### Bad Names Lie

| Bad Name | What It Implies | The Lie |
|----------|-----------------|---------|
| `Address` | All addresses are the same | They're locale-specific |
| `String` | Any text is fine | Domain values have rules |
| `number` | Just a number | Money, quantity, ID are different |
| `Date` | Simple concept | Time is many concepts |
| `Error` | Something went wrong | Errors have sources and types |
| `any` | Anything works | Types matter |

### Good Names Teach

| Good Name | What It Teaches |
|-----------|-----------------|
| `USPostalAddress` | Addresses are locale-specific |
| `EmailAddress` | Not all strings are emails |
| `Money` | Currency math has rules |
| `Instant` / `ZonedDateTime` | Time has different concepts |
| `HttpError` / `SqlError` | Errors have sources |
| `Draft` / `Submitted` / `Paid` | States are explicit |

### The Language Teaches By Example

When the language provides `USPostalAddress`, it teaches:
- Addresses aren't universal
- Names should be specific  
- Types encode domain knowledge

The developer then writes:

```hindsight
named CompanyAddress = USPostalAddress where {
    state == TX || state == CA,
}
```

They learned the pattern. They applied it. The language taught them.

---

## The Direct Path Forces Education

Other languages hide complexity to seem "easy." Developers build wrong mental models. Then production breaks.

Hindsight exposes reality from day one.

### The First Addition

```hindsight
let sum = a + b;  // Returns i32 | OverflowError
```

Day one, the developer learns: integers can overflow. CPUs are finite. This is reality.

### The First Absence

```hindsight
let user = findUser(id);  // Returns User | None

match user {
    User u => process(u),
    None => handleMissing(),
}
```

Day one, the developer learns: values can be absent. Handle it explicitly.

### The First Boundary

```hindsight
let customer = http { GET "/customers/{id}" expect: Customer };
// Returns Customer | HttpError | MappingError
```

Day one, the developer learns: HTTP can fail. Networks are physics. Handle it.

### No Unlearning

A beginner learns the same model as an expert. The expert just uses more of it.

No "training wheels" that break later. No "simplified" mode that lies. The truth from the start.

---

## If It Can Fail, The Type Says So

```hindsight
// Can fail — type says so
fn getCustomer(id: CustomerId) -> Customer | HttpError | MappingError

// Can't fail — type proves it
fn (order: Order) calculateTotal() -> Money

// The signature IS the documentation
```

No hidden exceptions. No "check the docs to see what throws." The type is the truth.

---

## Constraints Are Features

What you **can't** do is what protects you.

| Constraint | What It Prevents |
|------------|------------------|
| No null | Null pointer exceptions |
| No inheritance | Diamond problem, fragile base class |
| No exceptions | Hidden control flow, unhandled errors |
| No implicit coercion | `"11" + 1 = "111"` insanity |
| No force unwrap | Runtime crashes from `!` |
| Immutable by default | Spooky action at a distance |

These aren't limitations. They're protections.

---

## Sugar Is Convenience, Not Concealment

Syntactic sugar makes code shorter. It should never hide what's happening.

```hindsight
// What you write
let updated = { ..order, status: "shipped" };

// What it becomes (visible with --emit=desugar)
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: "shipped",
};
```

When sugar fails, the error shows both:
- What you wrote
- What it expanded to
- Where it broke

No magic. No mystery. Convenience without concealment.

---

## Boundaries Force Failure Planning

Physics doesn't negotiate.

| Boundary | Physics |
|----------|---------|
| HTTP | Network cards, cables, remote machines |
| File | Disks, permissions, inodes |
| Database | Remote machines, query engines |
| Queue | Brokers, network, persistence |

These aren't "edge cases." They're reality. The type system reflects this:

```hindsight
http { ... }  // Always returns T | HttpError | MappingError
file { ... }  // Always returns T | FileError
sql { ... }   // Always returns T | SqlError
```

You cannot ignore physics. You can only acknowledge it.

---

## There Is No Exception

"Exception" conflates two different things:

| Category | Reality | Response |
|----------|---------|----------|
| Known failure modes | HTTP timeout, disk full, overflow | Union types. Handle it. |
| Truly exceptional | Cosmic ray, CPU on fire | Process dies. That's correct. |

HTTP timeouts aren't exceptional. They happen constantly. They're expected. The type should say so.

```hindsight
// No throw. No try. No catch.
// Just honest return types.

fn fetch(url: Url) -> Response | HttpError | MappingError
```

---

## Escape Hatches Exist. They Cannot Be Silent.

Sometimes you can't handle a failure right now. That's fine. But you must acknowledge it.

```hindsight
// Ignoring failures — compiler warns
match result {
    Success s => process(s),
    _ => return,  // WARNING: ignoring HttpError, MappingError
}

// Acknowledged — warning silenced, debt tracked
#[allow(incomplete_match, reason: "TODO: handle after retry logic ships")]
match result {
    Success s => process(s),
    _ => return,
}
```

The escape hatch exists. It's documented. It's tracked. It's visible.

---

## Debt Is Visible At Creation

Every `#[allow(...)]` annotation is tracked:

```bash
$ hindsight debt

Technical Debt Report
=====================
Total annotations: 70

By Type:
  incomplete_match    47
  panic               12
  unwrap               8

Oldest:
  src/legacy/import.hs:47  (267 days)
  "TODO: handle edge cases"
```

Debt doesn't hide until crisis. It's visible from day one.

---

## Simple, Not Easy

**Easy:** Hide complexity. Seems friendly. Breaks later.

**Simple:** Expose complexity clearly. Harder at first. Correct forever.

| Easy (Lies) | Simple (Truth) |
|-------------|----------------|
| `var x = 5` (hoisted, mutable) | `let x = 5` (block-scoped, immutable) |
| `null` (absence is invisible) | `T \| None` (absence is explicit) |
| `throw` (failure is hidden) | `T \| Error` (failure is typed) |
| `async/await` (magic suspension) | State machine (explicit states) |

A beginner who learns the simple model has the same understanding as an expert. They just use less of it at first.

---

## If A Pattern Is Common, It's A Feature

| Common Pattern | Language Response |
|----------------|-------------------|
| Null checks everywhere | Non-nullable default, `T \| None` |
| Value objects (DDD) | `named` types with `where` |
| State machines | Union types |
| Error handling | `Result<T, E>`, pattern matching |
| Object mapping | Spread operator |
| Dependency injection | Parameterized `where` clauses |

If everyone writes the same boilerplate, the language should provide it.

---

## If A Tool Is Required, The Language Failed

| Tool | What It Compensates For |
|------|------------------------|
| Linters | Language allows bad code |
| Type checkers (mypy) | Language has no types |
| Formatters | No standard style |
| ORMs | Impedance mismatch |
| AutoMapper | No mapping support |
| Moment.js / date-fns | Bad date APIs |

These tools exist because languages failed. Hindsight aims to not need them.

---

## The Teaching Hierarchy

```
┌─────────────────────────────────────────────────────────────────────┐
│                      NAMES TEACH                                    │
│   USPostalAddress, not Address                                      │
│   Money, not number                                                 │
│   EmailAddress, not String                                          │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      TYPES TEACH                                    │
│   T | None teaches absence                                          │
│   T | Error teaches failure                                         │
│   Union variants teach states                                       │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      COMPILER TEACHES                               │
│   "You haven't handled None"                                        │
│   "You're ignoring HttpError, MappingError"                         │
│   "Overflow is possible here"                                       │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ERRORS TEACH                                   │
│   Show what you wrote                                               │
│   Show what it expanded to                                          │
│   Show where it broke                                               │
│   Show how to fix it                                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Hindsight vs Other Philosophies

### Python: "Easy to Start"

```python
x = 5           # No type
y = "5"         # Also no type
z = x + int(y)  # Works... sometimes
```

Easy to start. Hard to maintain. Errors at runtime.

### Rust: "Correct but Complex"

```rust
fn process(data: &'a mut Vec<Box<dyn Trait + Send + 'static>>) -> Result<(), Error>
```

Correct. Also intimidating. Steep learning curve.

### Hindsight: "Simple, Not Easy"

```hindsight
fn process(data: List<Item>) -> ProcessedData | ProcessingError
```

Clear. Honest. Same model from day one to year ten.

---

## Building The Hindsight Way

When you write Hindsight code, you're teaching future readers:

```hindsight
// This teaches: orders have states
type Order = 
    | Draft { ... }
    | Submitted { ... }
    | Paid { ... }

// This teaches: IDs aren't interchangeable
named OrderId = UUID;
named CustomerId = UUID;

// This teaches: money has rules
fn (order: Order) total() -> Money

// This teaches: external calls can fail
fn getCustomer(id: CustomerId) -> Customer | HttpError | MappingError

// This teaches: we chose to defer this
#[allow(incomplete_match, reason: "TODO: handle timeout")]
match result { ... }
```

Every line is a lesson. Write code that teaches truth.

---

## We Will Get Things Wrong

The language is named for learning from mistakes. That includes our own.

```
Hindsight about other languages:  "They made mistakes. We learned."
Hindsight about ourselves:        "We will make mistakes. We must learn."
```

### No V2 Will Fix It

We don't version. We don't patch. We don't accumulate cruft.

If we get something wrong:
1. We admit it
2. We replace it
3. We start fresh with what we learned

```hindsight
// We don't do this:
use Money from std.money.v2;  // NO — versioned primitives accumulate mistakes

// We do this:
// Money is right, or Money is replaced entirely
// There is no Money v1/v2/v3
```

This applies to us, not just other languages. We don't get to say "we'll fix it in v2." If we can't get it right, we don't ship it. If we shipped it wrong, we replace it — we don't patch it.

### Don't Do What We Can't Get Right

Some things we shouldn't attempt:

```hindsight
// We WON'T provide:
type Address = { ... }  // Too many locales, too much expertise needed

// We WILL provide:
type USPostalAddress = { ... }  // Scoped. We can get this right.
```

If we can't master it, we don't ship it. We leave room for those who can.

### We Are Not Masters of Every Domain

```hindsight
// We provided USPostalAddress
// We are NOT experts in:

//   Medical coding (ICD-10, CPT, SNOMED)
//   Financial instruments (ISIN, CUSIP, SEDOL)
//   Legal jurisdictions
//   Aviation (ICAO, IATA)
//   Shipping (IMO, container codes)
//   Telecommunications
//   Pharmaceuticals (NDC, RxNorm)
//   ...

// These come from domain experts, not us
use ICD10Code from community.medical;
use ISIN from community.finance;
use ICAOAirportCode from community.aviation;
```

We provide the tools. Domain experts provide the knowledge.

### The Hierarchy of Expertise

| Layer | Who Owns It | Examples |
|-------|-------------|----------|
| Language core | Hindsight team | Syntax, type system, compiler |
| Boundary DSLs | Protocol experts | HTTP, SQL, AMQP |
| Standard primitives | Hindsight team | Money, Date/Time, basic types |
| Domain primitives | Community experts | Medical codes, financial instruments |
| Application code | Everyone | Business logic |

### Admitting Mistakes

```markdown
## Retrospective: Money Division

**Original design:** Money.divide() returns Money

**What we got wrong:** Division by zero is possible. We hid a failure mode.

**What we did:** Money was replaced. The new Money.divide() returns Money | DivisionError.

**What we didn't do:** Ship Money v2. Accumulate both versions. Create migration paths.

**The cost:** Breaking change. Code that used old Money doesn't compile.

**Why it's worth it:** No cruft. No "which version?" No accumulated mistakes.
```

When we're wrong, we admit it publicly. Then we replace. We don't patch.

### When We're Wrong About Philosophy

Even our core principles might need replacement:

```markdown
## Retrospective: The "No If/Else" Decision

**Original rationale:** Prevents deep nesting.

**What we learned:** Simple boolean guards became awkward.
`when` handles most cases, but single-branch conditionals felt forced.

**Options:**
  1. Patch it: Add `if` alongside `when`. Accumulate syntax.
  2. Replace it: Remove `when`. Add `if` without `else`. Clean slate.

**Decision:** Replace. `when` is gone. `if` (without `else`) is in. 
For else-branches, use `match` or ternary. 

**Lesson:** Purity isn't the goal. Clarity is. And we don't patch.
```

We document the change. We explain the learning. We replace, not patch.

### What We Commit To

| Commitment | What It Means |
|------------|---------------|
| Get it right up front | Don't ship what we can't get right |
| Replace, not patch | Wrong? Start fresh. No cruft accumulation. |
| Public admission | When we're wrong, we say so clearly |
| Scoped expertise | Only ship what we can master |
| Community domains | Welcome experts for domains we can't own |
| Rationale documentation | Every decision has a "why" that can be challenged |

### What We Don't Commit To

| Non-Commitment | Why |
|----------------|-----|
| Versioned primitives | Accumulates mistakes. Replace instead. |
| Backward compatibility | Sometimes we're wrong. Replacing matters more. |
| Mastering every domain | Medical, legal, finance — experts exist. We're not them. |
| Permanent decisions | Evidence can change our minds. |
| Patching mistakes | We replace. We start fresh. We learn. |

### The Humility Clause

```
Hindsight is named for learning from mistakes.

The first mistakes we learned from were others'.
The next mistakes we learn from will be our own.

When others got it wrong, we didn't ask them to patch it.
We asked them to start fresh.

We hold ourselves to the same standard.

Get it right, or replace it.
No V2. No patches. No accumulated cruft.

This is not a contradiction.
This is the point.
```

---

## The Book Before The Language

You can only "get it right up front" if you think it through up front.

### The Usual Way (Backwards)

```
1. Build language
2. Discover problems
3. Patch problems
4. Write documentation
5. Documentation drifts from reality
6. V2 to fix what V1 got wrong
7. Repeat forever
```

### The Hindsight Way

```
1. Write the book
2. Debate the book
3. Revise the book
4. Community challenges the book
5. Revise again
6. When the book is right, implement it
7. Implementation matches book — or implementation is wrong
```

### Why This Makes "No V2" Possible

| Approach | Result |
|----------|--------|
| Code first, document later | Discover mistakes in production. Patch. Cruft. |
| Document first, code later | Discover mistakes in debate. Revise. Clarity. |

The book forces the thinking. The thinking prevents the mistakes. The lack of mistakes makes "No V2" viable.

### The K&R Inversion

Kernighan & Ritchie wrote "The C Programming Language" after C existed. It became the de facto spec.

Hindsight inverts this:

```
K&R:        Language → Book → Community
Hindsight:  Book → Community → Language
```

The book isn't documentation of what we built. It's the specification of what we will build. Implementation follows. If implementation diverges from book, implementation is wrong.

### What The Book Provides

| Benefit | How |
|---------|-----|
| Forced clarity | Can't write what you haven't thought through |
| Public debate | Challenge ideas before they're cast in code |
| Historical record | Why we chose X over Y |
| Implementation spec | Code must match book, not vice versa |
| Teaching tool | Learn philosophy before syntax |
| Community buy-in | People adopt what they helped shape |

### The Process

```
1. Deep conversations (philosophy, boundaries, types)
2. Synthesize into chapters
3. Multi-agent challenges on each chapter
4. Community debate
5. Ratify chapters when stable
6. Implement only ratified chapters
7. Implementation must match ratified spec
```

### What This Prevents

| Problem | How Book-First Prevents It |
|---------|---------------------------|
| "We'll fix it in V2" | Can't ship what isn't ratified |
| Undocumented decisions | Every decision is a chapter |
| Implementation drift | Spec is source of truth |
| Tribal knowledge | It's in the book |
| Premature coding | Can't code unratified chapters |
| Design by accident | Every feature is deliberate |

### The Courage Required

This takes longer. People will ask "where's the language?"

The answer:

```
It's in the book.
When the book is right, the language will follow.
We refuse to build what we haven't thought through.
That's what Hindsight means.
```

---

## DSLs Are Modular

Unlike the language core, DSLs version. This isn't hypocrisy — it's recognizing what we control.

### The Distinction

| Layer | Versioning | Rationale |
|-------|------------|-----------|
| Language core | No. Replace or get it right. | We control it. No excuses. |
| Standard primitives | No. Replace or get it right. | We designed it. No excuses. |
| DSLs | Yes. Modular adoption. | Protocols evolve. Not our control. |

### Why DSLs Are Different

Protocols aren't ours. They change:

```hindsight
// HTTP evolved (not our choice)
use dsl http.v2;        // HTTP/2 support
use dsl http.v3;        // HTTP/3 support

// PostgreSQL added features (not our choice)
use dsl postgres.v15;
use dsl postgres.v16;

// Redis changed (not our choice)
use dsl redis.v7;
```

### Adoption Is Project Choice

```hindsight
// Project A: conservative
use dsl http.v2;
use dsl postgres.v15;

// Project B: early adopter
use dsl http.v3;
use dsl postgres.v16;

// Both valid. Both compile. Your choice.
```

No forced upgrades. No "the whole ecosystem moved." Your project, your decision.

### Why This Isn't Hypocrisy

The "No V2" philosophy is about things we control:
- We chose the syntax
- We designed Money
- We designed the type system

If we got those wrong, that's on us. Replace, don't patch.

DSLs adapt to things we don't control:
- HTTP evolved (not our fault)
- Databases added features (not our fault)
- Protocols changed (not our fault)

Versioning DSLs isn't patching our mistakes. It's tracking external reality.

---

## Summary

| Principle | Expression |
|-----------|------------|
| Names mean something | `USPostalAddress` not `Address` |
| Direct path forces education | First addition teaches overflow |
| Types are truth | If it can fail, the type says so |
| Constraints are features | What you can't do protects you |
| Sugar is convenience | See what it becomes. Always. |
| Boundaries force planning | Physics doesn't negotiate |
| No exceptions | Known failures or DSL bugs |
| Escape hatches are loud | Cannot be silent |
| Debt is visible | Tracked from creation |
| Simple, not easy | Real model from day one |
| Common patterns are features | Don't write boilerplate |
| Tools indicate failure | Language should suffice |
| We will get things wrong | Replace, don't patch |
| Don't ship what we can't master | Scope to what we know |
| We're not domain masters | Community experts welcome |
| Book before language | Think it through, then build |
| DSLs version, language doesn't | We control one, not the other |

---

## The Tagline

**Hindsight: because we know better now. And tomorrow, we'll know more.**

Through naming, typing, and constraints — we teach what we know.
Through scoping, replacing, and humility — we acknowledge what we don't.
Through writing the book first — we refuse to build what we haven't thought through.
