---
title: Access control
order: 3
---
Every route needs a valid token unless it says otherwise. Rules are declared
where the route is registered, for one route or for the whole service, and are
checked before the handler runs.

| Rule | Meaning |
|---|---|
| none | any valid token |
| `.Anonymous()` | no token |
| `.Scope("a")`, repeated | the token has all the scopes |
| `.Role("a")`, repeated | the token has at least one of the roles |
| `.Issuer("a")`, repeated | the token comes from one of the named issuers |

A missing or invalid token gets 401; a valid token without permission gets 403.
Service rules and route rules both apply. The start-up log lists each route
with its final rule.

Tokens are JWTs from OpenID Connect issuers such as Keycloak, Entra ID or Auth0.
Signing keys are discovered, cached and refreshed.

**One issuer**

```sh
AUTH_ISSUER=https://login.example.com/realms/shop
AUTH_AUDIENCE=orders
```

**Several issuers**, for example staff and partners. Each one has its own keys
and audiences, and a token from any other issuer is refused.

```sh
AUTH_ISSUERS=staff,partners
AUTH_STAFF_ISSUER=https://login.example.com/realms/staff
AUTH_STAFF_AUDIENCE=orders
AUTH_PARTNERS_ISSUER=https://partners.example.com
AUTH_PARTNERS_AUDIENCE=orders
```

A role is only as trustworthy as whoever granted it. With several issuers, add
`.Issuer` to every route protected by a sensitive role or scope.

**Custom claim names.** By default, scopes are read from `scope` and `scp`, roles
from `roles` and `realm_access.roles`. When an issuer uses other names, list them,
separated by commas:

```sh
AUTH_ROLES_CLAIM=https://shop.example.com/roles,groups
AUTH_SCOPES_CLAIM=permissions
```

| Issuer | Usual `AUTH_ROLES_CLAIM` |
|---|---|
| Keycloak, realm roles | the default |
| Keycloak, client roles | `resource_access.<client>.roles` |
| Entra ID, app roles | the default |
| Entra ID, groups | `groups` (identifiers, not names) |
| Auth0 | the namespaced claim added by your Action, such as `https://shop.example.com/roles` |
| Amazon Cognito | `cognito:groups` |

- The list replaces the default. Add the default names to it to keep them.
- A `.` goes into a nested object. A claim whose own name has dots is found too.
- The value is an array of strings, or one string separated by spaces. Roles given
  as the keys of an object are not read.
- With several issuers, set it for each: `AUTH_PARTNERS_ROLES_CLAIM`.
- Only list claims that the issuer controls, never one that users can edit.

The code does not change: `.Role("admin")` checks the values found there, and the
handler reads them in `ctx.Roles` and `ctx.Scopes`.

**Another user identifier.** `ctx.Subject` is the `sub` claim. When the issuer
identifies users by another claim, name it:

```sh
AUTH_SUBJECT_CLAIM=oid
```

A token without that claim gets 401, so that users without an identifier are never
taken for one another. Choose a claim that never changes and is never reused, not
an email. Services that call each other need the same setting, because each one
reads the token for itself. Changing it later changes the identifier of every
user, including the ones already saved in your data.

To read any other claim, see [`Ctx`](calls.md).

**Development without tokens**: `AUTH=off`. Every route is open and the service
logs a warning.

Rules that depend on data, such as "only the owner sees this order", belong in
the business code. Compare both `ctx.Issuer` and `ctx.Subject`, because a
subject is only unique within its issuer.

