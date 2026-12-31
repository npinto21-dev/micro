---
title: Running in production
order: 11
---
**Health.** `/livez` answers 200 while the process responds. `/readyz` answers 200
when the service can receive traffic, and 503 when a check fails or the service is
stopping. Neither needs a token or appears in the telemetry.

**Shutdown.** After SIGTERM:

1. `/readyz` becomes 503.
2. The service keeps serving for `DRAIN_MS`, while the load balancer notices.
3. Messages and jobs in progress finish, and the broker is closed.
4. Requests in progress finish and the remaining telemetry is sent.

Give the platform more time than `DRAIN_MS` plus `REQUEST_TIMEOUT_MS` before it
kills the process.

**Limits.** `MAX_BODY` answers 413, `MAX_INFLIGHT` 503, `RATE_LIMIT` 429 and
`REQUEST_TIMEOUT_MS` 504. A deadline interrupts a handler that is waiting on the
network, a database or a timer; it cannot interrupt a loop that only computes.

`RATE_LIMIT` counts by client address, with bursts of up to two seconds. Behind a
proxy set `TRUST_PROXY=true`, or every request counts as the proxy. Never set it
without a proxy, because callers could then invent their address.

`MAX_INFLIGHT` and `RATE_LIMIT` apply to each process, not to all replicas.

**TLS.** `TLS_CERT` and `TLS_KEY` serve HTTPS. Adding `TLS_CLIENT_CA` requires a
client certificate (mTLS), and the service also presents its own when it calls
others. `TLS_CA` is the authority trusted in those calls.

**Response headers.** Every answer has `x-content-type-options`, `cache-control:
no-store` and a restrictive `content-security-policy`. A handler can replace the
last two.

## Service.Ready

Adds a check to `/readyz`. Check what this replica needs to serve requests, such as
its database. Do not check other services: one failure would take every replica
out.

- `check` — returns true when ready. An error counts as not ready.

### Example: Not ready until there is a place to write

This service needs the folder `data`. Until it exists, `/readyz` answers 503 and the load balancer
sends the requests to another replica. There is no need to restart it.

```p21
use p21.io
use p21@npinto21-dev/micro@v0

func can_write() : bool { return io.Exists("data") }

func main() {
    s := micro.New("orders")
    s.Ready(can_write)
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '%{http_code}\n' localhost:8080/readyz
mkdir data
curl -s -w '%{http_code}\n' localhost:8080/readyz
```

```output
not ready
503
ok
200
```

### Example: Not ready without the database

The query is the simplest one there is. An error counts as not ready, but catch it here to be able to log it.
To see the 503, stop PostgreSQL while the service runs.

```p21
use p21.json
use p21@npinto21-dev/micro@v0
use p21@npinto21-dev/pg@v0

func main() {
    s := micro.New("orders")
    pool := pg.NewPool("postgres://postgres:secret@127.0.0.1:5432/postgres", 10)
    s.Ready(func() : bool {
        _, err := pool.Query("SELECT 1", [])
        if (err != null) { s.Warn("no database: " + err.message, json.Null()) }
        return err == null
    })
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '%{http_code}\n' localhost:8080/readyz
```

```output
ok
200
```
