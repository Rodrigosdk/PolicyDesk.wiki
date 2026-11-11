# Arquitetura

Esta página explica **como o código está organizado**, **por que** foi organizado assim e **o caminho que uma requisição percorre** pelo sistema.

---

## Estilo arquitetural: Clean Architecture

O PolicyDesk segue a **Clean Architecture** (Robert C. Martin), da mesma família da Arquitetura Hexagonal (Ports and Adapters, Alistair Cockburn) e da Onion Architecture (Jeffrey Palermo). As três compartilham uma ideia central:

> **A regra de dependência**: o código-fonte só pode depender de coisas mais internas. O domínio não conhece banco de dados, HTTP nem frameworks.

```mermaid
flowchart TB
    subgraph Externo["Frameworks e drivers"]
        API["PolicyDesk.Api<br/>(ASP.NET Core)"]
        INF["PolicyDesk.Infrastructure<br/>(EF Core, Npgsql)"]
    end
    subgraph Aplicacao["Regras de aplicação"]
        APP["PolicyDesk.Application<br/>(casos de uso)"]
    end
    subgraph Nucleo["Regras de negócio"]
        DOM["PolicyDesk.Domain<br/>(entidades, contratos)"]
    end

    API --> APP
    API --> INF
    APP --> DOM
    INF --> DOM
```

### Por que isso importa?

| Benefício | Como aparece no PolicyDesk |
| --- | --- |
| **Testabilidade** | `Claim` é testada sem banco, sem HTTP e sem mocks. Os casos de uso são testados com repositórios simulados. |
| **Independência de framework** | Trocar o EF Core por Dapper exigiria reescrever só a `Infrastructure`. O domínio e os casos de uso não mudam. |
| **Regras em um só lugar** | "Só sinistros aprovados podem ser pagos" existe apenas em `Claim.RegisterPayment()`. |
| **Leitura orientada ao negócio** | A pasta `Application/Claims` mostra, pelos nomes, o que o sistema faz: `Register`, `Analysis`, `Approve`, `Deny`, `Payment`, `Listing`. Isso é o que Uncle Bob chama de *Screaming Architecture*. |

---

## Os projetos da solução

```
src/
├── Backend/
│   ├── PolicyDesk.Domain            ← núcleo, sem dependências de framework
│   ├── PolicyDesk.Application       ← orquestração dos casos de uso
│   ├── PolicyDesk.Infrastructure    ← EF Core, PostgreSQL, migrations
│   └── PolicyDesk.Api               ← HTTP, composição, observabilidade
└── Shared/
    ├── PolicyDesk.Communication     ← DTOs de entrada e saída
    └── PolicyDesk.Exception         ← exceções e mensagens (.resx)
```

### Grafo real de referências

O diagrama abaixo reflete exatamente os `ProjectReference` dos `.csproj`:

```mermaid
flowchart LR
    API[Api] --> APP[Application]
    API --> INF[Infrastructure]
    API --> EXC[Exception]
    APP --> DOM[Domain]
    APP --> COM[Communication]
    APP --> EXC
    INF --> DOM
    DOM --> EXC
```

### Responsabilidade de cada projeto

#### `PolicyDesk.Domain`
O coração do sistema. Contém:

- **Entidades** (`Entities/`): `Policyholder`, `Policy`, `Claim`, todas herdando de `SeedWorks/Entity`.
- **Relógio de negócio** (`SeedWorks/BusinessClock`): o dia de hoje no fuso de negócio.
- **Enums** (`Enums/`): `PolicyStatus`, `ClaimStatus`.
- **Validadores de valor** (`Validations/`): `CpfValidator`, `EmailValidator`, `PhoneValidator`, `FieldLimits`, `MoneyLimits`.
- **Contratos de repositório** (`Repositories/`): apenas interfaces, como `IClaimsUpdateOnlyRepository` e `IUnitOfWork`, e o `PagedResult<T>` das listagens.

Depende só de `PolicyDesk.Exception`, para lançar `DomainRuleException` com mensagens do `.resx`, e da `libphonenumber-csharp`, usada na validação de telefone.

#### `PolicyDesk.Application`
Um **caso de uso por operação de negócio**, organizados por agregado e verbo:

