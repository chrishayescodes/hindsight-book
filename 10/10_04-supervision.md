# 11.4 Supervision Trees

Actors supervise other actors:

```hindsight
actor OrderSystem {
    children: {
        processor: OrderProcessor,
        inventory: InventoryManager,
        payments: PaymentProcessor,
    },

    supervision: {
        OrderProcessor: restart_on_failure { max: 3, window: 60s },
        InventoryManager: restart_on_failure { max: 5, window: 30s },
        PaymentProcessor: stop_on_failure,  // Critical — escalate
    },

    fn onChildFailure(child: ActorRef, error: Error) {
        match child {
            payments => escalate(error),
            _ => restart(child),
        }
    }
}
```

---

## Supervision Strategies

The supervision declaration specifies how failures are handled:

- **restart_on_failure**: Restart the actor with fresh state, up to a maximum number of times within a time window
- **stop_on_failure**: Stop the actor permanently, escalate to supervisor
- **resume_on_failure**: Keep the actor running, ignore the failure
- **escalate**: Pass the failure to the parent supervisor

Different actors warrant different strategies. A processor that handles independent requests can restart freely—each request is isolated. A payment processor might need to stop on failure—continuing with corrupted state risks financial errors.

---

## Why Supervision?

In traditional systems, error handling is local. Each function catches exceptions and decides what to do. This scatters error policy throughout the codebase.

Supervision centralizes error policy. The actor that fails doesn't decide how to recover—its supervisor does. This separates concerns:
- Workers do work
- Supervisors handle failures

The pattern comes from Erlang's "let it crash" philosophy. Rather than writing defensive code that tries to handle every possible error, let processes crash and let supervisors restart them. A fresh process is often the best recovery.

---

## Hierarchical Failure Handling

Supervisors form a tree. When a supervisor can't handle a failure, it escalates to its parent. The root supervisor makes final decisions—restart the entire subsystem, or shut down the application.

```
                OrderSystem
               /     |     \
    Processor   Inventory   Payments
       |            |           |
    Workers     Workers     Workers
```

A worker failure is handled by its direct supervisor. If workers fail too often, the supervisor itself fails and escalates. The parent can restart the entire subtree with fresh state.

This creates fault isolation. A bug in the inventory system doesn't take down payments. A flood of bad requests to one processor doesn't affect others.

---

[← Serialization](10_03-serialization.md) | [Next: Async Types →](10_05-async-types.md)
