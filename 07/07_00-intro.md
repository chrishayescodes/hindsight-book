# 7.1 What History Teaches

JavaScript's `this` remains one of the language's most documented pain points. Whether `this` refers to the global object, the calling context, or `undefined` depends on how the function was called—not how it was defined. Brendan Eich has acknowledged this was a consequence of the ten-day design sprint. Decades of blog posts, Stack Overflow questions, and framework workarounds trace back to this single decision.

Python's explicit `self` generates recurring debate. Every method must declare `self` as its first parameter, then callers must ignore it at call sites. This was deliberate—explicit is better than implicit—but it creates visual noise that other languages avoid.

C++ function overloading enables powerful generic programming but introduces resolution rules complex enough to fill chapters in language specification documents. "Which overload was called?" becomes a debugging question, not an obvious fact. The complexity compounds when templates enter the picture.

Go placed the receiver outside the parameter list: `func (p *Person) Name() string`. This creates a visual distinction between methods and functions. The choice was controversial—some found it clear, others found it inconsistent with how methods are called.

These are not theoretical concerns. They are documented, measured, and in some cases publicly regretted. A language designed with hindsight might learn from them.

---

[← Chapter 7: Functions](07_-functions.md) | [Next: Function Declaration →](07_01-declarations.md)
