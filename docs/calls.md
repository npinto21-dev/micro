---
title: Context and calls
order: 5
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

```p21
owner := ctx.Issuer + "/" + ctx.Subject
email := ctx.Claims.Get("email").Str()
@"%owner %email"
```

`Claims` has everything the issuer put in the token, under the name the issuer
uses. A claim inside another is read one level at a time. A missing claim gives
`""`, not an error, so check it before using it to decide access:

```p21
tenant := ctx.Claims.Get("https://shop.example.com/tenant").Str()
city := ctx.Claims.Get("address").Get("locality").Str()
if (tenant == "") { error("the token has no tenant", "forbidden") }
@"%tenant %city"
```

Do not use an email or a user name to decide who owns something. Both can change
or pass to another person. Use `Issuer` and `Subject`.

## Ctx.Call

Calls another service and returns the JSON of a 2xx answer, or JSON null when the
answer is empty. Any other answer is an error: 400 and 422 give `invalid`, 401
`unauthorized`, 403 `forbidden`, 404 `notfound`, 409 `conflict`, 429 `toomany`,
and the rest `unavailable`.

- `service` — the service name.
- `method` — the HTTP method.
- `path` — the path, starting with `/`.
- `body` — the JSON body, or `json.Null()`.

```p21
v, err := ctx.Call("customers", "GET", $"/customers/%id", json.Null())
if (err != null) {
    if (err.kind == "notfound") { error("the customer does not exist", "invalid") }
    error(err)
}
@v.Get("name").Str()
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

```p21
body := json.Object()
body.Set("amount", json.Int(10))
res, err := ctx.Send("payments", "POST", "/charges", body, {"idempotency-key": $"order-%id"})
if (err != null) { error(err) }
if (res.Status == 402) { error("the payment was refused", "conflict") }
```
