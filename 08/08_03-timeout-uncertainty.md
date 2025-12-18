# Chapter 8: Errors & Faults

## 8.5 Timeout Is Uncertainty

Timeout is special. It's not like other errors:

```
Connection Refused:  Server said no        → CERTAIN failure
HTTP 500:            Server said error     → CERTAIN failure
Timeout:             Waiting stopped        → UNCERTAIN
```

The operation might have:
- Never arrived at server
- Arrived, still processing
- Completed, response lost
- Completed, response slow

### The Type Model

```hindsight
type HttpResult<T> =
    | Success { value: T }
    | Failure { error: HttpError }           // Certain failure
    | Uncertain { reason: UncertainReason }  // Unknown outcome

type UncertainReason =
    | Timeout { after: Duration }
    | ConnectionLost { phase: RequestPhase }

type RequestPhase =
    | SendingRequest       // Lost while sending
    | WaitingForResponse   // Sent, waiting
    | ReceivingResponse    // Response started
```

### Handling Uncertainty

```hindsight
match http { POST "/orders" body: order } {
    Success o => done(o),

    Failure e => {
        // Certain failure — safe to retry
        retry();
    },

    Uncertain u => {
        // Unknown outcome — must check before retry
        match checkOrderExists(order.idempotencyKey) {
            Some existing => done(existing),
            None => retry(),
        }
    },
}
```

### Idempotency Keys Make Retry Safe

```hindsight
let result = http {
    POST "/orders"
    body: order
    idempotency_key: order.clientId
};
// Now safe to retry on Uncertain — server will dedupe
```

---

[← Fault Layers](08_02-fault-layers.md) | [Next: Retry Strategies →](08_04-retry.md)
