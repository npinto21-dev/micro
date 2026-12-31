---
title: Getting started
order: 1
---
`micro` is a microservice framework for Pinto21. You write the handlers. Each
route already comes with authentication, a deadline, load limits, standard
error responses, traces, metrics and logs.

Add the import, then run `p21c mod tidy .` to download the package and pin its
version in `p21.lock`.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("hello")
    s.Get("/hello/:name", func(r: *micro.Request) {
        r.JSON(200, json.Str("hello " + r.Param("name")))
    }).Anonymous()
    s.Run()
}
```

```sh
export OTEL_SDK_DISABLED=true
p21c run main.p21 &
curl -s -w '\n' localhost:8080/hello/Brigitte
```

```output
"hello Brigitte"
```

`OTEL_SDK_DISABLED=true` is for a machine without an OpenTelemetry Collector.
Without `.Anonymous()` the route needs a valid token: see
[Access control](access.md).

The examples of this documentation are complete. To try one, save it as `main.p21` in an empty folder and run
`p21c mod tidy .` once, and `export OTEL_SDK_DISABLED=true` in each terminal. Then run the commands below it. A line that ends in `&` leaves the program running: wait for it to start before the next line, and
stop it with `kill %1`.

## New

Creates a service. It loads `.env` when the file exists and reads every
[setting](settings.md). An invalid setting stops the program here, with an
error of kind `config`, instead of failing on the first request.

- `name` — the service name in traces, metrics, logs and message groups. `OTEL_SERVICE_NAME` replaces it.

### Example: Two services in the same computer

The name says who is speaking in the logs. `PORT` chooses the port, so that both can run.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New(micro.Env("NAME", "orders"))
    s.Get("/", func(r: *micro.Request) { r.Text(200, "I am " + s.Name) }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
NAME=customers PORT=8081 p21c run main.p21 &
curl -s -w '\n' localhost:8080/
curl -s -w '\n' localhost:8081/
```

```output
I am orders
I am customers
```

## Service

The running service. Register routes, message handlers and jobs on it, then
call `Run`.

- `Name` — the service name.
- `Server` — the `p21.server` HTTP server underneath, for what the framework does not cover, such as static files or an extra middleware. Routes added directly to `Server` have no authentication, deadline or load limit.

### Example: Serving a folder of files

The routes of `Server` are outside the rules of the framework: anyone can read these files.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("shop")
    s.Server.Static("/public", "public")
    s.Run()
}
```

```sh
mkdir public
echo "open from 9 to 18" > public/hours.txt
p21c run main.p21 &
curl -s localhost:8080/public/hours.txt
```

```output
open from 9 to 18
```

## Service.Run

Listens and serves until SIGTERM or SIGINT, then stops without dropping
requests. See [Running in production](operations.md) for the sequence. It fails
with an error of kind `config` when the access rules contradict each other, or
when a route needs a token and no issuer is configured.

### Example: Stopping without losing a request

The request takes one second. The service is told to stop in the middle, and still answers.

```p21
use p21.async
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("reports")
    s.Get("/report", func(r: *micro.Request) {
        async.Sleep(1000)
        r.Text(200, "the report")
    }).Anonymous()
    s.Run()
}
```

```sh
DRAIN_MS=0 p21c run main.p21 &
SERVICE=$!
curl -s -w ' %{http_code}\n' localhost:8080/report > answer.txt &
sleep 0.3
kill -TERM $SERVICE
sleep 1.5
cat answer.txt
```

```output
the report 200
```
