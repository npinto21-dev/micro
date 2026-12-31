---
title: Context and calls
order: 6
---
`micro.Ctx` says who is asking and in which trace. It is the same for a request,
a message or a job, so make it the first parameter of the business code.

Calls to other services carry the trace and the caller's token, have a deadline,
are retried when that is safe, and stop for a while when the target keeps
failing.

The address of the service `customers` is `CUSTOMERS_URL`, or
`http://customers:8080` when that is not set. A `-` in the name becomes `_`.

| Behaviour | Rule |
|---|---|
| Deadline | `CALL_TIMEOUT_MS` for each wait on the connection |
| Retries | up to 3 attempts for GET, HEAD, PUT, DELETE, or any call with an `idempotency-key` header; after a connection failure or 429, 502, 503, 504 |
| Circuit breaker | 5 failures in a row stop the calls to that service for 5 seconds, then one attempt decides |
| Token | the caller's own; in messages and jobs, the service's |
| Redirects | not followed |

**Calls without a user.** A message or a job has no user token. Set
`AUTH_CLIENT_ID` and `AUTH_CLIENT_SECRET` and the service gets a token of its own
with OAuth 2.0 client credentials. HTTP requests never use it, not even anonymous
ones, so a caller cannot borrow the permissions of the service.

## Ctx

A value: copy it freely and use it from several tasks.

- `Subject` — the identifier of the user: the `sub` of the token, or the claim in `AUTH_SUBJECT_CLAIM`. It is `""` without a user.
- `Issuer` — the name of the issuer that authenticated the user.
- `Roles` — the roles of the token, read from the claims set for its issuer.
- `Scopes` — the scopes of the token, read the same way.
- `Claims` — all the claims of the token.
- `TraceId` — the trace identifier.

`Claims` has everything the issuer put in the token, under the name the issuer
uses. A claim inside another is read one level at a time. A missing claim gives
`""`, not an error, so check it before using it to decide access:

Do not use an email or a user name to decide who owns something. Both can change
or pass to another person. Use `Issuer` and `Subject`.

### Example: Who is calling

A field that is not in the token gives an empty text.
`issuer.p21` is in [Testing with tokens](access.md#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func describe(ctx: micro.Ctx) : string {
    email := ctx.Claims.Get("email").Str()
    phone := ctx.Claims.Get("phone").Str()
    return $"%ctx.Issuer/%ctx.Subject, roles %ctx.Roles, email [%email], phone [%phone]"
}

func main() {
    s := micro.New("profile")
    s.Get("/me", func(r: *micro.Request) { r.Text(200, describe(r.Ctx)) })
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
TOKEN=$(curl -s 'localhost:8081/token?sub=u-17&roles=admin&email=brigitte@example.com')
curl -s -w '\n' -H "authorization: Bearer $TOKEN" localhost:8080/me
```

```output
default/u-17, roles ["admin"], email [brigitte@example.com], phone []
```

## Ctx.Call

Calls another service and returns the JSON of a 2xx answer, or JSON null when the
answer is empty. Any other answer is an error: 400 and 422 give `invalid`, 401
`unauthorized`, 403 `forbidden`, 404 `notfound`, 409 `conflict`, 429 `toomany`,
and the rest `unavailable`.

- `service` — the service name.
- `method` — the HTTP method.
- `path` — the path, starting with `/`.
- `body` — the JSON body, or `json.Null()`.

### Example: Two services, one asking the other

The same program is started twice. The first finds the second by `CUSTOMERS_URL`. The error of the
second reaches the caller with a message that makes sense to them.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func customer(r: *micro.Request) {
    if (r.Param("id") != "1") { error("no such customer", "notfound") }
    v := json.Object()
    v.Set("name", json.Str("Brigitte"))
    r.JSON(200, v)
}

func order(r: *micro.Request) {
    id := r.Param("customer")
    v, err := r.Ctx.Call("customers", "GET", $"/customers/%id", json.Null())
    if (err != null) {
        if (err.kind == "notfound") { error("the customer does not exist", "invalid") }
        error(err)
    }
    r.Text(200, "an order of " + v.Get("name").Str())
}

func main() {
    s := micro.New(micro.Env("NAME", "orders"))
    s.Anonymous()
    s.Get("/customers/:id", customer)
    s.Get("/orders/:customer", order)
    s.Run()
}
```

```sh
NAME=customers PORT=8081 p21c run main.p21 &
CUSTOMERS_URL=http://localhost:8081 p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/orders/1
curl -s -w ' %{http_code}\n' localhost:8080/orders/9
```

```output
an order of Brigitte 200
{"type":"about:blank","title":"Unprocessable Content","status":422,"detail":"the customer does not exist","traceId":"..."} 422
```

## Ctx.Send

Like `Call`, but returns the response as it came and accepts headers. It only
raises an error when there is no response. Use it to read a status or a header,
or to make a POST safe to retry.

- `service` — the service name.
- `method` — the HTTP method.
- `path` — the path, starting with `/`.
- `body` — the JSON body, or `json.Null()`.
- `headers` — extra headers. An `authorization` here replaces the caller's token.

### Example: Paying only once

The key says that it is always the same payment, so it is safe to try again after a failure. A refusal
is an answer like any other: look at `Status`.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func charge(r: *micro.Request) {
    body := json.Object()
    body.Set("amount", json.Int(r.HTTP.BodyJSON().Get("amount").Int()))
    if (body.Get("amount").Int() > 100) {
        r.Text(402, "not enough money")
        return
    }
    r.Text(201, "paid, with the key " + r.Header("idempotency-key"))
}

func pay(r: *micro.Request) {
    id := r.Param("id")
    amount := json.Parse(r.Query("amount"))
    body := json.Object()
    body.Set("amount", amount)
    res, err := r.Ctx.Send("payments", "POST", "/charges", body, {"idempotency-key": "order-" + id})
    if (err != null) { error(err) }
    if (res.Status == 402) { error("the payment was refused", "conflict") }
    r.Text(200, res.Body#string)
}

func main() {
    s := micro.New(micro.Env("NAME", "orders"))
    s.Anonymous()
    s.Post("/charges", charge)
    s.Post("/orders/:id/pay", pay)
    s.Run()
}
```

```sh
NAME=payments PORT=8081 p21c run main.p21 &
PAYMENTS_URL=http://localhost:8081 p21c run main.p21 &
curl -s -w ' %{http_code}\n' -X POST 'localhost:8080/orders/7/pay?amount=10'
curl -s -w ' %{http_code}\n' -X POST 'localhost:8080/orders/7/pay?amount=500'
```

```output
paid, with the key order-7 200
{"type":"about:blank","title":"Conflict","status":409,"detail":"the payment was refused","traceId":"..."} 409
```
