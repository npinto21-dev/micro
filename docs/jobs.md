---
title: Periodic jobs
order: 8
---
A job runs inside the service at a fixed interval, until the service stops.

## Service.Every

Registers a job. It waits the interval, runs, and waits again, so it never
overlaps with itself in one process. A failure is logged, once per distinct
message, and the job continues.

- `ms` — the interval in milliseconds.
- `name` — the name shown in the logs.
- `f` — the job. It has the same deadline as a request.

Every replica runs the job. Make it safe to run in several at once, for example
with `FOR UPDATE SKIP LOCKED` in PostgreSQL. Jobs need `WORKERS=1` and are not
traced.

```p21
s.Every(60000, "cleanup", func(ctx: micro.Ctx) {
    ctx.Info("cleaning up", json.Null())
})
```

## Service.Ctx

Returns a context outside any request, message or job, with a new trace. Use it at
start-up and in tests.

```p21
v, err := s.Ctx().Call("customers", "GET", "/customers/1", json.Null())
if (err != null) { error(err) }
@json.Stringify(v)
```
