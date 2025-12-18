# Preface

## The Domain

This exploration is grounded in a specific context: **enterprise web development**.

Not systems programming. Not game engines. Not scientific computing. The problems being examined are the problems of business software built for the browser:

- Configuration that works locally but fails in production
- Null pointer exceptions in code that seemed safe
- Exception handlers that swallow errors silently
- Deeply nested conditionals that nobody can follow
- SQL queries built from concatenated strings
- Type systems that don't prevent the bugs that actually happen
- The React/TypeScript treadmill of complexity
- Framework churn that exhausts rather than enables

These aren't new observations. Hoare called null his billion-dollar mistake in 2009. The Rust community has been talking about ownership and safety for over a decade. Functional programming has offered alternatives to exceptions for even longer.

And yet, most developers still work in ecosystems where these problems persist. The lessons haven't fully propagated. The defaults haven't changed.

A question surfaces: what if they did? What if a language made different defaults? What if the easy path were also the safe path?

This book is an attempt to think through what that might look like.

---

## What Such a Language Might Imagine

A language built on these principles might imagine a world where:

- **Null doesn't exist.** Absence is explicit, modeled with `T?` or union types, and the compiler ensures handling.

- **Exceptions don't exist.** Errors are values in the return type. Forgetting to handle failure becomes impossible because the type system won't allow it.

- **Mutation is opt-in.** Immutable by default. Mutability must be explicitly chosen.

- **Deep nesting is structurally discouraged.** No `if/else` chains. Pattern matching enforces exhaustive, flat handling.

- **Strings know what they are.** SQL, HTML, and other structured data have compile-time validation, not runtime prayer.

- **Overflow is visible.** `a + b` might overflow, and the type says so.

These are aspirations. Each one raises questions not yet fully answered. Each one has edge cases not yet considered. Each one might be wrong—not just in implementation, but in conception.

---

[← Introduction](00_00-intro.md) | [Next: Scope & Invitation →](00_02-scope.md)
