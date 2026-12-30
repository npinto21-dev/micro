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
