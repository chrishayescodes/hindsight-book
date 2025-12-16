# 2.9 Tools Indicate Gaps

When an ecosystem requires a tool, it often signals something the language didn't address:

| Tool | What It Addresses |
|------|-------------------|
| Linters | Language permits code the community discourages |
| Type checkers (mypy, TypeScript) | Language lacks static types |
| Formatters | No standard style |
| ORMs | Impedance mismatch between language and database |
| Moment.js / date-fns | Inadequate date handling |

These tools provide enormous value—they've made real codebases better. But they also raise a question: what if some of these concerns were addressed at the language level?

Hindsight explores that question. Whether it answers it well is a different matter.

---

## 2.10 Borrowing, Not Inventing

Many of Hindsight's concepts aren't new. They're borrowed:

| Concept | Origin | Battle-tested? |
|---------|--------|----------------|
| Union types | ML, Haskell, TypeScript | Decades of use |
| Immutability by default | Functional programming | Decades of use |
| Pattern matching | ML, Erlang, Rust | Decades of use |
| Errors as values | Go, Rust, functional languages | Decades of use |
| Option types instead of null | ML, Haskell, Rust, Swift | Decades of use |

These aren't experiments. They're established ideas being combined.

Some concepts *are* novel—or at least less proven:

| Concept | Status |
|---------|--------|
| Named types with `where` constraints | Reasoning exists, but limited real-world validation |
| Construction-as-validation | Logical extension of parse-don't-validate, but taken further |
| Typed DSL boundaries | Sketched, not proven at scale |

For the novel concepts, there's reasoning—explored throughout this book—but not proof. The distinction matters: borrowing battle-tested ideas is different from inventing new ones. Hindsight tries to do more of the former than the latter.

---

## 2.10.1 Boundaries Are Already DSLs

Every interesting program talks to something else. Databases. APIs. Browsers. File systems. And at every one of these boundaries, you're already using a domain-specific language—whether you acknowledge it or not.

```
Boundary          Language
─────────────────────────────
Database          SQL
Browser           HTML, CSS, JavaScript
API contracts     JSON Schema, OpenAPI
Configuration     YAML, TOML, JSON
Build systems     Make, Gradle, custom DSLs
```

These aren't arbitrary choices. SQL exists because set-based relational operations don't map cleanly to imperative code. HTML exists because document structure isn't the same as program logic. Each boundary language evolved to express something that general-purpose languages express poorly.

Current approaches to this reality:

| Approach | Problem |
|----------|---------|
| Strings | No compile-time validation. SQL injection. Typos become runtime errors. |
| ORMs/Builders | Verbose. Leak abstractions. Can't express everything the underlying language can. |
| Code generation | Build complexity. Stale artifacts. Two sources of truth. |
| External tools | Separate compilation step. Integration friction. |

These tools add value, but they're working around a fundamental mismatch: the host language wasn't designed to embed other languages.

The question isn't whether to use DSLs at boundaries—you already do. The question is whether the language acknowledges this or forces you to pretend otherwise.

Why should the language at a boundary be the same as the main language? It shouldn't. SQL is better at expressing queries than method chains. HTML is better at expressing document structure than nested function calls. The specialized language exists because it's the right tool for that problem.

What's missing isn't a way to avoid DSLs—it's a way to *embed them safely*. Type-checked. Validated at compile time. With the host language's type system reaching into the embedded language and vice versa.

```hindsight
// The SQL is SQL. The type system ensures it matches.
let users = @sql {
    SELECT id, email, name
    FROM users
    WHERE active = true
} as List<User>;
```

This isn't about replacing SQL with a Hindsight equivalent. It's about acknowledging that boundaries speak different languages and providing first-class support for that reality. The embedded language stays expressive. The host language provides safety.

General-purpose languages treat boundary DSLs as an afterthought—strings to be parsed at runtime, if at all. A language designed for enterprise web development, where most of the interesting work happens at boundaries, can make them a first-class concern.

### Sidebar: Who Creates DSLs?

An obvious question: what about boundaries that don't have built-in DSLs? What about proprietary protocols, industry-specific systems, or integrations that don't exist yet?

Hindsight's position is intentionally restrictive: **DSL creation requires expertise**.

This isn't gatekeeping for its own sake. A DSL for a boundary encodes everything that can go wrong at that boundary. Miss a failure mode, and every program using that DSL has a latent bug. Get the retry semantics wrong, and you've built thundering herds into the language. Misunderstand the protocol's consistency guarantees, and you've created data corruption waiting to happen.

