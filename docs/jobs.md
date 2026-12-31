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

### Example: Counting every fifth of a second

In a real service the interval is longer, such as 60000 for one minute.

```p21
use p21@npinto21-dev/micro@v0

runs := 0

func main() {
    s := micro.New("cleaner")
    s.Every(200, "cleanup", func(ctx: micro.Ctx) {
        runs++
        if (runs <= 3) { @"cleaning, time number %runs" }
    })
    s.Run()
}
```

```sh
p21c run main.p21 > service.log 2>&1 &
sleep 1.5
grep cleaning service.log
```

```output
cleaning, time number 1
cleaning, time number 2
cleaning, time number 3
```

## Service.Ctx

Returns a context outside any request, message or job, with a new trace. Use it at
start-up and in tests.

### Example: Reading something before starting

The service only starts if the other one answers.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New(micro.Env("NAME", "orders"))
    s.Anonymous()
    s.Get("/currency", func(r: *micro.Request) { r.JSON(200, json.Str("EUR")) })
    if (s.Name == "orders") {
        v, err := s.Ctx().Call("settings", "GET", "/currency", json.Null())
        if (err != null) { error(err) }
        currency := v.Str()
        s.Get("/price", func(r: *micro.Request) { r.Text(200, "3 " + currency) })
    }
    s.Run()
}
```

```sh
NAME=settings PORT=8081 p21c run main.p21 &
SETTINGS_URL=http://localhost:8081 p21c run main.p21 &
curl -s -w '\n' localhost:8080/price
```

```output
3 EUR
```
