# Changelog

## 0.8

- 0.8.0:
  - `Service.Authenticate` lets the service say who is calling, for example with a session in a cookie.
  - `Service.VerifyToken` checks a token that does not come in the `authorization` header.
  - Errors of kind `busy`, from `sqlite` 0.2, give 503.
  - A service with a job of `Service.Every` stops at once; it waited until the next run of the job.
  - With `TRUST_PROXY=true`, a request without `X-Forwarded-For` gave 500.

## 0.7

- `Route.Audit` records who did what in a route, with refusals and failures.
  `Request.Audit` adds details to the record.
- 0.7.1: `p21.mod` says that the package needs Pinto21 1.1 or newer.
- 0.7.2: every example in the documentation is complete, with its commands and result. The code is the same.

## 0.6

- `Service.App` is now `Service.Server`, the HTTP server itself: `s.App.Static(...)` becomes
  `s.Server.Static(...)`. The framework no longer uses `p21.web`.

## 0.5

- `AUTH_ROLES_CLAIM` and `AUTH_SCOPES_CLAIM` name the claims with the roles and
  scopes, for each issuer. The defaults are the names used until now.
- `AUTH_SUBJECT_CLAIM` names the claim with the user identifier in `Ctx.Subject`.
- `Ctx.Roles` and `Ctx.Scopes`.
- 0.5.1: works with Pinto21 1.0.1, where a package owns its variables.
- 0.5.2: the telemetry reports the right version of the framework.
- 0.5.3: the documentation uses the external package `pg`; no change in the code.

## 0.4

- Documentation of the whole module in `docs/`, checked against the code.
- Internal constants are no longer public.
- 0.4.1: the documentation shows the real import path.

## 0.3

- First version as a separate package.
