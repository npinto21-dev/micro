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
Scopes are read from `scope` and `scp`, roles from `roles` and
`realm_access.roles`. Signing keys are discovered, cached and refreshed.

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

**Development without tokens**: `AUTH=off`. Every route is open and the service
logs a warning.

Rules that depend on data, such as "only the owner sees this order", belong in
the business code. Compare both `ctx.Issuer` and `ctx.Subject`, because a
subject is only unique within its issuer.

## Route

A registered route, returned by `Get`, `Post` and the others. The rules return
the route again, so they can be chained.

- `Method` — the HTTP method.
- `Path` — the path as registered.

## Route.Anonymous

Opens the route to callers without a token, even when the service has rules.
Combining it with another rule on the same route stops the service at start-up.

```p21
s.Get("/catalog", find).Anonymous()
```

## Route.Scope

Requires a scope. Repeat it to require several.

- `name` — the scope.

## Route.Role

Requires a role. Repeat it to accept any one of several.

- `name` — the role.

## Route.Issuer

Accepts only tokens from one configured issuer. Repeat it to accept several.

- `name` — the name used in `AUTH_ISSUERS`, or `default` with a single issuer.

```p21
s.Delete("/orders/:id", remove).Role("admin").Issuer("staff")
```

## Service.Scope, Service.Role, Service.Issuer

The same rules, for every route that is not anonymous.

- `name` — the scope, role or issuer.

```p21
s.Scope("orders")
s.Get("/orders/:id", find)
s.Post("/orders", create).Scope("orders:write")
```

Here the first route needs `orders`; the second needs `orders` and
`orders:write`.

## Service.Anonymous

Opens the whole service, except the routes that have a rule of their own.
