# Preface

> *"I call it my billion-dollar mistake. It was the invention of the null reference in 1965... I couldn't resist the temptation to put in a null reference, simply because it was so easy to implement."*
> — Tony Hoare, QCon London 2009

---

> *"Perfection is achieved, not when there is nothing more to add, but when there is nothing left to take away."*
> — Antoine de Saint-Exupéry

---

> *"Good judgment comes from experience, and experience comes from bad judgment."*
> — Fred Brooks

---

## What This Book Is

This is not a language specification.

This is an exploration—a thought experiment about what a programming language *might* look like if the lessons of the past fifty years were taken seriously. The language described in these pages is fictional. It does not exist. Whether it *could* exist, in the form imagined here, remains an open question.

The name "Hindsight" reflects exactly that: the benefit of looking backward at decades of language design, production failures, 3am debugging sessions, and accumulated wisdom. The question being asked: **what if it were possible to start over?**

Hindsight cuts both ways. Yes, it means seeing the mistakes—the billion-dollar null, the exception that silently swallowed an error, the mutable state that corrupted itself. But it also means seeing the solutions that emerged: Rust's `mut` keyword that makes mutation visible, ML's pattern matching that eliminates entire categories of bugs, Haskell's type inference that reduces boilerplate without sacrificing safety. Learning from the past means learning from both.

Hindsight means learning from the past—both what went wrong and what went right.

Some will ask whether these ideas can be implemented efficiently. That's a fair question—but it's not the one being asked here. This is an exploration of principles, not a proof of feasibility.

---

## An Inversion

Dennis Ritchie built C, then documented it. The language came first; the book followed.

This book doesn't assume that sequence. Maybe the language never gets built. Maybe it can't be. The value isn't in eventual implementation—it's in thinking through what a language *should* do, freed from the constraints of what's easy to build.

That said: the landscape has shifted. Fifty years of language lessons are documented and searchable. AI can accelerate both exploration and implementation. A domain-specific language—one tailored for enterprise web development rather than designed to be everything to everyone—might be more tractable than the general-purpose languages of the past. The thought experiment might be more actionable than it once would have been.

---

[← Preface Index](00_-preface.md) | [Next: The Domain →](00_01-domain.md)
