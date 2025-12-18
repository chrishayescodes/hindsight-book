# 11.2 Actor Systems

Long-running processes as state machines:

```hindsight
actor OrderProcessor(id: OrderId) {
    state: OrderProcessState,

    fn receive(msg: OrderMessage) -> OrderProcessState {
        match (state, msg) {
            (Pending, ItemsReceived items) =>
                Validating { items },

            (Validating { items }, ValidationPassed) =>
                ReadyToCharge { items },

            (ReadyToCharge { items }, PaymentReceived payment) =>
                Charged { items, payment },

            (Charged { items, payment }, ShipmentConfirmed tracking) =>
                Shipped { items, payment, tracking },

            (_, Cancel reason) =>
                Cancelled { reason, at: state },

            _ => state,  // Invalid transition ignored
        }
    }
}
```

---

## Actor Properties

- **Single-threaded**: One message at a time
- **State persisted**: After each transition
- **Location transparent**: Could be local or remote
- **Supervision**: Parent actors handle child failures
- **Crash recovery**: Restart from persisted state

The actor model treats concurrency as isolated state machines communicating through messages. Each actor processes one message at a time, updates its state, and can send messages to other actors.

This eliminates shared mutable state—the source of most concurrency bugs. Race conditions become impossible when only one thread ever touches an actor's state.

---

## Messages

Everything at boundaries is messages:

```hindsight
type OrderMessage =
    | ItemsReceived { items: List<Item> }
    | ValidationPassed
    | ValidationFailed { reason: String }
    | PaymentReceived { payment: PaymentInfo }
    | ShipmentConfirmed { tracking: TrackingNumber }
    | Cancel { reason: String }
```

Messages are union types. Same type system. Same pattern matching.

The message type defines all possible inputs to an actor. The state type defines all possible states. The `receive` function defines all valid transitions. Invalid messages for the current state are handled explicitly—ignored, logged, or rejected.

---

## Why Actors?

Traditional threading shares memory between threads. This requires locks, mutexes, and careful coordination. Bugs are subtle—race conditions that appear once in a million runs, deadlocks that only happen under load.

Actors share nothing. Communication happens through messages. Each actor is a sequential program that happens to receive input from a queue. The concurrency model is simple: actors run in parallel, messages are delivered asynchronously, state is never shared.

This is the model Erlang pioneered in 1986. It's how WhatsApp handles millions of concurrent connections. It's how Akka brings fault tolerance to the JVM. The pattern works at scale.

---

[← State Machines](10_01-state-machines.md) | [Next: Serialization →](10_03-serialization.md)
