# 2.12 Strategic Positioning

The evidence from fifty years of language design informs a strategy:

| Strategy | Purpose |
|----------|---------|
| Book before language | Think it through when changes are cheap |
| Learn from 50 years of outcomes | We know how decisions played out |
| Narrow domain focus | Fewer problems to solve means fewer to get wrong |
| Willingness to throw away work | During design, not after shipping |

A V2 means the V1 shipped with something that didn't work out. Hindsight's bet is that enough is now known—not because we're wiser, but because we have evidence they didn't—to avoid needing one.

This is what the book-first approach is for. Every decision documented. Every edge case considered. Every objection addressed before a single line of compiler code gets written. The cost of changing a design document is measured in hours. The cost of changing a shipped language is measured in decades of backward compatibility.

### Sidebar: Your Bug Is Someone's Feature

Shipped code is rigid in ways that new code isn't. Not because of technical constraints—refactoring is well-understood. The rigidity is social.

Once code ships, users adapt to it. They build workflows around its behaviors. They write scripts that depend on its output format. They develop muscle memory for its quirks. What you see as a bug, they see as the thing that makes their Tuesday report work.

This is sometimes called Hyrum's Law: *With a sufficient number of users of an API, it does not matter what you promise in the contract—all observable behaviors of your system will be depended on by somebody.*

JavaScript's type coercion rules are the canonical example. `[] + []` produces `""`. `[] + {}` produces `"[object Object]"`. `{} + []` produces `0`. These aren't bugs—they're the documented behavior of the language. And somewhere, someone's production system depends on exactly this behavior.

Languages can't remove these quirks because removal breaks real code. They can only add new options, deprecate old ones, and watch the complexity accumulate. TypeScript doesn't remove JavaScript's type coercion—it adds a parallel type system that warns about it. The original behavior remains, forever.

This is why "V2 will fix it" is a trap. V2 either breaks backward compatibility (breaking users) or maintains it (keeping the mistakes). There is no third option.

The only way to avoid shipping bugs-that-become-features is to not ship bugs. Which means thinking harder before shipping. Which is why Hindsight writes the book first.

### Scoped Expertise

Hindsight doesn't claim omniscience. It provides types like `USPostalAddress` because postal systems are well-documented. It doesn't provide medical codes, financial instruments, or aviation standards. Those require domain experts.

The framework is provided. The extension points exist. Expertise comes from elsewhere.

---

## 2.13 Commitments and Non-Commitments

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

## 2.14 Why Now?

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

[← Evidence](02_06-evidence.md) | [Chapter 3: Variables & Mutability →](03_-variables.md)
