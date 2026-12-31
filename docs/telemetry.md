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

### Example: One line for each order

The text is always the same, and what changes goes in the fields: it is easier to search. `Debug`
only appears with `LOG_LEVEL=DEBUG`.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func create(r: *micro.Request) {
    f := json.Object()
    f.Set("order.id", json.Int(42))
    r.Ctx.Debug("checking the stock", f)
    r.Ctx.Info("order created", f)
    r.Ctx.Warn("the stock is low", f)
    r.Text(201, "created")
}

func main() {
    s := micro.New("orders")
    s.Post("/orders", create).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 > service.log 2>&1 &
curl -s -o /dev/null -X POST localhost:8080/orders
sleep 1
grep 'order.id' service.log
```

```output
{"time":"...","level":"INFO","service":"orders","msg":"order created","trace_id":"...","span_id":"...","order.id":42}
{"time":"...","level":"WARN","service":"orders","msg":"the stock is low","trace_id":"...","span_id":"...","order.id":42}
```

## Service.Info, Service.Warn, Service.Error

The same outside a request, with no trace.

- `msg` — the text.
- `fields` — a JSON object, or `json.Null()`.

### Example: Saying how the service was started

These lines belong to no request, so they have no trace.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    f := json.Object()
    f.Set("region", json.Str(micro.Env("REGION", "eu-west")))
    s.Info("starting", f)
    if (micro.Env("BACKUP_URL", "") == "") { s.Warn("there is no backup", json.Null()) }
}
```

```sh
p21c run main.p21
```

```output
{"time":"...","level":"INFO","service":"orders","msg":"starting","region":"eu-west"}
{"time":"...","level":"WARN","service":"orders","msg":"there is no backup"}
```

## Ctx.Count, Service.Count

Add to a business counter.

- `name` — the metric name, such as `orders.created`.
- `n` — how much to add.
- `attrs` — a JSON object, or `json.Null()`. Use attributes with few possible values, never identifiers: a service keeps at most 2000 series.

### Example: Counting orders by channel

The same program is started twice: once as the service, and once in the place of the Collector, to
show what arrives there.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Anonymous()
    s.Post("/orders", func(r: *micro.Request) {
        a := json.Object()
        a.Set("channel", json.Str("web"))
        r.Ctx.Count("orders.created", 1, a)
        r.NoContent()
    })
    s.Post("/v1/metrics", func(r: *micro.Request) {
        for (m in r.HTTP.BodyJSON().Get("resourceMetrics").At(0).Get("scopeMetrics").At(0).Get("metrics").Items) {
            if (m.Get("name").Str() != "orders.created") { continue }
            @"orders.created = %1", m.Get("sum").Get("dataPoints").At(0).Get("asInt").Str()
        }
        r.NoContent()
    })
    s.Run()
}
```

```sh
PORT=8081 p21c run main.p21 > collector.log 2>&1 &
export OTEL_SDK_DISABLED=false OTEL_TRACES_EXPORTER=none OTEL_LOGS_EXPORTER=none
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:8081 OTEL_METRIC_EXPORT_INTERVAL=500
p21c run main.p21 &
curl -s -X POST localhost:8080/orders
curl -s -X POST localhost:8080/orders
sleep 2
grep -m 1 'created = 2' collector.log
```

```output
orders.created = 2
```

## Ctx.Span

Measures a part of the work as a span. Use the context the function receives, so
that calls and logs inside it appear under the span. An error marks the span as
failed and reaches the caller.

- `name` — a constant name.
- `f` — the function to measure.

### Example: Measuring one part of a request

The function receives a context of its own: what it logs appears under the span. Its error reaches the caller.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func price(ctx: micro.Ctx, product: string) : int {
    total := 0
    _, err := ctx.Span("calculate price", func(inside: micro.Ctx) {
        inside.Info("calculating", json.Null())
        if (product != "pen") { error("we do not sell " + product, "notfound") }
        total = 3
    })
    if (err != null) { error(err) }
    return total
}

func main() {
    s := micro.New("orders")
    s.Get("/price/:product", func(r: *micro.Request) {
        total, err := price(r.Ctx, r.Param("product"))
        if (err != null) { error(err) }
        r.Text(200, $"%total")
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/price/pen
curl -s -w '%{http_code}\n' -o /dev/null localhost:8080/price/car
```

```output
3 200
404
```
