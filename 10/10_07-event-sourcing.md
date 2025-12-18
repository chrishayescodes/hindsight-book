# 11.7 Event Sourcing

State machines + messages = natural event sourcing:

```hindsight
actor Account(id: AccountId) {
    state: AccountState,
    events: List<AccountEvent>,

    fn receive(cmd: AccountCommand) -> AccountState {
        let event = match (state, cmd) {
            (Active { balance }, Deposit amount) =>
                Deposited { amount, newBalance: balance + amount },
            (Active { balance }, Withdraw amount) where balance >= amount =>
                Withdrawn { amount, newBalance: balance - amount },
            _ => NoOp,
        };

        events.append(event);
        apply(state, event)
    }

    fn rebuild() -> AccountState {
        events.fold(Initial, apply)
    }
}
```

---

## What is Event Sourcing?

Traditional systems store current state. An account has a balance of $100. When a deposit happens, the balance becomes $150. The fact that a deposit occurred is lost—only the result remains.

Event sourcing stores events. The account has events: Created, Deposited($50), Deposited($100), Withdrawn($50). The current state is derived by replaying events. The history is preserved.

---

## Why Event Sourcing?

### Audit Trail

Every change is recorded. "How did the balance become negative?" Replay the events and see exactly which transactions occurred in which order.

### Temporal Queries

"What was the balance on March 15th?" Replay events up to that date.

### Debugging

"What caused this bug?" Replay the exact sequence of events that led to the error state.

### Recovery

Events are immutable facts. If state becomes corrupted, rebuild it from events. If a bug caused incorrect state transitions, fix the bug and rebuild.

---

## Natural Fit with Actors

The actor model already separates commands (inputs) from state (internal). Event sourcing adds events (recorded facts) as the bridge between them:

1. Actor receives command
2. Command validated against current state
3. Event generated if valid
4. Event persisted
5. State updated by applying event

The `receive` function becomes a pure function from (state, command) to event. The `apply` function becomes a pure function from (state, event) to state. Both are testable without side effects.

---

## Rebuilding State

```hindsight
fn rebuild() -> AccountState {
    events.fold(Initial, apply)
}
```

State can be rebuilt from events at any time. This enables:
- Recovery from corruption
- Migration to new state shapes
- Testing with historical data
- Debugging production issues locally

---

[← Timeouts & Parallelism](10_06-timeouts-parallelism.md) | [Next: Summary →](10_08-summary.md)
