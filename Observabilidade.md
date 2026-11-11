# Observabilidade

Observabilidade é a capacidade de entender o que um sistema está fazendo **olhando apenas para o que ele emite**. O PolicyDesk emite os três sinais clássicos (**logs, traces e métricas**) usando o padrão aberto **OpenTelemetry**.

Código: `src/Backend/PolicyDesk.Api/Observability/` e `src/Backend/PolicyDesk.*/Logging/`.

---

## Os três sinais

| Sinal | Responde | Exemplo no PolicyDesk |
| --- | --- | --- |
| **Logs** | O que aconteceu? | "Sinistro 7c6b... aprovado" |
| **Traces** | Por onde a requisição passou e quanto tempo levou cada parte? | `POST /aprovacao` → `SELECT claims` (3 ms) → `UPDATE claims` (2 ms) |
| **Métricas** | Como o sistema se comporta ao longo do tempo? | Requisições por segundo, latência p95, conexões abertas no pool |

```mermaid
flowchart LR
    API[PolicyDesk.Api] -->|OTLP gRPC| COL[Aspire Dashboard<br/>ou qualquer coletor OTLP]
    API -->|stdout| CON[Console<br/>texto ou JSON]
    COL --> L[Logs]
    COL --> T[Traces]
    COL --> M[Métricas]
```

---

## Configuração

```csharp
var openTelemetry = builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService(builder.Environment.ApplicationName))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation(options => options.RecordException = true)
        .AddHttpClientInstrumentation()
        .AddNpgsql())
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter("Microsoft.EntityFrameworkCore")
        .AddMeter("Npgsql"));

if (!string.IsNullOrWhiteSpace(builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]))
    openTelemetry.UseOtlpExporter();
```

### Instrumentações

| Instrumentação | Sinal | O que captura |
| --- | --- | --- |
| ASP.NET Core | Traces, métricas | Um *span* por requisição; duração e status por rota; exceções registradas no span |
| HttpClient | Traces, métricas | Chamadas HTTP de saída (preparado para integrações futuras) |
| Npgsql | Traces | Um *span* por comando SQL, com o texto da consulta |
| Runtime | Métricas | GC, heap, thread pool, exceções |
| EF Core (meter) | Métricas | Consultas, `SaveChanges`, cache de consultas compiladas |
| Npgsql (meter) | Métricas | Conexões em uso e ociosas no pool, comandos executados |

### Exportação condicional

O exportador OTLP só é ligado se `OTEL_EXPORTER_OTLP_ENDPOINT` estiver definida. Isso evita que testes e execuções locais sem coletor fiquem tentando enviar dados (e registrando falhas de conexão).

`OTEL_EXPORTER_OTLP_ENDPOINT` é uma **variável padrão da especificação OpenTelemetry**. O mesmo binário funciona com Aspire Dashboard, Jaeger, Grafana Tempo/Loki, Honeycomb, Datadog ou qualquer backend compatível com OTLP, mudando só a variável.

---

## Logs

### Logs de requisição (HTTP Logging)

Uma linha por requisição, com os campos mínimos:

```csharp
builder.Services.AddHttpLogging(options =>
{
    options.LoggingFields = HttpLoggingFields.RequestMethod
                            | HttpLoggingFields.RequestPath
                            | HttpLoggingFields.ResponseStatusCode
                            | HttpLoggingFields.Duration;
    options.CombineLogs = true;
});
```

**O que fica de fora, e por quê**: corpo, query string e cabeçalhos. Eles podem conter **CPF, e-mail e telefone**, que são dados pessoais protegidos pela **LGPD**. Logs costumam ter retenção longa e acesso amplo; dado pessoal em log é um vazamento esperando para acontecer.

### Logs de negócio

