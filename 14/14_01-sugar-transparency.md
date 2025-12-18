# Chapter 14: Toolchain

## 14.3 Sugar Transparency

When sugar (spread, pipes) fails, errors show both forms:

```
Error at line 47:
  let user = { ..dto, id: UserId(dto.id) };
              ^^^^^

Expanded to:
  let user = User {
      id: UserId(dto.id),
      name: dto.name,
      email: dto.email,      // ERROR: String is not Email
  };

Cannot assign String to Email. Did you mean: email: Email(dto.email)?
```

**Sugar is convenience, not concealment.**

---

## 14.4 Annotated Desugaring

```bash
$ hindsight emit --annotate src/main.hs
```

Output:
```hindsight
// Original: let result = data |> parse |> validate;
// ↓ Pipe expansion
let result = validate(parse(data));

// Original: let updated = { ..order, status: "shipped" };
// ↓ Spread expansion
let updated = Order {
    id: order.id,
    customer: order.customer,
    items: order.items,
    status: "shipped",
};
```

Every transformation explained.

---

[← Introduction](14_00-intro.md) | [Next: Compile-Time AOP →](14_02-aop.md)