The pushback is predictable: "So only experts can create DSLs? That's elitist."

Perhaps. But consider the alternative. In most ecosystems, anyone can publish an HTTP client library. The result is dozens of libraries with subtly different timeout behaviors, inconsistent error handling, and varying degrees of correctness. Each project reinvents the same boundary, often getting it slightly wrong in ways that only surface under load.

Hindsight takes the position that boundaries are too important to democratize. The expertise required to correctly model HTTP's failure modes, SQL's transaction semantics, or a message queue's delivery guarantees isn't something a weekend project can replicate.

What Hindsight *does* provide:

| What | Who |
|------|-----|
| DSL framework | Language provides the structure |
| Core DSLs (http, sql, file) | Built by protocol experts |
| Vendor DSLs (aws.sqs, azure.servicebus) | Built by vendor experts or community with expert review |
| Custom DSLs | Built by organizations with domain expertise |

The framework enforces that every DSL answers the same questions: What can fail? What's never safe to hide? What should be configurable? The expertise is in the answers, not the structure.

This is "experts do expert work" applied to language design. Application developers shouldn't need to understand HTTP/2 flow control to make a web request. But someone should—and that someone should encode their knowledge once, correctly, for everyone.

---

## 2.11 Positioning to Avoid V2

The language is named for hindsight—the unfair advantage of going last.

```
Past designers:    Made the best calls they could with information available.
Hindsight:         Has fifty years of outcomes they couldn't have known.
```

This isn't criticism. Tony Hoare added null because it was easy and nothing suggested it would matter. Brendan Eich built JavaScript in ten days because that's what the timeline allowed. The C designers made mutation the default because memory was expensive and immutability seemed like a luxury. These were reasonable decisions. The consequences only became visible after decades of use at scale.

Hindsight's advantage isn't being smarter. It's being later. The outcomes are documented. The patterns are known. What seemed reasonable in 1970 or 1995 can now be evaluated against fifty years of evidence.

The other advantage is focus. General-purpose languages must serve everyone: game developers who need predictable memory layouts, systems programmers who count cycles, scientists who need numerical precision, web developers who need safety. Every decision becomes a compromise between competing needs.

This explains many of the choices that seem problematic in hindsight. Null wasn't a mistake if you're writing C for systems programming—checking for invalid pointers is part of the job. Mutable state wasn't a mistake if you're squeezing performance from limited hardware. Manual memory management wasn't a mistake if you need deterministic resource cleanup. These features serve real needs. They just don't serve *enterprise web development* needs.

General-purpose languages can't remove null because someone needs it. They can't default to immutable because someone needs the performance. They can't enforce error handling because someone needs to ignore it. Every footgun has a constituency.

A language designed for enterprise web development doesn't have that constraint. It can make opinionated choices that would be wrong for other domains but right for this one. No null? Fine—enterprise apps can use option types. Immutable by default? Fine—the performance cost is negligible next to database round trips. Mandatory error handling? Fine—silent failures in business logic are unacceptable.

Narrowing the domain isn't a limitation. It's what makes different choices possible—choices that general-purpose languages couldn't make without abandoning the users who need what Hindsight removes.

This is what the book-first approach is for. Every decision documented. Every edge case considered. Every objection addressed before a single line of compiler code gets written. The cost of changing a design document is measured in hours. The cost of changing a shipped language is measured in decades of backward compatibility.

Hindsight's strategic positioning:

| Strategy | Purpose |
|----------|---------|
| Book before language | Think it through when changes are cheap |
| Learn from 50 years of outcomes | We know how decisions played out |
| Narrow domain focus | Fewer problems to solve means fewer to get wrong |
| Willingness to throw away work | During design, not after shipping |

A V2 means the V1 shipped with something that didn't work out. Hindsight's bet is that enough is now known—not because we're wiser, but because we have evidence they didn't—to avoid needing one.

### Scoped Expertise

That said, Hindsight doesn't claim omniscience. It provides types like `USPostalAddress` because postal systems are well-documented. It doesn't claim to provide medical codes, financial instruments, or aviation standards. Those require domain experts.

The framework is provided. The extension points exist. Expertise comes from elsewhere.

---

[← Helping vs Hiding](02_05-abstractions.md) | [Next: Commitments →](02_07-commitments.md)
