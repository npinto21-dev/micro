# micro

Microservice framework for Pinto21: access control per route, deadlines, standard
errors, service calls, messages and OpenTelemetry.

```p21
use p21.json
use p21@OWNER/micro@v0

func main() {
    s := micro.New("hello")
    s.Get("/hello", func(r: *micro.Request) { r.JSON(200, json.Str("hello")) }).Anonymous()
    s.Run()
}
```

`OWNER` is the GitHub account that hosts this repository. `p21c mod tidy .`
downloads the package and pins its version.

- [Getting started](docs/index.md)
- [Full reference](docs/reference.md)
- [Changelog](CHANGELOG.md)
