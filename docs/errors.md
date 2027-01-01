---
title: Errors
order: 5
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
| `unavailable`, `busy` | 503 |
| `timeout` | 504 |
| any other, or a panic | 500 |

```json
{"type":"about:blank","title":"Not Found","status":404,"detail":"no such order","traceId":"4bf92f35..."}
```

For a 5xx the message stays in the logs and in the trace. The caller only gets
the title and the `traceId`, which finds the request in both.

A panic ends that request with a 500 and the service keeps running.

In Pinto21 the direct caller must handle an error, or it becomes a panic. Pass it
on to keep its kind:

### Example: One route for each kind of mistake

The caller knows what went wrong, except when the fault is in the service.

```p21
use p21@npinto21-dev/micro@v0

func find(r: *micro.Request) {
    switch (r.Param("id")) {
        case "1" { r.Text(200, "a pen") }
        case "2" { error("the disk is full", "io") }
        else { error("no such order", "notfound") }
    }
}

func main() {
    s := micro.New("orders")
    s.Get("/orders/:id", find).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
for id in 1 2 3; do curl -s -w ' %{http_code}\n' localhost:8080/orders/$id; done
```

```output
a pen 200
{"type":"about:blank","title":"Internal Server Error","status":500,"traceId":"..."} 500
{"type":"about:blank","title":"Not Found","status":404,"detail":"no such order","traceId":"..."} 404
```

### Example: Passing an error on

In Pinto21 the direct caller must handle an error, or it becomes a panic. Pass it
on to keep its kind.

```p21
use p21@npinto21-dev/micro@v0

func price(product: string) : int {
    if (product != "pen") { error("we do not sell " + product, "notfound") }
    return 3
}

func total(product: string, quantity: int) : int {
    each, err := price(product)
    if (err != null) { error(err) }
    return each * quantity
}

func main() {
    s := micro.New("orders")
    s.Get("/total/:product", func(r: *micro.Request) {
        sum, err := total(r.Param("product"), 2)
        if (err != null) { error(err) }
        r.Text(200, $"%sum")
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/total/pen
curl -s -w ' %{http_code}\n' localhost:8080/total/car
```

```output
6 200
{"type":"about:blank","title":"Not Found","status":404,"detail":"we do not sell car","traceId":"..."} 404
```
