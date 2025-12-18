# 14.4 Profile-Guided Optimization

```bash
$ hindsight build --profile
$ ./app --profile
$ hindsight profile --show

Hot Paths:
──────────
1. src/processing/transform.hs:47  42% of time
2. src/processing/validate.hs:89   23% of time

Optimization Opportunities:
───────────────────────────
- process(): 847 bounds checks in hot loop
  Consider: #[allow(unchecked_index)] if indices proven safe
```

The profiler identifies where time is spent. The tooling suggests specific optimizations. The developer makes informed decisions rather than guessing.

---

## Don't Guess, Measure

Intuition about performance is often wrong:
- The function you think is slow isn't
- The "obvious" optimization doesn't help
- The hot path is somewhere unexpected

Profile first. Identify actual bottlenecks. Then optimize with data.

---

## Build Configuration

```hindsight
build {
    optimization: {
        level: release,
        overflow_checks: false,  // Global disable in release
        bounds_checks: true,     // Usually keep these
        lto: true,
    }
}
```

Global settings control default behavior. Release builds might disable overflow checks globally—the tradeoff between safety and speed chosen at build time.

---

## Per-Site Override

Per-site control still available:

```hindsight
#[overflow_checks(on)]
fn safeMath(a: i32, b: i32) -> i32 | OverflowError {
    a + b
}
```

Even when global settings disable checks, individual functions can re-enable them. Critical financial calculations might always check for overflow, regardless of build mode.

The hierarchy:
1. Language default (safe)
2. Build configuration (may relax)
3. Per-function annotation (may override either direction)
4. Per-expression operator (`+!` always unchecked)

---

## Profile-Guided Compilation

Beyond just showing hot paths, profile data can guide compilation:

```bash
$ hindsight build --use-profile=./profile.data
```

The compiler uses runtime data to:
- Inline hot functions more aggressively
- Optimize branch prediction for observed patterns
- Layout code for better instruction cache usage

This closes the loop: run with profiling, analyze results, recompile with data, deploy optimized binary.

---

[← Optimization Levels](13_03-optimization-levels.md) | [Next: Summary →](13_05-summary.md)
