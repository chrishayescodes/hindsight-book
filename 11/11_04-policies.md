# 12.6 App-Level Policies

Cross-cutting concerns:

```hindsight
app policy http {
    before_request: (req) => {
        req.headers.add("Authorization", "Bearer {getToken()}");
        req.headers.add("X-Request-Id", RequestId.generate());
    },

    after_response: (req, res, duration) => {
        metrics.record("http.request", {
            method: req.method,
            status: res.status,
            duration: duration,
        });
    },

    on_error: (req, err) => {
        log.error("HTTP failed", { url: req.url, error: err });
    },
}
```

Policies apply automatically to all calls within their scope. They handle cross-cutting concerns like authentication, logging, and metrics without polluting individual call sites.

---

[← Defaults](11_03-defaults.md) | [Next: Visibility & Validation →](11_05-visibility-validation.md)
