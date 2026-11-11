# Estratégia de Testes

O PolicyDesk tem cerca de **245 métodos de teste** (`[Fact]` e `[Theory]`; os `[Theory]` rodam uma vez por conjunto de dados), distribuídos em quatro projetos. Cada projeto testa uma camada com a ferramenta mais adequada a ela.

Código: `tests/src/`.

---

## A pirâmide do projeto

```mermaid
flowchart TB
    subgraph P[" "]
        direction TB
        I["<b>Integração (API)</b><br/>92 testes · HTTP real + PostgreSQL real"]
        R["<b>Infraestrutura</b><br/>51 testes · repositórios + PostgreSQL real"]
        A["<b>Aplicação</b><br/>108 testes · casos de uso + mocks"]
        D["<b>Domínio</b><br/>212 testes · entidades e validadores puros"]
    end
    I --- R --- A --- D
```

| Projeto | Testa | Dependências externas | Velocidade |
| --- | --- | --- | --- |
| `PolicyDesk.Domain.Tests` | Entidades, transições de estado, validadores, exceções | Nenhuma | Milissegundos |
| `PolicyDesk.Application.Tests` | Orquestração dos casos de uso | Nenhuma (Moq) | Milissegundos |
| `PolicyDesk.Infrastructure.Tests` | SQL, mapeamentos, filtros, upsert, paginação, check constraints, Unit of Work, configuração | Docker (Testcontainers) | Segundos |
| `PolicyDesk.Api.IntegrationTests` | Rotas, status HTTP, contrato de erro, idioma das mensagens, concorrência, health check | Docker (Testcontainers) | Segundos |

**A distribuição faz sentido.** As regras de negócio, que são a parte mais crítica e mais variada, estão no domínio, onde os testes são mais baratos. Os testes caros cobrem o que **só pode** ser testado com infraestrutura real: SQL, índices, concorrência, pipeline HTTP.

---

## Ferramentas

| Biblioteca | Papel |
| --- | --- |
| **xUnit** | Framework de testes |
| **Shouldly** | Asserções legíveis: `claim.Status.ShouldBe(ClaimStatus.Approved)` |
| **Moq** | Dublês de teste para as interfaces de repositório |
| **Bogus** | Dados falsos realistas (nomes, e-mails, valores) |
| **Testcontainers.PostgreSql** | PostgreSQL descartável em Docker |
| **Microsoft.AspNetCore.Mvc.Testing** | `WebApplicationFactory`: a API inteira em memória |
| **Microsoft.Extensions.Diagnostics.Testing** | `FakeLogger` para verificar logs |
| **Microsoft.Extensions.TimeProvider.Testing** | `FakeTimeProvider`: relógio controlado pelo teste |
| **coverlet.collector** | Cobertura de código |

---

## Convenções

### Nomes

```
Deve_<ResultadoEsperado>_Quando_<Condição>
```

Exemplos reais:

```
Deve_AprovarEConfirmar_Quando_SinistroEstiverEmAnalise
Deve_LancarNaoEncontradoSemConfirmar_Quando_SinistroNaoExistir
Deve_AceitarApenasUmaDecisao_Quando_AprovarENegarAoMesmoTempo
Deve_RetornarHealthy_Quando_BancoEstiverDisponivel
```

O `DisplayName = nameof(...)` faz o Test Explorer mostrar exatamente esse nome. Os sublinhados nos nomes de métodos violam a regra `CA1707` do .NET, que por isso é desligada **apenas** para a pasta de testes, no `.editorconfig`:

```ini
[tests/**.cs]
dotnet_diagnostic.CA1707.severity = none
```

### Traits

```csharp
[Trait("Application", "Claims - Approve")]
[Trait("Integration", "Claims - Concorrência")]
[Trait("Domain", "CpfValidator - IsValid")]
```

Permitem agrupar e filtrar: `dotnet test --filter "Integration=Claims - Concorrência"`.

### Estrutura

