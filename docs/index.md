---
title: Getting started
order: 1
---
`micro` is a microservice framework for Pinto21. You write the handlers. Each
route already comes with authentication, a deadline, load limits, standard
error responses, traces, metrics and logs.

Add the import, then run `p21c mod tidy .` to download the package and pin its
version in `p21.lock`. `OWNER` is the GitHub account that hosts it.

```p21
use p21.json
use p21@OWNER/micro@v0

func main() {
    s := micro.New("hello")
    s.Get("/hello/:name", func(r: *micro.Request) {
        r.JSON(200, json.Str("hello " + r.Param("name")))
    }).Anonymous()
    s.Run()
}
```

```sh
p21c mod tidy .
OTEL_SDK_DISABLED=true p21c run main.p21
curl localhost:8080/hello/ana
```

`OTEL_SDK_DISABLED=true` is for a machine without an OpenTelemetry Collector.
Without `.Anonymous()` the route needs a valid token: see
[Access control](access.md).

## New

Creates a service. It loads `.env` when the file exists and reads every
[setting](settings.md). An invalid setting stops the program here, with an
error of kind `config`, instead of failing on the first request.

- `name` — the service name in traces, metrics, logs and message groups. `OTEL_SERVICE_NAME` replaces it.

```p21
orders := micro.New("orders")
orders.Get("/orders/:id", find)
orders.Run()
```

## Service

The running service. Register routes, message handlers and jobs on it, then
call `Run`.

- `Name` — the service name.
- `App` — the `p21.web` application underneath, for what the framework does not cover, such as static files or an extra middleware. Routes added directly to `App` have no authentication, deadline or load limit.

## Service.Run

Listens and serves until SIGTERM or SIGINT, then stops without dropping
requests. See [Running in production](operations.md) for the sequence. It fails
with an error of kind `config` when the access rules contradict each other, or
when a route needs a token and no issuer is configured.
