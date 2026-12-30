---
title: Traces, metrics and logs
order: 10
---
The service sends the three signals to an OpenTelemetry Collector with OTLP over
HTTP, in JSON, by default to `http://localhost:4318`. Sending happens in the
background, so a slow or missing collector never delays a request.

Recorded without any code:

| Signal | What |
|---|---|
| Traces | requests, calls to services, database operations in `ctx.DB`, messages sent and processed |
| Metrics | `http.server.request.duration`, `http.client.request.duration`, `db.client.operation.duration`, `messaging.client.operation.duration`, `messaging.process.duration` |
| Logs | one line per request, start-up, shutdown and every 5xx, each with its trace |

A trace continues across services through the `traceparent` header.

Up to 4096 spans and 4096 logs wait in memory; beyond that, new ones are dropped.
With heavy traffic keep only a share of the traces, for example one in ten:

```sh
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

Never log or attach secrets or personal data.

## Ctx.Debug, Ctx.Info, Ctx.Warn, Ctx.Error

Write a log line linked to the current trace. `LOG_LEVEL` sets the minimum level.

- `msg` — a constant text. Put what varies in the fields.
- `fields` — a JSON object, or `json.Null()`.

```p21
f := json.Object()
f.Set("order.id", json.Int(id))
ctx.Info("order created", f)
```

## Service.Info, Service.Warn, Service.Error

The same outside a request, with no trace.

- `msg` — the text.
- `fields` — a JSON object, or `json.Null()`.

## Ctx.Count, Service.Count

Add to a business counter.

- `name` — the metric name, such as `orders.created`.
- `n` — how much to add.
- `attrs` — a JSON object, or `json.Null()`. Use attributes with few possible values, never identifiers: a service keeps at most 2000 series.

```p21
a := json.Object()
a.Set("channel", json.Str("web"))
ctx.Count("orders.created", 1, a)
```

## Ctx.Span

Measures a part of the work as a span. Use the context the function receives, so
that calls and logs inside it appear under the span. An error marks the span as
failed and reaches the caller.

- `name` — a constant name.
- `f` — the function to measure.

```p21
_, err := ctx.Span("calculate price", func(ctx: micro.Ctx) {
    ctx.Debug("calculating", json.Null())
})
if (err != null) { error(err) }
```