**Without tokens in the browser.** A web application should not hold tokens: give it a cookie and check it with
[Service.Authenticate](#serviceauthenticate).

## Testing with tokens

To try a protected route you need an issuer. This small program is one, for tests only: it gives
anyone the token they ask for. The examples of this chapter use it.

```p21
// issuer.p21
use p21.bytes
use p21.crypto
use p21.encoding
use p21.io
use p21.json
use p21.jwt
use p21.os
use p21.server
use p21.str
use p21.time

port := os.Getenv("PORT")
address := "http://localhost:" + port
private_key := crypto.ParsePrivateKey(io.ReadFile("key.pem"))

func public_key() : json.Value {
    lines := io.ReadLines("public.pem")
    der := encoding.FromBase64(lines[1] + lines[2])
    x := len(der) - 64
    k := json.Parse('{"kty": "EC", "crv": "P-256"}')
    k.Set("x", json.Str(encoding.Base64URL(bytes.Slice(der, x, x + 32))))
    k.Set("y", json.Str(encoding.Base64URL(bytes.Slice(der, x + 32, x + 64))))
    return k
}

srv := server.New()
srv.Get("/.well-known/openid-configuration", func(c: *server.Ctx) {
    v := json.Object()
    v.Set("issuer", json.Str(address))
    v.Set("jwks_uri", json.Str(address + "/keys"))
    c.JSON(200, v)
})
srv.Get("/keys", func(c: *server.Ctx) {
    keys := json.Array()
    keys.Push(public_key())
    v := json.Object()
    v.Set("keys", keys)
    c.JSON(200, v)
})
srv.Get("/token", func(c: *server.Ctx) {
    claims := json.Object()
    for (name, value in c.Query) { claims.Set(name, json.Str(value)) }
    claims.Set("iss", json.Str(address))
    claims.Set("aud", json.Str("shop"))
    claims.Set("exp", json.Int(time.NowMs() / 1000 + 3600))
    c.Text(200, jwt.SignKey(claims, "ES256", private_key))
})
srv.Listen("127.0.0.1", str.ToInt(port))
srv.Run()
```

It needs a key, created once:

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
```

Each parameter of `/token` becomes a claim: `/token?sub=brigitte&scope=orders:write`.

## Route

A registered route, returned by `Get`, `Post` and the others. The rules return
the route again, so they can be chained.

- `Method` — the HTTP method.
- `Path` — the path as registered.

### Example: Writing the list of routes

Keep the value to use it later, or to add rules one at a time.

```p21
use p21@npinto21-dev/micro@v0

func hello(r: *micro.Request) { r.Text(200, "hello") }

func main() {
    s := micro.New("hello")
    s.Anonymous()
    routes := [s.Get("/hello", hello), s.Post("/hello", hello)]
    s.Get("/help", func(r: *micro.Request) {
        text := ""
        for (route in routes) { text += $"%route.Method %route.Path\n" }
        r.Text(200, text)
    })
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s localhost:8080/help
```

```output
GET /hello
POST /hello
```

## Route.Anonymous

Opens the route to callers without a token, even when the service has rules.
Combining it with another rule on the same route stops the service at start-up.

### Example: A public page in a protected service

The catalogue is open. The orders need a token, and without one the answer is 401.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("shop")
    s.Get("/catalog", func(r: *micro.Request) { r.Text(200, "pen, ink") }).Anonymous()
    s.Get("/orders", func(r: *micro.Request) { r.Text(200, "the orders of " + r.Ctx.Subject) })
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/catalog
curl -s -w '%{http_code}\n' -o /dev/null localhost:8080/orders
TOKEN=$(curl -s 'localhost:8081/token?sub=brigitte')
curl -s -w ' %{http_code}\n' -H "authorization: Bearer $TOKEN" localhost:8080/orders
```

```output
pen, ink 200
401
the orders of brigitte 200
```

## Route.Scope

Requires a scope. Repeat it to require several.

- `name` — the scope.

### Example: Reading is not writing

The first token can only read, so creating an order gives 403.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Get("/orders", func(r: *micro.Request) { r.Text(200, "the orders") }).Scope("orders:read")
    s.Post("/orders", func(r: *micro.Request) { r.Text(201, "created") }).Scope("orders:write")
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
READER=$(curl -s 'localhost:8081/token?sub=nuno&scope=orders:read')
WRITER=$(curl -s 'localhost:8081/token?sub=brigitte&scope=orders:read+orders:write')
curl -s -w ' %{http_code}\n' -H "authorization: Bearer $READER" localhost:8080/orders
curl -s -w '%{http_code}\n' -o /dev/null -X POST -H "authorization: Bearer $READER" localhost:8080/orders
curl -s -w ' %{http_code}\n' -X POST -H "authorization: Bearer $WRITER" localhost:8080/orders
```

```output
the orders 200
403
created 201
```

## Route.Role

Requires a role. Repeat it to accept any one of several.

- `name` — the role.

### Example: Two roles that can do the same

An administrator or a manager can remove an order; a clerk cannot.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Delete("/orders/:id", func(r: *micro.Request) { r.NoContent() }).Role("admin").Role("manager")
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
for role in admin manager clerk; do
    TOKEN=$(curl -s "localhost:8081/token?sub=nuno&roles=$role")
    curl -s -w "$role %{http_code}\n" -o /dev/null -X DELETE -H "authorization: Bearer $TOKEN" localhost:8080/orders/1
done
```

```output
admin 204
manager 204
clerk 403
```

## Route.Issuer

Accepts only tokens from one configured issuer. Repeat it to accept several.

- `name` — the name used in `AUTH_ISSUERS`, or `default` with a single issuer.

### Example: Only the staff can remove

Both tokens say `admin`, but one of them comes from the partners.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Delete("/orders/:id", func(r: *micro.Request) { r.NoContent() }).Role("admin").Issuer("staff")
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
PORT=8082 p21c run issuer.p21 &
export AUTH_ISSUERS=staff,partners AUTH_STAFF_AUDIENCE=shop AUTH_PARTNERS_AUDIENCE=shop
export AUTH_STAFF_ISSUER=http://localhost:8081 AUTH_PARTNERS_ISSUER=http://localhost:8082
p21c run main.p21 &
STAFF=$(curl -s 'localhost:8081/token?sub=nuno&roles=admin')
PARTNER=$(curl -s 'localhost:8082/token?sub=paulo&roles=admin')
curl -s -w '%{http_code}\n' -o /dev/null -X DELETE -H "authorization: Bearer $STAFF" localhost:8080/orders/1
curl -s -w '%{http_code}\n' -o /dev/null -X DELETE -H "authorization: Bearer $PARTNER" localhost:8080/orders/1
```

```output
204
403
```

## Service.Scope, Service.Role, Service.Issuer

The same rules, for every route that is not anonymous.

- `name` — the scope, role or issuer.

### Example: A rule for the whole service, and one more

Reading needs `orders`. Creating needs `orders` and also `orders:write`.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Scope("orders")
    s.Get("/orders", func(r: *micro.Request) { r.Text(200, "the orders") })
    s.Post("/orders", func(r: *micro.Request) { r.Text(201, "created") }).Scope("orders:write")
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
ONE=$(curl -s 'localhost:8081/token?sub=nuno&scope=orders')
BOTH=$(curl -s 'localhost:8081/token?sub=nuno&scope=orders+orders:write')
curl -s -w ' %{http_code}\n' -H "authorization: Bearer $ONE" localhost:8080/orders
curl -s -w '%{http_code}\n' -o /dev/null -X POST -H "authorization: Bearer $ONE" localhost:8080/orders
curl -s -w ' %{http_code}\n' -X POST -H "authorization: Bearer $BOTH" localhost:8080/orders
```

```output
the orders 200
403
created 201
```

## Service.Anonymous

Opens the whole service, except the routes that have a rule of their own.

### Example: A public service with one closed door

The rule of the route is stronger than the one of the service.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens).

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("catalog")
    s.Anonymous()
    s.Get("/products", func(r: *micro.Request) { r.Text(200, "pen, ink") })
    s.Post("/products", func(r: *micro.Request) { r.Text(201, "created") }).Role("admin")
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/products
curl -s -w '%{http_code}\n' -o /dev/null -X POST localhost:8080/products
```

```output
pen, ink 200
401
```

## Service.Authenticate

Uses your function to know who is calling, instead of a bearer token. It serves for sessions in a cookie and for API keys.

- `f` — reads the request and fills in `Ctx.Subject`. It can also fill in `Ctx.Issuer`, `Ctx.Roles` and `Ctx.Scopes`, which the
  rules of the routes then use. To refuse, give an error of kind `unauthorized`.

It runs for every route that is not anonymous. If it ends without a `Ctx.Subject`, the answer is 401. `AUTH=off` is refused at
start-up, so no setting can open the service.

### Example: A session in a cookie

Signing in checks a token once and gives a cookie. From then on, the cookie is enough.
`issuer.p21` is in [Testing with tokens](#testing-with-tokens). A real service keeps the sessions in a database.

```p21
use p21.crypto
use p21.encoding
use p21.server
use p21@npinto21-dev/micro@v0

sessions : map[string]string = {}

func main() {
    s := micro.New("notes")
    s.Authenticate(func(r: *micro.Request) { r.Ctx.Subject = sessions[r.HTTP.Cookie("session")] })
    s.Post("/session", func(r: *micro.Request) {
        claims, err := s.VerifyToken(r.Header("x-id-token"))
        if (err != null) { error(err) }
        id := encoding.Hex(crypto.RandomBytes(32))
        sessions[id] = claims.Get("sub").Str()
        r.HTTP.SetCookie(server.Cookie{ Name: "session", Value: id, HttpOnly: true })
        r.NoContent()
    }).Anonymous()
    s.Get("/notes", func(r: *micro.Request) { r.Text(200, "the notes of " + r.Ctx.Subject) })
    s.Run()
}
```

```sh
openssl genpkey -quiet -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out key.pem
openssl pkey -in key.pem -pubout -out public.pem
PORT=8081 p21c run issuer.p21 &
AUTH_ISSUER=http://localhost:8081 AUTH_AUDIENCE=shop p21c run main.p21 &
TOKEN=$(curl -s 'localhost:8081/token?sub=brigitte')
curl -s -w '%{http_code}\n' -o /dev/null localhost:8080/notes
curl -s -w '%{http_code}\n' -o /dev/null -X POST -H "x-id-token: forged" localhost:8080/session
curl -s -w '%{http_code}\n' -c cookies -X POST -H "x-id-token: $TOKEN" localhost:8080/session
curl -s -w ' %{http_code}\n' -b cookies localhost:8080/notes
```

```output
401
401
204
the notes of brigitte 200
```

## Service.VerifyToken

Checks a token from one of the configured issuers, as the routes do: signature, issuer, audience and dates. Gives its claims, or
an error of kind `unauthorized`. It is for a token that does not come in the `authorization` header, such as the ID token of a
sign-in. The `nonce` of a sign-in is for you to compare.

- `token` — the token.
