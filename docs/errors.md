---
title: Errors
order: 4
---
Handlers report failures with `error(message, kind)`. The kind decides the HTTP
status, and the answer is `application/problem+json` (RFC 9457).

| Kind | Status |
|---|---|
| `badrequest`, `json` | 400 |
| `unauthorized` | 401 |
| `forbidden` | 403 |
| `notfound` | 404 |
| `conflict` | 409 |
| `invalid` | 422 |
| `toomany` | 429 |
| `unavailable` | 503 |
| `timeout` | 504 |
| any other, or a panic | 500 |

```p21
if (id == 0) { error("no such order", "notfound") }
```

```json
{"type":"about:blank","title":"Not Found","status":404,"detail":"no such order","traceId":"4bf92f35..."}
```

For a 5xx the message stays in the logs and in the trace. The caller only gets
the title and the `traceId`, which finds the request in both.

A panic ends that request with a 500 and the service keeps running.

In Pinto21 the direct caller must handle an error, or it becomes a panic. Pass it
on to keep its kind:

```p21
v, err := ctx.Call("customers", "GET", "/customers/1", json.Null())
if (err != null) { error(err) }
r.JSON(200, v)
```
