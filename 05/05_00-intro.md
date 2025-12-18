# Chapter 5: Operators

> *"Every failure traces to physics. The CPU has finite registers. The network has finite bandwidth. The disk has finite space. A type system might acknowledge this."*

---

Operators are where abstract code meets physical reality. Addition seems simple—until the result exceeds what a 32-bit register can hold. Division seems straightforward—until the divisor is zero. These aren't edge cases. They're physics.

Most languages hide this. C wraps silently. JavaScript produces `Infinity`. Rust panics differently in debug versus release. Developers learn the reality only when production breaks.

What might happen if the first addition taught the lesson?

---

## 5.1 Arithmetic: Where Physics Enters

Integers are finite. This is not opinion—it's how CPUs work. A 32-bit signed integer holds values from -2,147,483,648 to 2,147,483,647. Add 1 to the maximum, and... what?

Different languages answer differently:

| Language | Behavior | When You Learn |
|----------|----------|----------------|
| C | Wraps silently | Production bug |
| Python | Arbitrary precision | Never (hidden allocation) |
| JavaScript | Becomes `Infinity` | Console confusion |
| Rust (debug) | Panics | Test failure |
| Rust (release) | Wraps silently | Production bug |
| Java | Wraps silently | Production bug |

One possible response: surface the reality in the type.

```hindsight
let sum = a + b;  // Returns i32 | OverflowError
```

The first time a developer writes this, they ask: "Why does addition return a union?" And they learn: computer arithmetic has limits. This is the same model an expert uses. The beginner just encounters less of it at first.

---

### Sidebar: The Direct Path Forces Education

Other languages hide overflow to seem "easy." Developers build incorrect mental models. The code works—until it doesn't.

What if the language taught reality from day one? `a + b` returns `i32 | OverflowError`. There's no scenario where a developer adds two numbers without learning that integers can overflow.

Whether this trade-off is worth the friction remains an open question. The philosophy is clear: teaching correct models might beat providing comfortable lies. But friction is real, and the enterprise web development context—where most arithmetic involves small quantities like page counts, retry attempts, and order totals—might make this overkill for the common case.

The tension is genuine. This exploration doesn't resolve it; it surfaces it.

---

### Sidebar: When Overflow Killed a Rocket

On June 4, 1996, the European Space Agency's Ariane 5 rocket exploded 37 seconds after launch. The cause: a 64-bit floating-point number was converted to a 16-bit signed integer, and the value exceeded 32,767.

The inquiry, chaired by Professor Jacques-Louis Lions of the Académie des Sciences, found that programmers had protected four of seven critical variables against overflow—but not this one. They assumed the value would never exceed the bounds. The assumption was correct for Ariane 4. It was wrong for Ariane 5.

Cost: $370 million in destroyed spacecraft. Four years of delayed scientific research.

The Lions Report became a landmark in software engineering education. Its core finding: assumptions about value ranges are dangerous when they live only in programmers' heads. What might happen if the type system encoded them explicitly?

---

### Sidebar: The Patriot's Fatal Third of a Second

On February 25, 1991, a Patriot missile battery failed to intercept an incoming Scud missile, killing 28 soldiers in Dhahran, Saudi Arabia.

The cause: time was measured in tenths of a second and multiplied by 0.1 to convert to seconds. But 0.1 cannot be represented exactly in binary floating-point. The tiny error—about 0.000000095 per tenth of a second—accumulated over 100 hours of system uptime into a drift of about 0.34 seconds.

A Scud travels over half a kilometer in 0.34 seconds. The missile was outside the tracking window. The interception never happened.

The U.S. General Accounting Office documented the failure (GAO/IMTEC-92-26). The lesson: arithmetic on computers is not mathematics. It's physics. And physics has limits the type system might acknowledge.

---

[← Chapter Index](05_-operators.md) | [Next: Arithmetic Handling →](05_01-arithmetic.md)
