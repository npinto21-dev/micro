---
title: Messages
order: 7
---
A service publishes and receives messages through a broker. The framework knows
no broker in particular: it accepts any value with the `Broker` methods, and the
`nats` package has them.

Messages are CloudEvents with a JSON body, and carry the trace of whoever created
them.

**Delivery is at least once.** The same message can arrive twice. Save `m.Id` in
the same transaction as the change, and skip a message already saved.

**Failures.** When the handler raises `invalid`, `badrequest`, `json` or
`notfound`, repeating will not help and the message goes to `dlq.<subject>`. Other
errors, panics and timeouts are delivered again, up to `MAX_DELIVER` times, and
then go there too. Nothing reads the `dlq` for you.

**Never losing a message.** Publishing after a commit loses the message if the
process dies in between. Save the event in a table, in the transaction that
changes the data, and let a job publish it (transactional outbox):

1. In the transaction: insert the row, and insert `ctx.Event(...)` as JSON.
2. In a job with [`Service.Every`](jobs.md): read the pending events, `Publish` each one, delete it.

Publishing the same event again is safe while the broker still remembers its
identifier (2 minutes for streams created by the `nats` package).

Messages need `WORKERS=1`. Add replicas for more capacity.

## Service.Broker

Sets the broker, which is closed when the service stops. A broker that is down
does not affect `/readyz`: requests can still be served.

- `b` — a connected broker.

### Example: A broker for tests, without a server

It delivers each message at once, inside the program. In production, give `Broker` the connection
of the `nats` package.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

type Local {
    handlers: map[string]func(string, map[string]string, u8[], int) : int
}

func (b: *Local) Publish(subject: string, id: string, headers: map[string]string, data: u8[]) {
    if (b.handlers.has(subject)) { b.handlers[subject](subject, headers, data, 1) }
}

func (b: *Local) Subscribe(subject: string, group: string, wait: int, deliveries: int, workers: int,
                           h: func(string, map[string]string, u8[], int) : int) {
    b.handlers[subject] = h
}

func (b: *Local) Close() { }

