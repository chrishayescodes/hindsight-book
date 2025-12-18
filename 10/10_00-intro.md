# Chapter 11: Async & Actors

> *"Async is state, not syntax. State machines are explicit, not hidden."*

---

## The Problem With async/await

```typescript
async function process() {
    const a = await step1();
    const b = await step2(a);
    const c = await step3(b);
    return c;
}
```

The state machine is hidden:
- What happens if there's a crash between step1 and step2?
- Can it resume?
- What state was reached?
- Where are the suspension points?

The `async/await` syntax makes asynchronous code look synchronous. This is marketed as a benefit—developers can write sequential-looking code that handles concurrency automatically.

But the cost is hidden state. Every `await` is a suspension point. Every suspension point is a potential crash location. Every crash location needs recovery logic. And none of this is visible in the code.

Enterprise applications need to answer questions like:
- "The payment was charged but the order wasn't created—what happened?"
- "The job ran for 3 hours and then disappeared—where did it stop?"
- "The user saw an error but we have no logs—what state were we in?"

With hidden state machines, these questions require forensic investigation. With explicit state machines, they require reading the code.

---

[← Chapter Index](10_-async.md) | [Next: State Machines →](10_01-state-machines.md)
