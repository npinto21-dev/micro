# micro

Framework de microserviços em Pinto21: acesso por rota (OIDC), prazos, erros
RFC 9457, chamadas entre serviços, mensagens e telemetria OpenTelemetry.

```p21
use p21.json
use p21@OWNER/micro@v0

s := micro.New("hello")
s.Get("/hello", func(r: *micro.Request) { r.JSON(200, json.Str("olá")) }).Anonymous()
s.Run()
```

`OWNER` é a conta do GitHub onde está este repositório. Depois de escrever o
`use`: `p21c mod tidy .` descarrega a versão e fixa-a no `p21.lock`.

Exemplos, modelo recomendado e gerador de projetos: repositório `p21-micro`.