```
Application/
├── Claims/      Register · Listing · Analysis · Approve · Deny · Payment
├── Policies/    Register · Listing · Cancel
└── Policyholders/  Register · Listing · Update · Deactivate
```

Cada pasta tem uma interface (`IApproveClaimUseCase`) e uma implementação `internal` (`ApproveClaimUseCase`), com um método `ExecuteAsync` (ou `ListAsync`, nas listagens). A pasta `Common/` reúne o que é comum: a validação e montagem da paginação (`Pagination`) e a conversão dos status entre domínio e contrato (`StatusMapping`). Os casos de uso validam a entrada, buscam entidades, delegam a regra ao domínio, confirmam a transação e registram o log de negócio.

#### `PolicyDesk.Infrastructure`
Implementa os contratos do domínio usando EF Core:

- `PolicyDeskDbContext` e os mapeamentos (`Mappings/*Map.cs`).
- Repositórios (`Repositories/`), cada um implementando as três interfaces de leitura, escrita e alteração do seu agregado.
- `UnitOfWork`, que traduz erros do banco em exceções de negócio.
- Migrations e a `DesignTimeDbContextFactory`.

Quase tudo aqui é `internal`: o resto da solução só enxerga as interfaces do domínio e o método `AddInfrastructure`.

#### `PolicyDesk.Api`
A borda HTTP e a **raiz de composição** (*Composition Root*):

- `Controllers/`: finos, apenas recebem a requisição, chamam o caso de uso e escolhem o status.
- `Filters/ExceptionFilter`: converte exceções em respostas HTTP.
- `Errors/ProblemDetailsSetup`: formato único de erro.
- `Observability/`: OpenTelemetry e o cabeçalho `X-Trace-Id`.
- `Converters/StringConverter`: normaliza espaços em todas as strings recebidas.
- `Program.cs`: monta o pipeline e registra as dependências.

#### `PolicyDesk.Communication`
Os contratos públicos da API: `Request*Json` e `Response*Json`, com nomes em português, e os enums do contrato (`StatusApolice`, `StatusSinistro`). Ficam separados para que um cliente .NET possa referenciá-los sem levar a aplicação junto. **Não depende de nenhum outro projeto.**

#### `PolicyDesk.Exception`
A hierarquia de exceções (`PolicyDeskException` e derivadas) e os arquivos `ResourcesMessageException.resx` (português, padrão) e `ResourcesMessageException.en.resx` (inglês), com todas as mensagens exibidas ao usuário.

---

## Pontos de atenção (trade-offs conscientes)

Nenhuma arquitetura é pura. Estes são desvios do modelo "de livro" que vale conhecer:

> Um desvio antigo foi corrigido: o `Communication` dependia do `Domain` para expor os enums de status. Hoje o contrato tem enums próprios em português, e a `Application` converte de um para o outro em `StatusMapping`. Renomear um valor do domínio não muda mais a API.

1. **A `Api` referencia a `Infrastructure`.** É necessário para chamar `AddInfrastructure` e rodar as migrations no `Program.cs`. A regra continua valendo para o resto do código: nenhum controller usa tipos da infraestrutura diretamente.

2. **Os casos de uso conhecem DTOs.** `RegisterClaimUseCase` recebe `RequestClaimJson`. É uma simplificação comum; em sistemas maiores, a camada de aplicação costuma ter seus próprios comandos, independentes do formato HTTP.

3. **Mensagens no domínio.** O domínio referencia o projeto `Exception` para usar mensagens localizadas. Uma alternativa seria lançar códigos de erro e traduzi-los na borda.

---

## O caminho de uma requisição

