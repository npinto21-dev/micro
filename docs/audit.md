---
title: Audit
order: 4
---
An audit answers who did what, when, and with what result. Name the action on the
route, and every call is recorded, also the refused and the failed ones.

```p21
s.Delete("/orders/:id", remove).Role("admin").Audit("order.delete")
```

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

## Request.Audit

Adds a detail to the record of the current request, such as the identifier of what was
created. It has no effect in a route without `Route.Audit`, and does not replace the fields above.

- `name` — the name of the field.
- `value` — the value. Never secrets, and personal data only when the audit requires it.

```p21
r.Audit("order.id", json.Int(id))
```
