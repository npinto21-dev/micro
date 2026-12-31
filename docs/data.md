---
title: Databases
order: 9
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

### Example: Reading an order from PostgreSQL

Each query appears in the trace with its time.

```p21
use p21.db
use p21.str
use p21@npinto21-dev/pg@v0
use p21@npinto21-dev/micro@v0

const FIND := "SELECT product FROM micro_orders WHERE id = $1"

func product(ctx: micro.Ctx, pool: *pg.Pool, id: int) : string {
    found := db.Result{}
    _, err := ctx.DB("postgresql", FIND, func() {
        rows, failed := pool.Query(FIND, [db.Int(id)])
        if (failed != null) { error(failed) }
        found = rows
    })
    if (err != null) { error(err) }
    if (len(found.Rows) == 0) { error("no such order", "notfound") }
    return found.Rows[0][0].Str()
}

func main() {
    s := micro.New("orders")
    pool := pg.NewPool("postgres://postgres:secret@127.0.0.1:5432/postgres", 10)
    pool.Exec("CREATE TABLE IF NOT EXISTS micro_orders (id int PRIMARY KEY, product text)", [])
    pool.Exec("INSERT INTO micro_orders VALUES (1, 'pen') ON CONFLICT DO NOTHING", [])

    s.Get("/orders/:id/product", func(r: *micro.Request) {
        id, wrong := str.ToInt(r.Param("id"))
        if (wrong != null) { error("the id must be a number", "badrequest") }
        name, err := product(r.Ctx, &pool, id)
        if (err != null) { error(err) }
        r.Text(200, name)
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/orders/1/product
curl -s -w '%{http_code}\n' -o /dev/null localhost:8080/orders/9/product
```

```output
pen 200
404
```
