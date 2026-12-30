---
title: Databases
order: 8
---
The framework has no database. Use any client, such as the packages `pg` (PostgreSQL)
and `sqlite`, keep it in one place, and wrap each
operation in `ctx.DB` so that it appears in traces and metrics.

## Ctx.DB

Runs a function and measures it as a database operation. An error raised by the
function reaches the caller with the same kind.

- `system` — the OpenTelemetry name of the database: `postgresql`, `mysql`, `sqlite`, `redis`.
- `statement` — the statement, recorded in the trace. Use placeholders, never values.
- `f` — the function that does the work.

```p21
use p21.db
use p21@npinto21-dev/pg@v0
use p21@npinto21-dev/micro@v0

const FIND := "SELECT product FROM orders WHERE id = $1"

func product(ctx: micro.Ctx, pool: *pg.Pool, id: int) : string {
    found := db.Result{}
    _, err := ctx.DB("postgresql", FIND, func() {
        x, e := pool.Query(FIND, [db.Int(id)])
        if (e != null) { error(e) }
        found = x
    })
    if (err != null) { error(err) }
    if (len(found.Rows) == 0) { error("no such order", "notfound") }
    return found.Rows[0][0].Str()
}

func main() {
    s := micro.New("orders")
    pool := pg.NewPool(micro.EnvRequired("DATABASE_URL"), 10)
    s.Get("/orders/:id/product", func(r: *micro.Request) {
        name, err := product(r.Ctx, &pool, 1)
        if (err != null) { error(err) }
        r.Text(200, name)
    })
    s.Run()
}
```