Definidos em catálogos com `[LoggerMessage]` (veja [Design Patterns › Source-Generated Logging](Design-Patterns#source-generated-logging)):

| EventId | Nível | Mensagem |
| --- | --- | --- |
| 1001 | Information | Sinistro {ClaimId} registrado na apólice {PolicyId} no valor de {Amount} |
| 1002 | Information | Sinistro {ClaimId} em análise |
| 1003 | Information | Sinistro {ClaimId} aprovado |
| 1004 | Information | Sinistro {ClaimId} negado |
| 1005 | Information | Pagamento do sinistro {ClaimId} registrado no valor de {Amount} |
| 2001 | Information | Apólice {PolicyId} registrada para o segurado {PolicyholderId} |
| 2002 | Information | Apólice {PolicyId} cancelada |
| 3001 | Information | Segurado cadastrado ou reativado |
| 3002 | Information | Segurado {PolicyholderId} atualizado |
| 3003 | Information | Segurado {PolicyholderId} inativado |
| 9001 | Error | Erro não tratado em {Method} {Path} |
| 9002 | Information | Requisição cancelada pelo cliente em {Method} {Path} |

**Faixas de EventId**: `1xxx` sinistros, `2xxx` apólices, `3xxx` segurados, `9xxx` API.

**Regras do catálogo:**

1. O texto é um **template fixo, que não deve ser traduzido**. Ferramentas agrupam os logs pelo template; traduzir quebraria os agrupamentos e alertas.
2. **Apenas IDs e valores**, nunca dados pessoais. O evento 3001 não registra nem o Id, porque no upsert o Id pode não ser o do registro reativado.
3. Os logs são emitidos **depois** do `Commit`. Um "sinistro aprovado" no log significa que ele foi de fato gravado.

### Formato por ambiente

| Ambiente | Formato | Motivo |
| --- | --- | --- |
| Development | Texto em uma linha, `HH:mm:ss` | Leitura humana no terminal |
| Demais | JSON com escopos e timestamp UTC ISO 8601 | Ingestão por ferramentas (Loki, Elasticsearch, CloudWatch) |

Em Development, os comandos SQL do EF Core também aparecem no console (`Microsoft.EntityFrameworkCore.Database.Command: Information`), o que ajuda a estudar as consultas geradas.

---

## Traces e correlação

Cada requisição gera um **trace**, identificado por um `TraceId` de 32 caracteres hexadecimais, padrão **W3C Trace Context**. Esse mesmo valor:

- volta no cabeçalho **`X-Trace-Id`** de toda resposta;
- aparece no campo **`traceId`** de toda resposta de erro;
- está anexado a **todos os logs** emitidos durante a requisição.

### Fluxo de investigação

```mermaid
sequenceDiagram
    participant U as Usuário
    participant S as Suporte
    participant D as Aspire Dashboard

    U->>S: "Deu erro ao aprovar. traceId 4bf92f35..."
    S->>D: Busca o trace 4bf92f35...
    D-->>S: Span HTTP → span SQL → exceção registrada
    S->>D: Filtra logs pelo mesmo TraceId
    D-->>S: EventId 9001 com stack trace completo
```

Um exemplo de trace de `POST /api/sinistros/{id}/aprovacao`:

```
POST api/sinistros/{id:guid}/aprovacao  ─────────────────────── 18 ms  204
 ├─ postgresql SELECT claims ...         ───── 3 ms
 └─ postgresql UPDATE claims ...         ──── 2 ms
```

---

## Usando o Aspire Dashboard

Com `docker compose -f docker/compose.yml -f docker/compose.dev.yml up -d`, acesse http://localhost:18888. Só com o `docker/compose.yml`, a API sobe sem exportar telemetria.

| Aba | O que ver |
| --- | --- |
| **Structured Logs** | Filtre por `EventId`, nível ou `TraceId`. Clique em um log para ver todos os campos estruturados |
| **Traces** | Lista de requisições com duração. Abra uma para ver a cascata de spans e o SQL de cada consulta |
| **Metrics** | `http.server.request.duration`, métricas de runtime, do pool do Npgsql e do EF Core |

> ⚠️ O Compose configura o dashboard com `ASPIRE_DASHBOARD_UNSECURED_ALLOW_ANONYMOUS=true`. É adequado **apenas** para uso local.

### Exercícios

1. Faça uma requisição que gere 400 (por exemplo, pagar um sinistro pendente). Copie o `X-Trace-Id` da resposta e encontre o trace no dashboard.
2. Abra o trace de uma listagem de apólices com filtro e encontre os dois comandos SQL da paginação (o `COUNT` e o `SELECT` com `LIMIT`/`OFFSET`). Compare com e sem o parâmetro `status`.
3. Dispare 50 requisições em paralelo e observe as métricas de conexões do Npgsql.

---

## Health check

`GET /health` executa `AddDbContextCheck<PolicyDeskDbContext>`, que tenta se conectar ao banco.

| Estado | HTTP | Corpo |
| --- | --- | --- |
| Saudável | 200 | `Healthy` |
| Banco indisponível | 503 | `Unhealthy` |

Uso típico:

```yaml
# Exemplo de readiness probe no Kubernetes
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10
```

Em produção, o mesmo endpoint é o **smoke test** do pipeline: depois do deploy, o job chama `/health` com novas tentativas e falha se o banco não responder. Como o plano F1 não tem *Always On*, a primeira chamada depois de um tempo parado pode levar alguns segundos.

---

## Em produção (Azure App Service)

| Sinal | Onde ver |
| --- | --- |
| Logs do console (JSON) | **Log stream** do Web App no portal, ou `az webapp log tail -g rg-policydesk -n policydesk-api-rodrigo` |
| Traces e métricas | Defina `otlpEndpoint` no Bicep (vira `OTEL_EXPORTER_OTLP_ENDPOINT`) para enviar a um coletor OTLP. Sem ele, nada é exportado |
