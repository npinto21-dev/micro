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

```p21
s.Get("/orders/:id", find)
s.Post("/orders", create).Scope("orders:write")
s.Delete("/orders/:id", remove).Role("admin")
```

## Service.Handle

The same for any method.

- `method` — the method, in capitals.
- `path` — the path.
- `h` — the handler.

```p21
s.Handle("OPTIONS", "/orders", func(r: *micro.Request) {
    r.HTTP.SetHeader("allow", "GET, POST, OPTIONS")
    r.NoContent()
}).Anonymous()
```

## Request

One HTTP request. It is only valid while the handler runs: pass `r.Ctx`, not
the request, to the rest of the program.

- `Ctx` — who is asking and in which trace. See [Context and calls](calls.md).
- `HTTP` — the `p21.server` context, for cookies, response headers and streaming.

## Request.Param

Returns a path parameter, or `""` when the path has no such parameter.

- `name` — the name without the `:`.

```p21
id, err := str.ToInt(r.Param("id"))
if (err != null) { error("the id must be a number", "badrequest") }
@id
```

## Request.Query

Returns a query string parameter, or `""` when it is missing.

- `name` — the parameter name.

```p21
if (r.Query("status") == "") { error("status is required", "badrequest") }
```

## Request.Header

Returns a request header, or `""` when it is missing.

- `name` — the header name, in any case.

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
    s.Post("/orders", create).Scope("orders:write")
    s.Run()
}
```

## Request.JSON

Answers with JSON. Build the value from a type meant for the response, so that a
new internal field never leaks to callers.

- `status` — the HTTP status.
- `v` — the value, usually `x.toObject()`.

```p21
order := Order{ Id: 1, Product: "pen" }
r.JSON(200, order.toObject())
```

## Request.Text

Answers with plain text.

- `status` — the HTTP status.
- `text` — the body.

## Request.NoContent

Answers 204 with no body.
