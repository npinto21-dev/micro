---
title: Routes and requests
order: 2
---
A route joins a method, a path and a handler. The handler receives a
`*micro.Request` and answers with one of its response methods, or raises an
error that the framework turns into a response.

A path segment starting with `:` is a parameter. A final `*` matches the rest
of the path, read with `r.Param("*")`.

## Service.Get, Service.Post, Service.Put, Service.Patch, Service.Delete

Register a route for one HTTP method. They return the `Route`, to add access
rules or an audit to it.

- `path` — the path, such as `/orders/:id`.
- `h` — the handler. It runs in its own task and is cancelled after `REQUEST_TIMEOUT_MS`.

### Example: A small list, with every method

The data is kept in memory, to try it without a database. `Anonymous` opens the service, so no token is needed.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

type Item {
    Name: string @require
    Price: int @min(1)
}

items : map[string]Item = {}

func read(r: *micro.Request) : Item {
    body, err := r.Body(metaof(Item))
    if (err != null) { error(err) }
    return fromObject(Item, body)
}

func save(r: *micro.Request) {
    item, err := read(r)
    if (err != null) { error(err) }
    items[r.Param("id")] = item
    r.JSON(200, item.toObject())
}

func find(r: *micro.Request) {
    if (not items.has(r.Param("id"))) { error("no such item", "notfound") }
    r.JSON(200, items[r.Param("id")].toObject())
}

func add(r: *micro.Request) {
    item, err := read(r)
    if (err != null) { error(err) }
    id := $"%1", len(items) + 1
    items[id] = item
    r.Text(201, id)
}

func raise(r: *micro.Request) {
    if (not items.has(r.Param("id"))) { error("no such item", "notfound") }
    items[r.Param("id")].Price += 1
    r.JSON(200, items[r.Param("id")].toObject())
}

func remove(r: *micro.Request) {
    items.delete(r.Param("id"))
    r.NoContent()
}

func main() {
    s := micro.New("items")
    s.Anonymous()
    s.Post("/items", add)
    s.Get("/items/:id", find)
    s.Put("/items/:id", save)
    s.Patch("/items/:id/price", raise)
    s.Delete("/items/:id", remove)
    s.Run()
}
```

```sh
p21c run main.p21 &
call() { curl -s -w ' %{http_code}\n' "$@"; }
call localhost:8080/items --json '{"Name": "pen", "Price": 2}'
call localhost:8080/items/1
call -X PUT localhost:8080/items/1 --json '{"Name": "ink", "Price": 5}'
call -X PATCH localhost:8080/items/1/price
call -X DELETE localhost:8080/items/1
call localhost:8080/items/1
```

```output
1 201
{"Name":"pen","Price":2} 200
{"Name":"ink","Price":5} 200
{"Name":"ink","Price":6} 200
 204
{"type":"about:blank","title":"Not Found","status":404,"detail":"no such item","traceId":"..."} 404
```

## Service.Handle

The same for any method.

- `method` — the method, in capitals.
- `path` — the path.
- `h` — the handler.

### Example: Answering OPTIONS

There is no function for this method, so its name is given.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Handle("OPTIONS", "/orders", func(r: *micro.Request) {
        r.HTTP.SetHeader("allow", "GET, POST, OPTIONS")
        r.NoContent()
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -i -X OPTIONS localhost:8080/orders | tr -d '\r' | grep -i '^allow'
```

```output
allow: GET, POST, OPTIONS
```

## Request

One HTTP request. It is only valid while the handler runs: pass `r.Ctx`, not
the request, to the rest of the program.

- `Ctx` — who is asking and in which trace. See [Context and calls](calls.md).
- `HTTP` — the `p21.server` context, for cookies, response headers and streaming.

### Example: Remembering a visitor with a cookie

`HTTP` gives access to cookies and response headers.

```p21
use p21.server
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("shop")
    s.Get("/", func(r: *micro.Request) {
        if (r.HTTP.Cookie("seen") != "") {
            r.Text(200, "welcome back")
            return
        }
        r.HTTP.SetCookie(server.Cookie{ Name: "seen", Value: "yes", HttpOnly: true })
        r.Text(200, "welcome")
    }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '\n' -c cookies.txt localhost:8080/
curl -s -w '\n' -b cookies.txt localhost:8080/
```

```output
welcome
welcome back
```

## Request.Param

Returns a path parameter, or `""` when the path has no such parameter.

- `name` — the name without the `:`.

### Example: An identifier that must be a number

What comes in the path is text. A wrong one is a mistake of the caller: 400.

```p21
use p21.str
use p21@npinto21-dev/micro@v0

func find(r: *micro.Request) {
    id, err := str.ToInt(r.Param("id"))
    if (err != null) { error("the id must be a number", "badrequest") }
    r.Text(200, $"order number %id")
}

func main() {
    s := micro.New("orders")
    s.Get("/orders/:id", find).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/orders/7
curl -s -w ' %{http_code}\n' localhost:8080/orders/seven
```

```output
order number 7 200
{"type":"about:blank","title":"Bad Request","status":400,"detail":"the id must be a number","traceId":"..."} 400
```

