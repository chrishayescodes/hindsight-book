# 2.12 Commitments and Non-Commitments

**What Hindsight commits to:**

| Commitment | What It Means |
|------------|---------------|
| Get it right up front | Don't ship what isn't ready |
| Throw away work during design | Wrong direction? Restart before it's expensive |
| Scoped expertise | Only claim mastery where it exists |
| Rationale documentation | Every decision has a "why" |

**What Hindsight doesn't commit to:**

| Non-Commitment | Why |
|----------------|-----|
| Versioned primitives | Accumulates mistakes instead of preventing them |
| Backward compatibility at all costs | Design carefully; don't plan for failure |
| Mastering every domain | Experts exist |
| Shipping before ready | The cost of wrong is too high |

---

## 2.13 Why Now?

Language design has historically required massive investment: years of compiler development, ecosystem building, documentation, tooling. Domain-specific languages were luxuries—interesting in academia, occasionally built by well-funded teams, but generally too expensive for most problems.

AI changes the economics.

And crucially, compiler development is *exactly* the kind of domain where AI assistance shines. This isn't asking AI to invent something novel or navigate an undocumented frontier. Compiler construction is one of the most thoroughly documented domains in computer science. Lexers, parsers, ASTs, type checkers, code generators—the patterns are known. The textbooks exist. The theory is settled. Fifty years of compiler literature means AI has a deep well to draw from.

Consider what building a typed DSL for SQL validation would have required five years ago: a dedicated team, months of parser development, ongoing maintenance, documentation that would drift from implementation. The cost made it impractical for all but the largest organizations.

Now? AI-assisted development makes rapid prototyping viable. Parser generators, syntax definitions, error message generation—tasks that once took weeks can be explored in days. The barrier to experimentation has dropped dramatically.

This doesn't make language design *easy*. The hard problems—type system soundness, semantic coherence, long-term maintainability—remain hard. But the upfront investment required to even *start* exploring has decreased.

For Hindsight, this means:

- **Narrower scope becomes viable.** A language targeting enterprise web development specifically—not trying to serve everyone—can be explored without corporate backing.
- **DSL boundaries become feasible.** Typed SQL blocks, validated configuration, structured markup—features that would have been prohibitively expensive to build can now be prototyped and iterated.
- **The book-first approach becomes practical.** AI can help stress-test ideas, generate examples, explore edge cases—accelerating the thinking phase that precedes implementation.

Whether this actually works remains to be seen. AI assistance doesn't guarantee good design; it just makes more design exploration possible. But if there was ever a moment when an opinionated, domain-specific language could emerge from outside the traditional channels, this might be it.

---

[← Evidence & Positioning](02_06-evidence.md) | [Chapter 3: Variables & Mutability →](03-variables.md)