func main() {
    s := micro.New("orders")
    s.Broker(new(Local))
    s.On("orders.created", 1, func(m: *micro.Message) { @"received %1", json.Stringify(m.Data) })
    s.Post("/orders", func(r: *micro.Request) {
        _, err := r.Ctx.Publish(r.Ctx.Event("orders.created", json.Str("pen")))
        if (err != null) { error(err) }
        r.Text(201, "created")
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 > service.log 2>&1 &
curl -s -w '\n' -X POST localhost:8080/orders
sleep 0.5
grep received service.log
```

```output
created
received "pen"
```

## Service.On

Receives the messages of a subject. The replicas of a service share them.

- `subject` — the subject, such as `payments.received`.
- `workers` — how many messages to handle at the same time.
- `h` — the handler. It has the same deadline as a request, `REQUEST_TIMEOUT_MS`.

### Example: From one subject to another

Each payment received makes the order go to the next step. Start the broker with `nats-server -js`.

```p21
use p21.json
use p21@npinto21-dev/micro@v0
use p21@npinto21-dev/nats@v0

func main() {
    s := micro.New("orders")
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("ORDERS", ["orders.>"])
    bus.Stream("PAYMENTS", ["payments.>"])
    s.Broker(bus)
    s.On("payments.received", 8, func(m: *micro.Message) {
        @"payment received: %1", json.Stringify(m.Data)
        _, err := m.Ctx.Publish(m.Ctx.Event("orders.paid", m.Data))
        if (err != null) { error(err) }
    })
    s.On("orders.paid", 8, func(m: *micro.Message) { @"now send it: %1", json.Stringify(m.Data) })
    s.Post("/payments", func(r: *micro.Request) {
        _, err := r.Ctx.Publish(r.Ctx.Event("payments.received", json.Str("order 7")))
        if (err != null) { error(err) }
        r.NoContent()
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 > service.log 2>&1 &
curl -s -X POST localhost:8080/payments
sleep 1
grep -E '^(payment|now)' service.log
```

```output
payment received: "order 7"
now send it: "order 7"
```

## Message

A received message.

- `Ctx` — the context, in the trace of the publisher and without a user.
- `Subject` — the subject it arrived on.
- `Id` — the identifier given by the publisher, the same in every delivery.
- `Data` — the JSON body.
- `Attempt` — 1 on the first delivery.

### Example: Giving up on a message that cannot be read

The kind `invalid` says that repeating will not help. The message goes to `dlq.orders.created`.

```p21
use p21.json
use p21@npinto21-dev/micro@v0
use p21@npinto21-dev/nats@v0

func created(m: *micro.Message) {
    if (m.Data.Get("product").Str() == "") {
        @"%m.Subject, delivery %m.Attempt: no product"
        error("the order has no product", "invalid")
    }
    @"%m.Subject, delivery %m.Attempt: %1", m.Data.Get("product").Str()
}

func main() {
    s := micro.New("stock")
    bus := nats.Connect("nats://127.0.0.1:4222")
    bus.Stream("ORDERS", ["orders.>"])
    s.Broker(bus)
    s.On("orders.created", 1, created)
    s.Post("/try", func(r: *micro.Request) {
        for (body in ['{"product": "pen"}', '{}']) {
            _, err := r.Ctx.Publish(r.Ctx.Event("orders.created", json.Parse(body)))
            if (err != null) { error(err) }
        }
        r.NoContent()
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 > service.log 2>&1 &
curl -s -X POST localhost:8080/try
sleep 1
grep '^orders' service.log
```

```output
orders.created, delivery 1: pen
orders.created, delivery 1: no product
```

## Event

A message ready to publish. Convert it with `toObject` and `fromObject` to keep it
in a table.

- `Id` — a random identifier, used to discard repetitions.
- `Subject` — the destination.
- `Headers` — the CloudEvents attributes and the trace.
- `Data` — the JSON body, as text.

### Example: Keeping an event to send later

The event goes into the table as text, in the same transaction as the order. A job reads it back and
publishes it.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    e := s.Ctx().Event("orders.created", json.Str("pen"))
    saved := json.Stringify(e.toObject())

    again := fromObject(micro.Event, json.Parse(saved))
    @"%again.Subject %again.Data"
    @again.Id == e.Id
}
```

```sh
p21c run main.p21
```

```output
orders.created "pen"
true
```

## Ctx.Event

Creates an event in the current trace, without sending it.

- `subject` — the destination.
- `data` — the JSON body.

### Example: What goes with a message

The event has an identifier of its own and the trace of who created it.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    e := s.Ctx().Event("orders.created", json.Str("pen"))
    @"%e.Subject %e.Data"
    for (name in ["ce-type", "ce-source"]) { @"%name: %1", e.Headers[name] }
    @len(e.Id) > 0
}
```

```sh
p21c run main.p21
```

```output
orders.created "pen"
ce-type: orders.created
ce-source: /orders
true
```

## Service.Publish, Ctx.Publish

Send an event. They return without an error only after the broker confirms it, and
raise `unavailable` when it does not.

- `e` — the event.

### Example: Saying when the broker is not there

Without a broker, or when it does not confirm, the error is `unavailable` and the answer 503.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

type Broken { }

func (b: *Broken) Publish(subject: string, id: string, headers: map[string]string, data: u8[]) {
    error("the broker does not answer", "nats")
}

func (b: *Broken) Subscribe(subject: string, group: string, wait: int, deliveries: int, workers: int,
                            h: func(string, map[string]string, u8[], int) : int) { }

func (b: *Broken) Close() { }

func main() {
    s := micro.New("orders")
    s.Broker(new(Broken))
    s.Post("/orders", func(r: *micro.Request) {
        _, err := r.Ctx.Publish(r.Ctx.Event("orders.created", json.Str("pen")))
        if (err != null) { error(err) }
        r.Text(201, "created")
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '%{http_code}\n' -o /dev/null -X POST localhost:8080/orders
```

```output
503
```

## Broker

What the framework needs from a broker. Implement it to use one other than NATS.

- `Publish` — receives the subject, identifier, headers and body. It must return only after the broker has stored the message, and discard a repeated identifier.
- `Subscribe` — receives the subject, the group name, the acknowledgement deadline in milliseconds, the maximum number of deliveries, the number of workers and a handler. The handler returns 0 when the message was handled, 1 to deliver it again and 2 to give up on it.
- `Close` — stops receiving, waits for the messages in progress and disconnects.
