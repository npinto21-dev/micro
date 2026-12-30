---
title: Messages
order: 7
---
A service publishes and receives messages through a broker. The framework knows
no broker in particular: it accepts any value with the `Broker` methods, and the
`nats` package has them.

Messages are CloudEvents with a JSON body, and carry the trace of whoever created
them.

```p21
use p21.json
use p21@npinto21-dev/micro@v0
use p21@npinto21-dev/nats@v0

func paid(m: *micro.Message) {
    m.Ctx.Info("payment received", m.Data)
}

func main() {
    s := micro.New("orders")
    bus := nats.Connect(micro.EnvRequired("NATS_URL"))
    bus.Stream("ORDERS", ["orders.>"])
    bus.Stream("PAYMENTS", ["payments.>"])
    s.Broker(bus)
    s.On("payments.received", 8, paid)
    s.Run()
}
```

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

## Service.On

Receives the messages of a subject. The replicas of a service share them.

- `subject` — the subject, such as `payments.received`.
- `workers` — how many messages to handle at the same time.
- `h` — the handler. It has the same deadline as a request, `REQUEST_TIMEOUT_MS`.

```p21
s.On("payments.received", 8, received)
```

## Message

A received message.

- `Ctx` — the context, in the trace of the publisher and without a user.
- `Subject` — the subject it arrived on.
- `Id` — the identifier given by the publisher, the same in every delivery.
- `Data` — the JSON body.
- `Attempt` — 1 on the first delivery.

## Event

A message ready to publish. Convert it with `toObject` and `fromObject` to keep it
in a table.

- `Id` — a random identifier, used to discard repetitions.
- `Subject` — the destination.
- `Headers` — the CloudEvents attributes and the trace.
- `Data` — the JSON body, as text.

## Ctx.Event

Creates an event in the current trace, without sending it.

- `subject` — the destination.
- `data` — the JSON body.

```p21
order := Order{ Id: id, Product: "pen" }
e := ctx.Event("orders.created", order.toObject())
_, err := ctx.Publish(e)
if (err != null) { error(err) }
```

## Service.Publish, Ctx.Publish

Send an event. They return without an error only after the broker confirms it, and
raise `unavailable` when it does not.

- `e` — the event.

## Broker

What the framework needs from a broker. Implement it to use one other than NATS.

- `Publish` — receives the subject, identifier, headers and body. It must return only after the broker has stored the message, and discard a repeated identifier.
- `Subscribe` — receives the subject, the group name, the acknowledgement deadline in milliseconds, the maximum number of deliveries, the number of workers and a handler. The handler returns 0 when the message was handled, 1 to deliver it again and 2 to give up on it.
- `Close` — stops receiving, waits for the messages in progress and disconnects.