Vamos seguir `POST /api/sinistros/{id}/aprovacao` do início ao fim.

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant MW as Middlewares
    participant CT as ClaimsController
    participant UC as ApproveClaimUseCase
    participant R as ClaimsRepository
    participant E as Claim (entidade)
    participant U as UnitOfWork
    participant DB as PostgreSQL

    C->>MW: POST /api/sinistros/{id}/aprovacao
    Note over MW: X-Trace-Id · HttpLogging ·<br/>ExceptionHandler · Localization
    MW->>CT: Approve(id)
    CT->>UC: ExecuteAsync(id, ct)
    UC->>R: GetByIdForUpdateAsync(id)
    R->>DB: SELECT ... (com rastreamento)
    DB-->>R: linha + xmin
    R-->>UC: Claim
    UC->>E: Approve()
    Note over E: valida status == InAnalysis<br/>Status = Approved, ApprovedAt = agora
    UC->>U: CommitAsync(ct)
    U->>DB: UPDATE ... WHERE id = @id AND xmin = @versao
    DB-->>U: 1 linha afetada
    UC-->>CT: (sem retorno)
    CT-->>C: 204 No Content + X-Trace-Id
```

### E se algo der errado?

| Situação | Onde é detectada | Exceção | Resposta |
| --- | --- | --- | --- |
| `id` não é um GUID | Roteamento (`{id:guid}`) | — | `404` em ProblemDetails |
| Sinistro não existe | `ApproveClaimUseCase` | `NotFoundException` | `404` |
| Sinistro não está em análise | `Claim.Approve()` | `DomainRuleException` | `400` |
| Outro processo alterou o sinistro no meio | `UnitOfWork.Commit` (0 linhas afetadas) | `ConflictException` | `409` |
| Cliente desistiu da requisição | `CancellationToken` | `OperationCanceledException` | `499` |
| Erro inesperado | `ExceptionFilter` | qualquer outra | `500` (detalhes só no log) |

Veja [Tratamento de Erros](Tratamento-de-Erros) para o contrato completo.

---

## O pipeline HTTP

A ordem dos middlewares em `Program.cs` é deliberada:

```csharp
app.UseCorrelationIdHeader();   // 1. agenda o X-Trace-Id em toda resposta
app.UseHttpLogging();           // 2. loga método, rota, status e duração
app.UseErrorHandling();         // 3. rede de segurança para exceções e status sem corpo
app.UseRequestLocalization();   // 4. define a cultura a partir do Accept-Language
// Swagger (só em Development)
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.MapHealthChecks("/health");
```

Os dois primeiros ficam **por fora** do tratamento de erros. Assim, mesmo uma resposta `500` gerada pelo `UseExceptionHandler` aparece no log de requisições com o status final e leva o cabeçalho `X-Trace-Id`. Se a ordem fosse invertida, o log registraria o status anterior ao tratamento.

Outros detalhes do `Program.cs`:

- **Limite de corpo de 64 KB** no Kestrel. Nenhuma requisição legítima da API chega perto disso, e o limite protege contra payloads abusivos.
- **URLs em minúsculas** (`LowercaseUrls = true`).
- **Migrations automáticas fora de produção**. Em produção, o esquema deve ser aplicado por um passo controlado do deploy (script idempotente), nunca por várias réplicas disputando a mesma migration.
- `public partial class Program { }` existe para que `WebApplicationFactory<Program>` consiga referenciar a classe nos testes de integração.

---

## Injeção de dependência e tempo de vida

Todos os serviços da aplicação são registrados como **Scoped** (uma instância por requisição HTTP):

```csharp
// Application/DependencyInjectionExtension.cs
services.AddScoped<IApproveClaimUseCase, ApproveClaimUseCase>();

// Infrastructure/DependencyInjectionExtension.cs
services.AddScoped<IClaimsUpdateOnlyRepository, ClaimsRepository>();
services.AddScoped<IUnitOfWork, UnitOfWork>();
services.AddDbContext<PolicyDeskDbContext>(...);   // Scoped por padrão
```

**Por que Scoped?** O `DbContext` é Scoped e guarda o *change tracker*. O repositório que carrega a entidade e o `UnitOfWork` que salva **precisam compartilhar a mesma instância de `DbContext`** dentro da requisição; caso contrário, o `SaveChanges` não veria as alterações. Registrar um repositório como Singleton seria um erro grave (*captive dependency*): ele prenderia um `DbContext` para sempre, compartilhado entre threads.

Os controllers recebem os casos de uso por **injeção no método** (`[FromServices]`), não no construtor. Cada action resolve apenas o caso de uso que usa, e o controller não acumula dependências. Mais detalhes em [Design Patterns › Injeção de Dependência](Design-Patterns#injeção-de-dependência-e-inversão-de-controle).
