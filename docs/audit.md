---
title: Audit
order: 4
---
An audit answers who did what, when, and with what result. Name the action on the
route, and every call is recorded, also the refused and the failed ones.

Each record is a log with the text `audit`, linked to the trace, with these fields:

| Field | What |
|---|---|
| `audit.action` | the name given on the route |
| `audit.outcome` | `success`, `denied` (401 or 403) or `failure` (any other error) |
| `user.id`, `audit.issuer` | who: the subject and the issuer of the token. Empty without a valid token |
| `client.address` | from where |
| `http.request.method`, `http.route`, `url.path` | what was called |
| `http.response.status_code`, `error.type` | the result |

After a timeout the outcome is `failure`, but the operation may have
been done: the record describes the answer, not the data.

**Where it goes.** The same way as the other logs, whatever `LOG_LEVEL` says. When
logs are not exported, or the queue is full, the record is written to the console. In
the Collector, route the logs with `audit.action` to a storage of their own, with the
retention and access that the audit needs; the application logs usually have neither.

**What it does not guarantee.** The record leaves in the background, after the answer:
one still waiting is lost if the process is killed. When losing one is not acceptable,
keep the console exporter on, or save the record in the database, in the transaction
of the operation itself.

Requests refused before reaching the route, such as a body above `MAX_BODY`, are not recorded.
Neither are messages and periodic jobs.

## Route.Audit

Records every call to the route. It fails at start-up without a name.

- `action` — the name of the action, such as `order.delete`. Keep it stable: searches depend on it.

### Example: Seeing who removed an order

The first call is allowed and the second refused. Both are recorded.
`issuer.p21` is in [Testing with tokens](access.md#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Delete("/orders/:id", func(r: *micro.Request) { r.NoContent() }).Role("admin").Audit("order.delete")
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 > service.log 2>&1 &
ADMIN=$(curl -s 'localhost:8081/token?sub=brigitte&roles=admin')
CLERK=$(curl -s 'localhost:8081/token?sub=nuno&roles=clerk')
curl -s -o /dev/null -X DELETE -H "authorization: Bearer $ADMIN" localhost:8080/orders/1
curl -s -o /dev/null -X DELETE -H "authorization: Bearer $CLERK" localhost:8080/orders/1
sleep 1
grep -oE '"audit.action".*"audit.issuer":"[a-z]*"' service.log
```

```output
"audit.action":"order.delete","audit.outcome":"success","user.id":"brigitte","audit.issuer":"default"
"audit.action":"order.delete","audit.outcome":"denied","user.id":"nuno","audit.issuer":"default"
```

## Request.Audit

Adds a detail to the record of the current request, such as the identifier of what was
created. It has no effect in a route without `Route.Audit`, and does not replace the fields above.

- `name` — the name of the field.
- `value` — the value. Never secrets, and personal data only when the audit requires it.

### Example: Recording which order was created

The path is the same for all of them, so the record needs the identifier.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Post("/orders", func(r: *micro.Request) {
        r.Audit("order.id", json.Int(42))
        r.Text(201, "created")
    }).Anonymous().Audit("order.create")
    s.Run()
}
```

```sh
p21c run main.p21 > service.log 2>&1 &
curl -s -o /dev/null -X POST localhost:8080/orders
sleep 1
grep -oE '"order.id".*"audit.outcome":"[a-z]*"' service.log
```

```output
"order.id":42,"audit.action":"order.create","audit.outcome":"success"
```
