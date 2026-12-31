---
title: Settings
order: 12
---
Every setting is an environment variable. A `.env` file in the working directory is
read when the service starts.

**Server**

| Setting | Default | Meaning |
|---|---|---|
| `HOST` | `0.0.0.0` | address to listen on |
| `PORT` | `8080` | port |
| `WORKERS` | `1` | processes; memory state and limits are per process |
| `MAX_BODY` | `1048576` | largest request body, in bytes |
| `MAX_INFLIGHT` | `1000` | requests in progress before answering 503 |
| `RATE_LIMIT` | `0` | requests per second per client address; 0 is no limit |
| `TRUST_PROXY` | `false` | read the client address from `X-Forwarded-For` |
| `REQUEST_TIMEOUT_MS` | `15000` | deadline of a request, message or job |
| `IDLE_TIMEOUT_MS` | `60000` | idle connection lifetime |
| `DRAIN_MS` | `5000` | how long to keep serving after SIGTERM |
| `TLS_CERT` | | certificate file; enables HTTPS |
| `TLS_KEY` | | private key file |
| `TLS_CLIENT_CA` | | authority of the client certificates; enables mTLS |

**Access**

| Setting | Default | Meaning |
|---|---|---|
| `AUTH` | `on` | `off` opens every route, for development only |
| `AUTH_ISSUER` | | issuer address, exactly as in the token |
| `AUTH_AUDIENCE` | | accepted audiences, separated by commas |
| `AUTH_JWKS_URL` | discovered | address of the signing keys |
| `AUTH_ROLES_CLAIM` | `roles,realm_access.roles` | claims with the roles, separated by commas |
| `AUTH_SCOPES_CLAIM` | `scope,scp` | claims with the scopes, separated by commas |
| `AUTH_SUBJECT_CLAIM` | `sub` | claim with the user identifier |
| `AUTH_ISSUERS` | | names of several issuers; replaces the six above |
| `AUTH_<NAME>_ISSUER` | | the same, for one of the named issuers |
| `AUTH_<NAME>_AUDIENCE` | | the same, for one of the named issuers |
| `AUTH_<NAME>_JWKS_URL` | discovered | the same, for one of the named issuers |
| `AUTH_<NAME>_ROLES_CLAIM` | `roles,realm_access.roles` | the same, for one of the named issuers |
| `AUTH_<NAME>_SCOPES_CLAIM` | `scope,scp` | the same, for one of the named issuers |
| `AUTH_<NAME>_SUBJECT_CLAIM` | `sub` | the same, for one of the named issuers |

**Calls and messages**

| Setting | Default | Meaning |
|---|---|---|
| `<SERVICE>_URL` | `http://<service>:8080` | address of another service |
| `CALL_TIMEOUT_MS` | `3000` | deadline of each wait in a call |
| `TLS_CA` | system | authority trusted when calling services |
| `AUTH_CLIENT_ID` | | identity of the service for calls without a user |
| `AUTH_CLIENT_SECRET` | | its secret |
| `AUTH_CLIENT_SCOPE` | | scopes to request |
| `AUTH_CLIENT_ISSUER` | `default` | which of `AUTH_ISSUERS` gives the token |
| `MAX_DELIVER` | `5` | deliveries of a message before it goes to the `dlq` |

**Telemetry**

| Setting | Default | Meaning |
|---|---|---|
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARN` or `ERROR` |
| `ACCESS_LOG` | `true` | one log line per request |
| `SERVICE_VERSION` | | version shown in the telemetry |
| `OTEL_SERVICE_NAME` | name in `New` | service name |
| `OTEL_SDK_DISABLED` | `false` | send nothing; console logs stay on |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` | collector address |
| `OTEL_EXPORTER_OTLP_HEADERS` | | extra headers, `name=value` separated by commas |
| `OTEL_EXPORTER_OTLP_TIMEOUT` | `10000` | deadline of each wait when sending, in milliseconds |
| `OTEL_TRACES_EXPORTER` | `otlp` | `otlp` or `none` |
| `OTEL_METRICS_EXPORTER` | `otlp` | `otlp` or `none` |
| `OTEL_LOGS_EXPORTER` | `otlp,console` | `otlp`, `console`, both or `none` |
| `OTEL_METRIC_EXPORT_INTERVAL` | `60000` | milliseconds between metric exports |
| `OTEL_TRACES_SAMPLER` | `parentbased_always_on` | any standard sampler name |
| `OTEL_TRACES_SAMPLER_ARG` | `1.0` | share of traces kept by the ratio samplers |
| `OTEL_RESOURCE_ATTRIBUTES` | | extra attributes, `name=value` separated by commas |

Read the settings of your own service with the same functions, so that a wrong
value stops it at start-up.

## Env

Returns a variable, or the default when it is empty or missing.

- `name` — the variable.
- `default` — the value to use instead.

### Example: A setting with a usual value

The value comes from the environment, or from the file `.env`. The environment wins.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    @"%s.Name in %1", micro.Env("REGION", "eu-west")
}
```

```sh
p21c run main.p21
echo "REGION=eu-north" > .env
p21c run main.p21
REGION=us-east p21c run main.p21
```

```output
orders in eu-west
orders in eu-north
orders in us-east
```

## EnvInt

Returns a whole number. Text or a negative number is an error of kind `config`.

- `name` — the variable.
- `default` — the value to use instead.

### Example: A limit that must be a number

A wrong value stops the program at the start, and not in the middle of the night.

```p21
use p21.os
use p21@npinto21-dev/micro@v0

func main() {
    limit, err := micro.EnvInt("MAX_ORDERS", 100)
    if (err != null) {
        @err.message
        os.Exit(1)
    }
    @"at most %limit orders"
}
```

```sh
p21c run main.p21
MAX_ORDERS=20 p21c run main.p21
MAX_ORDERS=many p21c run main.p21
```

```output
at most 100 orders
at most 20 orders
MAX_ORDERS must be a positive number (got "many")
```

## EnvBool

Returns a boolean. It accepts `true`, `1`, `on`, `false`, `0` and `off`, in any
case; anything else is an error of kind `config`.

- `name` — the variable.
- `default` — the value to use instead.

### Example: Turning something on

`on`, `true` and `1` mean the same.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    if (micro.EnvBool("SEND_EMAILS", false)) { @"sending emails" } else { @"no emails" }
}
```

```sh
p21c run main.p21
SEND_EMAILS=on p21c run main.p21
```

```output
no emails
sending emails
```

## EnvRequired

Returns a variable that must exist. When it is missing, an error of kind `config`
names it.

- `name` — the variable.

### Example: Refusing to start without a setting

The message says which one is missing.

```p21
use p21.os
use p21@npinto21-dev/micro@v0

func main() {
    url, err := micro.EnvRequired("DATABASE_URL")
    if (err != null) {
        @"%err.kind: %err.message"
        os.Exit(1)
    }
    @"using %url"
}
```

```sh
p21c run main.p21
DATABASE_URL=postgres://127.0.0.1/shop p21c run main.p21
```

```output
config: DATABASE_URL is not set
using postgres://127.0.0.1/shop
```
