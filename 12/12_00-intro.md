# 13.1-13.2 Philosophy & The Mechanism

## 13.1 Philosophy

Escape hatches exist. They cannot be silent.

Every shortcut is tracked: location, type, reason, date, author. Debt is visible at creation, not discovered in crisis.

---

## 13.2 The Mechanism

### Without Annotation: Warning

```hindsight
match apiCall {
    Success s => process(s),
    _ => return,
}

// WARNING: Incomplete match. Ignoring: Timeout, HttpError, MappingError
// Add #[allow(incomplete_match, reason: "...")] to acknowledge
```

### With Annotation: Acknowledged

```hindsight
#[allow(incomplete_match, reason: "TODO: handle timeout after retry logic ships")]
match apiCall {
    Success s => process(s),
    _ => return,
}

// No warning. But tracked.
```

The annotation silences the warning but creates a permanent record. The debt exists whether you acknowledge it or not—acknowledgment just makes it queryable.

---

[← Chapter 13: Technical Debt](12_-debt.md) | [Next: Annotations →](12_01-annotations.md)
