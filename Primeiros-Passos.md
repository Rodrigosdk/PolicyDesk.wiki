# Primeiros Passos

Esta página mostra como executar o PolicyDesk localmente, como configurá-lo e quais comandos você vai usar no dia a dia.

---

## Pré-requisitos

| Ferramenta | Versão | Para quê |
| --- | --- | --- |
| [Docker](https://www.docker.com/) + Compose | Recente | Banco de dados, dashboard e testes com Testcontainers |
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0 | Compilar, executar fora do Docker e rodar os testes |
| `dotnet-ef` | 10.0.14 | Criar migrations. Já declarado no manifesto `.config/dotnet-tools.json`: basta `dotnet tool restore` |

A versão do SDK é fixada pelo `global.json` na raiz (10.0.100 ou superior na mesma versão principal).

---

## Opção 1 — Tudo no Docker Compose

Os arquivos do Docker ficam na pasta `docker/`.

```bash
git clone https://github.com/Rodrigosdk/PolicyDesk.git
cd PolicyDesk
docker compose -f docker/compose.yml up --build
```

O `docker/compose.yml` sobe só o essencial:

| Serviço | Imagem | Porta | Descrição |
| --- | --- | --- | --- |
| `db` | `postgres:17-alpine` | 5432 | Banco, com volume persistente `policy-desk-data` e health check via `pg_isready` |
| `api` | Build do `docker/Dockerfile` | 8080 | A API, que só sobe depois que o banco está saudável |

### Com as ferramentas de desenvolvimento

O `docker/compose.dev.yml` complementa o primeiro arquivo com o Aspire Dashboard (para onde a API passa a exportar a telemetria) e o pgAdmin:

```bash
docker compose -f docker/compose.yml -f docker/compose.dev.yml up -d --build
```

| Serviço | Imagem | Porta | Descrição |
| --- | --- | --- | --- |
| `dashboard` | `aspire-dashboard:13.6` | 18888 (UI), 4317 (OTLP) | Logs, traces e métricas |
| `pgadmin` | `dpage/pgadmin4:9` | 5050 | Servidor **PolicyDesk (local)** já cadastrado; na primeira conexão, informe a senha do banco |

Para derrubar tudo, use os mesmos `-f` com `down`. O compose fixa `name: policydesk`, então o volume do banco é o mesmo nos dois modos.

Endereços úteis:

- Swagger UI: http://localhost:8080/swagger
- OpenAPI (JSON): http://localhost:8080/openapi/v1.json
- Health check: http://localhost:8080/health
- Aspire Dashboard: http://localhost:18888
- pgAdmin: http://localhost:5050

> A API roda com `ASPNETCORE_ENVIRONMENT=Development` no Compose. Por isso o Swagger está disponível e as migrations são aplicadas na inicialização.

---

## Opção 2 — API local com `dotnet run`

Útil para depurar pela IDE.

```bash
# 1. Banco e ferramentas no Docker
docker compose -f docker/compose.yml -f docker/compose.dev.yml up -d db dashboard pgadmin

# 2. Connection string fora do código, via User Secrets
dotnet user-secrets set "ConnectionStrings:DbConnection" \
  "Host=localhost;Port=5432;Database=PolicyDesk;Username=admin;Password=policy-desk-local" \
  --project src/Backend/PolicyDesk.Api

# 3. Executar
dotnet run --project src/Backend/PolicyDesk.Api
```

A API sobe em http://localhost:5045 (perfil `http`) ou https://localhost:7211 (perfil `https`). O perfil já define `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317`, então a telemetria chega ao dashboard do Compose.

---

## Configuração

| Chave | Obrigatória | Descrição |
| --- | --- | --- |
| `ConnectionStrings:DbConnection` | Sim | Connection string do PostgreSQL. Variável de ambiente: `ConnectionStrings__DbConnection` |
| `ASPNETCORE_ENVIRONMENT` | Não | `Development` habilita Swagger e logs legíveis. Fora de `Production`, as migrations rodam na inicialização |
| `Business:TimeZone` | Sim | Fuso horário de negócio usado para calcular "hoje" (padrão no `appsettings.json`: `America/Sao_Paulo`). Variável de ambiente: `Business__TimeZone` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Não | Endpoint OTLP. Sem ela, nenhuma telemetria é exportada |
| `POSTGRES_PASSWORD` | Não | Senha do banco no Compose (padrão: `policy-desk-local`) |

### Validação na inicialização

A connection string e o fuso horário de negócio são validados **no momento em que a aplicação sobe** (`ValidateOnStart`), não na primeira requisição. Se a connection string estiver ausente, ou se o fuso estiver ausente ou não existir (ex.: `America/Inexistente`), a aplicação falha imediatamente com uma mensagem clara. As mensagens ficam no `ResourcesMessageException` (`MISSING_CONNECTION_STRING` e `INVALID_BUSINESS_TIME_ZONE`), em português e inglês, como as demais.

Esse comportamento é chamado de **fail fast**: é melhor um erro claro no deploy do que um erro obscuro horas depois. Veja [Design Patterns › Options Pattern](Design-Patterns#options-pattern).

---

## Comandos do dia a dia

```bash
# Restaurar as ferramentas locais (dotnet-ef)
dotnet tool restore

# Compilar (avisos são tratados como erros)
dotnet build

# Rodar todos os testes (Docker precisa estar rodando)
dotnet test

# Rodar só os testes de um projeto
dotnet test tests/src/PolicyDesk.Domain.Tests

# Filtrar por nome
dotnet test --filter "FullyQualifiedName~ClaimWorkflow"

# Cobertura de código
dotnet test --collect:"XPlat Code Coverage"
```

### Migrations

```bash
# Criar uma migration
dotnet ef migrations add NomeDaMigration \
  --project src/Backend/PolicyDesk.Infrastructure \
  --output-dir DataAccess/Migrations

# Gerar o bundle de migrations (o mesmo que o pipeline aplica em produção)
dotnet ef migrations bundle --self-contained -r linux-x64 \
  --project src/Backend/PolicyDesk.Infrastructure \
  --startup-project src/Backend/PolicyDesk.Infrastructure

# Gerar o script SQL idempotente (para revisar o que será aplicado)
dotnet ef migrations script --idempotent \
  --project src/Backend/PolicyDesk.Infrastructure \
  --output migrations.sql

# Aplicar manualmente em um banco
ConnectionStrings__DbConnection="Host=...;..." \
  dotnet ef database update --project src/Backend/PolicyDesk.Infrastructure
```

O projeto inclui uma `DesignTimeDbContextFactory`, então os comandos `migrations add` e `migrations script` funcionam **sem banco e sem o projeto da API**. Veja [Persistência › Migrations](Persistencia-e-Banco-de-Dados#migrations).

---

## Um primeiro fluxo completo

Com a API rodando em `localhost:8080`, o roteiro abaixo percorre o ciclo inteiro.

```bash
API=http://localhost:8080/api

# 1. Cadastrar um segurado (retorna 201 com { "id": "..." } e o cabeçalho Location)
curl -i -X POST $API/segurados -H "Content-Type: application/json" -d '{
  "nome": "Maria Silva",
  "cpf": "529.982.247-25",
  "dataNascimento": "1990-05-10",
  "email": "maria@exemplo.com",
  "telefone": "(11) 98765-4321"
}'

# 2. Conferir a listagem paginada (o telefone volta em E.164: +5511987654321)
curl "$API/segurados?pagina=1&tamanhoPagina=10"

# 3. Emitir uma apólice (retorna { "id": "..." })
curl -X POST $API/apolices -H "Content-Type: application/json" -d '{
  "seguradoId": "<ID_DO_SEGURADO>",
  "descricao": "Seguro auto",
  "valorCobertura": 50000,
  "valorPremio": 2400,
  "inicioVigencia": "2026-01-01",
  "fimVigencia": "2026-12-31"
}'

# 4. Abrir um sinistro
curl -X POST $API/apolices/<ID_DA_APOLICE>/sinistros -H "Content-Type: application/json" -d '{
  "descricao": "Colisão traseira",
  "valor": 8000,
  "dataOcorrencia": "2026-10-15"
}'

# 5. Analisar, aprovar e pagar
curl -X POST $API/sinistros/<ID_DO_SINISTRO>/analise
curl -X POST $API/sinistros/<ID_DO_SINISTRO>/aprovacao
curl -X POST $API/sinistros/<ID_DO_SINISTRO>/pagamento

# 6. Conferir
curl $API/sinistros/<ID_DO_SINISTRO>
```

Experimente também os caminhos de erro: pagar um sinistro que não foi aprovado, abrir sinistros cuja soma passe da cobertura, enviar uma data com horário (`"2026-10-15T00:00:00"`), ou inativar um segurado com apólice vigente. As respostas seguem o formato descrito em [Tratamento de Erros](Tratamento-de-Erros). Envie `Accept-Language: en` para receber as mensagens em inglês.

Para publicar a API na Azure, veja [CI/CD e Deploy](CI-CD-e-Deploy).
