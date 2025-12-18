# 11.8 Summary

| Concept | Implementation |
|---------|----------------|
| Async is state | Explicit state machines |
| Actors process messages | Single-threaded, supervised |
| Messages are unions | Same type system |
| Serialization automatic | Types know their shape |
| Supervision handles failure | Parents decide recovery |
| State can persist | Survive restarts |

---

## Key Principles

**Async is state, not syntax.** The `async/await` keywords hide state machines. Explicit state machines show all states, enable persistence, and support resumption.

**Actors isolate state.** No shared mutable state means no race conditions. Each actor is a sequential program that communicates through messages.

**Messages are types.** The same union types and pattern matching used for data modeling apply to messages. No special message syntax, no stringly-typed communication.

**Supervision centralizes error policy.** Workers do work; supervisors handle failures. The separation clarifies responsibility and enables hierarchical recovery.

**Serialization is structural.** Types know their shape. Serialization derives from structure without annotations. Schema changes cause compile errors.

**Event sourcing is natural.** Actors already separate commands from state. Adding events creates an audit trail, enables temporal queries, and supports recovery.

---

## The Tradeoff

This model is more verbose than `async/await`. It requires explicit state definitions, message types, and supervision hierarchies. The verbosity is intentional—it forces developers to think about states, failures, and recovery.

For applications where reliability matters—payment processing, order management, financial systems—the explicitness pays off in debuggability and recovery. For simple scripts and throwaway code, it's overkill.

The enterprise web development context this book assumes generally benefits from explicit state. Production outages are expensive. Debugging hidden state machines is expensive. The upfront verbosity is an investment in operational clarity.

---

[← Event Sourcing](10_07-event-sourcing.md) | [Chapter Index](10_-async.md) | [Chapter 11: Configuration →](../11/11_-configuration.md)