## Request.Query

Returns a query string parameter, or `""` when it is missing.

- `name` — the parameter name.

### Example: A search with an optional page

Decide what to do when a parameter is missing: refuse, or use a normal value.

```p21
use p21@npinto21-dev/micro@v0

func search(r: *micro.Request) {
    status := r.Query("status")
    page := r.Query("page")
    if (status == "") { error("status is required", "badrequest") }
    if (page == "") { page = "1" }
    r.Text(200, $"%status orders, page %page")
}

func main() {
    s := micro.New("orders")
    s.Get("/orders", search).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w ' %{http_code}\n' 'localhost:8080/orders?status=paid&page=2'
curl -s -w ' %{http_code}\n' 'localhost:8080/orders?status=paid'
curl -s -w ' %{http_code}\n' 'localhost:8080/orders'
```

```output
paid orders, page 2 200
paid orders, page 1 200
{"type":"about:blank","title":"Bad Request","status":400,"detail":"status is required","traceId":"..."} 400
```

## Request.Header

Returns a request header, or `""` when it is missing.

- `name` — the header name, in any case.

### Example: Answering in the language of the caller

The name can be written in uppercase or lowercase.

```p21
use p21.str
use p21@npinto21-dev/micro@v0

func greet(r: *micro.Request) {
    if (str.StartsWith(r.Header("Accept-Language"), "pt")) {
        r.Text(200, "bom dia")
        return
    }
    r.Text(200, "good morning")
}

func main() {
    s := micro.New("hello")
    s.Get("/", greet).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '\n' localhost:8080/
curl -s -w '\n' -H 'accept-language: pt-PT' localhost:8080/
```

```output
good morning
bom dia
```

## Request.Body

Reads the JSON body and validates it with the annotations of a type. On failure
it raises an error of kind `invalid`, answered as 422 with one message per
field. Turn the returned value into the type with `fromObject`.

- `d` — the type description, `metaof(Type)`.

| Annotation | Rule |
|---|---|
| `@require` | present and not empty |
| `@email` | an email address |
| `@min(n)`, `@max(n)`, `@range(a, b)` | the value of a number, or the length of a string or array |
| `@oneof("a", "b")` | one of the listed values |

An empty optional field only fails `@require`. The rules cover the fields of the
type itself, not those of nested types.

### Example: Refusing an order with mistakes

The caller receives one message for each field that is wrong.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

type NewOrder {
    Product: string @require @max(80) @serialize("product")
    Quantity: int @require @range(1, 100) @serialize("quantity")
}

func create(r: *micro.Request) {
    body, err := r.Body(metaof(NewOrder))
    if (err != null) { error(err) }
    order := fromObject(NewOrder, body)
    r.JSON(201, order.toObject())
}

func main() {
    s := micro.New("orders")
    s.Post("/orders", create).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w ' %{http_code}\n' localhost:8080/orders --json '{"product": "pen", "quantity": 2}'
curl -s -w ' %{http_code}\n' localhost:8080/orders --json '{"product": "", "quantity": 500}'
```

```output
{"product":"pen","quantity":2} 201
{"type":"about:blank","title":"Unprocessable Content","status":422,"detail":"the request body is not valid","errors":{"product":"product is required","quantity":"quantity must be between 1 and 100"},"traceId":"..."} 422
```

## Request.JSON

Answers with JSON. Build the value from a type meant for the response, so that a
new internal field never leaks to callers.

- `status` — the HTTP status.
- `v` — the value, usually `x.toObject()`.

### Example: Not showing an internal field

`Cost` stays inside the service, because the answer has a type of its own.

```p21
use p21.json
use p21@npinto21-dev/micro@v0

type Product {
    Name: string
    Price: int
    Cost: int
}

type ProductView {
    Name: string @serialize("name")
    Price: int @serialize("price")
}

func find(r: *micro.Request) {
    pen := Product{ Name: "pen", Price: 3, Cost: 1 }
    r.JSON(200, ProductView{ Name: pen.Name, Price: pen.Price }.toObject())
}

func main() {
    s := micro.New("products")
    s.Get("/products/1", find).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '\n' localhost:8080/products/1
```

```output
{"name":"pen","price":3}
```

## Request.Text

Answers with plain text.

- `status` — the HTTP status.
- `text` — the body.

### Example: A list that opens in a spreadsheet

Set the type before the answer to change `text/plain`.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Get("/orders.csv", func(r: *micro.Request) { r.Text(200, "id,product\n1,pen\n2,ink\n") }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s localhost:8080/orders.csv
```

```output
id,product
1,pen
2,ink
```

## Request.NoContent

Answers 204 with no body.

### Example: Confirming that something was removed

The code 204 says that it was done and that there is nothing to read.

```p21
use p21@npinto21-dev/micro@v0

func main() {
    s := micro.New("orders")
    s.Delete("/orders/:id", func(r: *micro.Request) { r.NoContent() }).Anonymous()
    s.Run()
}
```

```sh
p21c run main.p21 &
curl -s -w '%{http_code}\n' -X DELETE localhost:8080/orders/1
```

```output
204
```