**Arrange / Act / Assert**, com os blocos separados por linha em branco. Veja [Design Patterns › Arrange-Act-Assert](Design-Patterns#arrange-act-assert).

### Pastas espelham o código de produção

```
src/Backend/PolicyDesk.Application/Claims/Approve/ApproveClaimUseCase.cs
tests/src/PolicyDesk.Application.Tests/Claims/Approve/ApproveClaimUseCaseTests.cs
```

---

## Testes de domínio

Testes puros: sem mocks, sem banco, sem DI.

```csharp
[Theory(DisplayName = nameof(Deve_SerValido_Quando_CpfForCorreto))]
[Trait("Domain", "CpfValidator - IsValid")]
[InlineData("12345678909")]
[InlineData("123.456.789-09")]
[InlineData("52998224725")]
public void Deve_SerValido_Quando_CpfForCorreto(string cpf)
{
    CpfValidator.IsValid(cpf).ShouldBeTrue();
}
```

O que cobrem:

- Cada guarda dos construtores (`Claim`, `Policy`, `Policyholder`).
- Cada transição válida **e inválida** da máquina de estados do sinistro.
- Normalização e validação de CPF, e-mail e telefone (números locais e internacionais, DDD inexistente, ramal, dígitos de outros alfabetos).
- `MoneyLimits` (casas decimais e dígitos inteiros) e o saldo da cobertura em `Policy.RegisterClaim`.
- `BusinessClock`: às 00:00, 01:00 e 02:59 UTC de 11/03, ainda é 10/03 em Brasília; às 03:00 passa a ser 11/03.
- `FieldLimits` (tamanhos exatos no limite e um caractere acima).
- O formato da mensagem das exceções.

**`[Theory]` + `[InlineData]`** testam a mesma regra com várias entradas, sem duplicar o método.

---

## Testes de aplicação

Os casos de uso são testados com repositórios simulados. O foco é a **orquestração**: o caso de uso chamou a entidade certa? Confirmou a transação? **Não** confirmou quando houve erro?

```csharp
[Fact(DisplayName = nameof(Deve_LancarNaoEncontradoSemConfirmar_Quando_SinistroNaoExistir))]
[Trait("Application", "Claims - Approve")]
public async Task Deve_LancarNaoEncontradoSemConfirmar_Quando_SinistroNaoExistir()
{
    var (useCase, unitOfWork) = CreateUseCase();

    await Should.ThrowAsync<NotFoundException>(() => useCase.ExecuteAsync(Guid.NewGuid()));

    unitOfWork.Verify(work => work.CommitAsync(), Times.Never);
}
```

Como os casos de uso são `internal`, o projeto de aplicação declara:

```csharp
[assembly: InternalsVisibleTo("PolicyDesk.Application.Tests")]
```

As implementações continuam invisíveis para a API e para outros projetos, mas os testes conseguem instanciá-las diretamente.

---

## Testes de infraestrutura

Executam os repositórios contra um **PostgreSQL real**, criado pelo Testcontainers.

```csharp
public sealed class PostgreSqlInfrastructureFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _database = new PostgreSqlBuilder("postgres:16-alpine")
        .WithDatabase("policydesk_infrastructure_tests")
        .Build();

    public async Task InitializeAsync()
    {
        await _database.StartAsync();
        await using var dbContext = CreateDbContext();
        await dbContext.Database.MigrateAsync();   // aplica as migrations reais
    }

    internal async Task<PolicyDeskDbContext> CreateCleanDbContextAsync()
    {
        var dbContext = CreateDbContext();
        await dbContext.Database.ExecuteSqlRawAsync("TRUNCATE TABLE policies, policyholders CASCADE;");
        return dbContext;
    }
}
```

Pontos importantes:

- **As migrations reais são aplicadas.** Os testes validam o esquema que vai para produção, não um esquema gerado de outra forma.
- **`TRUNCATE ... CASCADE`** limpa o estado entre testes; o `CASCADE` alcança `claims` pela FK.
- O que só pode ser testado aqui: o `ON CONFLICT` do upsert, o índice parcial de e-mail, o filtro de soft delete, o `xmin`, a tradução de exceções do `UnitOfWork`, a validação de configuração na inicialização.

---

## Testes de integração da API

A aplicação inteira roda em memória com `WebApplicationFactory<Program>`, apontada para um PostgreSQL do Testcontainers:

```csharp
public class PolicyDeskApplicationFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");
        builder.ConfigureAppConfiguration((_, configuration) =>
            configuration.AddInMemoryCollection(new Dictionary<string, string?>
            {
                ["ConnectionStrings:DbConnection"] = _database.GetConnectionString()
            }));
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<TimeProvider>();
            services.AddSingleton<TimeProvider>(Clock);
        });
    }
}
```

Com o ambiente `Testing` (diferente de `Production`), o `Program.cs` aplica as migrations ao subir.

### Relógio controlado

A fábrica troca o `TimeProvider` por um `FakeTimeProvider` (`Clock`), iniciado em uma data fixa. Como o `BusinessClock` é calculado a partir dele, os testes escolhem a hora. As datas de referência ficam no `BusinessClockBuilder`:

```csharp
public static readonly DateTimeOffset DefaultUtcNow = new(2026, 3, 10, 15, 0, 0, TimeSpan.Zero);
public static readonly DateOnly DefaultToday = new(2026, 3, 10);
public static readonly DateTimeOffset LateEveningUtcNow = new(2026, 3, 11, 1, 0, 0, TimeSpan.Zero); // 22h de 10/03 em Brasília
```

Um teste que precisa da noite em Brasília avança o relógio da aplicação:

```csharp
Factory.Clock.AdjustTime(BusinessClockBuilder.LateEveningUtcNow);
```

É assim que os cenários de fuso horário viram testes reproduzíveis: às 22h em Brasília, um sinistro com data de amanhã é recusado e um segurado com apólice que termina hoje não pode ser inativado. Nenhum teste depende da hora em que roda, e as datas são fixas (`DateOnly`), não `DateTime.UtcNow.Date`.

A fábrica também fixa a cultura `pt-BR` nas threads de teste, para que as mensagens comparadas sejam sempre as mesmas, em qualquer máquina.

### Classes base em camadas

```mermaid
classDiagram
    BaseIntegrationTest <|-- PolicyholdersTestBase
    PolicyholdersTestBase <|-- PoliciesTestBase
    PoliciesTestBase <|-- ClaimsTestBase
    ClaimsTestBase <|-- ClaimWorkflowTests
    ClaimsTestBase <|-- ClaimConcurrencyTests

    class BaseIntegrationTest {
        +Post() Get() Put() Delete()
        +DbContext
    }
    class PoliciesTestBase {
        +RegisterPolicyForNewHolder()
    }
    class ClaimsTestBase {
        +RegisterClaimForNewPolicy()
        +FindClaim(id)
    }
```

Cada nível adiciona ajudantes para preparar o cenário **pela própria API**. Um teste de sinistro chama `RegisterClaimForNewPolicy()`, que cadastra um segurado, emite uma apólice e abre um sinistro, tudo via HTTP.

### Testes de concorrência

```csharp
var responses = await Task.WhenAll(
    Post($"/api/sinistros/{claim.Id}/aprovacao", new { }),
    Post($"/api/sinistros/{claim.Id}/negacao", new RequestDenyClaimJson { Motivo = "Not covered" }));

responses.Count(r => r.StatusCode == HttpStatusCode.NoContent).ShouldBe(1);
```

O teste **não** exige um status específico para a requisição perdedora: dependendo do momento, ela recebe `409` (as duas leram o mesmo estado e gravaram juntas) ou `400` (a outra já tinha gravado quando esta leu). O que o teste garante é a **invariante**: nunca as duas são aceitas.

### Substituindo serviços

```csharp
var client = Factory
    .WithWebHostBuilder(builder => builder.ConfigureTestServices(services =>
        services.AddScoped<IApproveClaimUseCase, ConflictingApproveClaimUseCase>()))
    .CreateClient();
```

Útil para forçar cenários difíceis de reproduzir, como um conflito garantido ou uma exceção inesperada (para testar o 500).

---

## Utilitários compartilhados (`CommonTestUtilities`)

| Pasta | Conteúdo | Padrão |
| --- | --- | --- |
| `Entities/` | `ClaimBuilder`, `PolicyBuilder`, `PolicyholderBuilder` | Test Data Builder, Object Mother |
| `Requests/` | `Request*JsonBuilder`, `CpfGenerator`, `BirthDateGenerator`, `PhoneGenerator` (números com DDDs válidos) | Test Data Builder |
| `Time/` | `BusinessClockBuilder` | Test Data Builder |
| `Repositories/` | `*RepositoryBuilder`, `UnitOfWorkBuilder` | Fluent Mock Builder |

Detalhes em [Design Patterns › Testes](Design-Patterns#test-data-builder).

---

## Executando

```bash
# Tudo (Docker precisa estar rodando)
dotnet test

# Só os testes rápidos, sem Docker
dotnet test tests/src/PolicyDesk.Domain.Tests
dotnet test tests/src/PolicyDesk.Application.Tests

# Por nome
dotnet test --filter "FullyQualifiedName~Concurrency"

# Por trait
dotnet test --filter "Application=Claims - Approve"

# Cobertura (gera coverage.cobertura.xml em TestResults/)
dotnet test --collect:"XPlat Code Coverage"
```

No CI, a cobertura é consolidada pelo ReportGenerator e aparece no resumo de cada execução do GitHub Actions (ver [CI/CD e Deploy](CI-CD-e-Deploy)). Para visualizar localmente em HTML:

```bash
dotnet tool install --global dotnet-reportgenerator-globaltool
reportgenerator -reports:"tests/**/coverage.cobertura.xml" -targetdir:coverage-report
```

---

## Checklist para um novo teste

- [ ] Está no projeto da camada que contém a lógica testada?
- [ ] O nome segue `Deve_..._Quando_...`?
- [ ] Tem `DisplayName` e `Trait`?
- [ ] Usa os builders, sobrescrevendo só o que importa?
- [ ] Nos casos de uso: verifica que o `CommitAsync` **não** é chamado nos caminhos de erro?
- [ ] Usa datas fixas e o `FakeTimeProvider`, em vez de `DateTime.UtcNow`?
- [ ] Testa o caminho feliz **e** cada caminho de erro relevante?
- [ ] Se depende de comportamento do banco, está em `Infrastructure.Tests` ou `Api.IntegrationTests`?
