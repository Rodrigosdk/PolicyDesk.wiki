# Estratégia de testes: confiança para mudar o código

> **Para quem é este artigo:** para quem vai escrever ou manter testes no PolicyDesk, e para quem quer aprender testes automatizados em .NET, de testes unitários a testes com banco de dados real.
>
> **Pré-requisitos:** C# básico. O [Modelo de Domínio](Modelo-de-Dominio) e a [Arquitetura](Arquitetura) ajudam a entender o que está sendo testado.
>
> **O que você vai aprender:** para que servem testes automatizados, a pirâmide de testes, as ferramentas usadas, como cada camada é testada, como testar com um PostgreSQL de verdade, como controlar o relógio e como medir a cobertura.

---

## Para que servem testes automatizados?

Um teste automatizado é um código que executa outro código e confere se o resultado é o esperado. Parece trabalho dobrado, mas ele resolve três problemas reais:

1. **Medo de mudar.** Sem testes, cada alteração pode quebrar algo em outro canto, e você só descobre em produção. Com uma boa suíte, você muda o código e, em segundos, sabe se quebrou algo.
2. **Documentação que não mente.** Um teste chamado `Deve_LancarRegra_Quando_SinistroNaoEstiverEmAnalise` descreve uma regra, e, ao contrário de um comentário, ele **falha** se a regra mudar.
3. **Design melhor.** Código difícil de testar costuma ser código mal dividido. Escrever testes força dependências claras e responsabilidades separadas.

O PolicyDesk tem **mais de 540 testes**, que rodam a cada pull request no CI.

---

## A pirâmide de testes

Nem todo teste custa igual. Um teste que verifica uma regra em uma classe isolada roda em microssegundos. Um teste que sobe a API, um banco de dados e faz uma requisição HTTP leva segundos. A **pirâmide de testes**, ideia popularizada por Mike Cohn, sugere: muitos testes baratos na base, poucos testes caros no topo.

```mermaid
flowchart TB
    subgraph P[" "]
        direction TB
        I["<b>Integração (API)</b><br/>113 testes · HTTP real + PostgreSQL real"]
        R["<b>Infraestrutura</b><br/>77 testes · repositórios + PostgreSQL real"]
        A["<b>Aplicação</b><br/>123 testes · casos de uso + dublês"]
        D["<b>Domínio</b><br/>229 testes · entidades e validadores puros"]
    end
    I --- R --- A --- D
```

| Projeto | O que testa | Depende de | Velocidade |
| --- | --- | --- | --- |
| `PolicyDesk.Domain.Tests` | Entidades, transições de estado, validadores, exceções | Nada | Milissegundos |
| `PolicyDesk.Application.Tests` | A orquestração dos casos de uso | Nada (usa dublês) | Milissegundos |
| `PolicyDesk.Infrastructure.Tests` | SQL, mapeamentos, filtros, upsert, paginação, check constraints, Unit of Work, configuração, hash de senha (Argon2) e geração de JWT | Docker (menos os testes de segurança) | Segundos |
| `PolicyDesk.Api.IntegrationTests` | Rotas, status HTTP, contrato de erro, idioma, concorrência, health check | Docker | Segundos |

A distribuição faz sentido: as regras de negócio, a parte mais importante e mais variada, ficam no domínio, onde os testes são mais baratos. Os testes caros cobrem só o que **não pode** ser testado de outra forma: SQL de verdade, índices, concorrência, o pipeline HTTP.

---

## As ferramentas

| Biblioteca | O que faz | Exemplo |
| --- | --- | --- |
| **xUnit** | O framework: descobre e executa os testes | `[Fact]`, `[Theory]` |
| **Shouldly** | Asserções que se leem como frases | `claim.Status.ShouldBe(ClaimStatus.Approved)` |
| **Moq** | Cria **dublês**: objetos falsos que imitam uma interface | Um repositório que "devolve" um sinistro sem banco |
| **Bogus** | Gera dados falsos realistas | Nomes, e-mails, valores |
| **Testcontainers** | Sobe um PostgreSQL descartável em Docker durante os testes | Um banco por classe de teste |
| **Microsoft.AspNetCore.Mvc.Testing** | Roda a API inteira em memória | `WebApplicationFactory<Program>` |
| **Microsoft.Extensions.Diagnostics.Testing** | Captura logs para conferir | `FakeLogger` |
| **Microsoft.Extensions.TimeProvider.Testing** | Um relógio controlado pelo teste | `FakeTimeProvider` |
| **coverlet.collector** | Mede quais linhas os testes executam | Relatório de cobertura |

### `[Fact]` e `[Theory]`

No xUnit, um `[Fact]` é um teste sem parâmetros: uma verdade que sempre vale. Um `[Theory]` é um teste com parâmetros, executado uma vez para cada conjunto de dados:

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

Esse único método vira três testes. Para testar a mesma regra com várias entradas, `[Theory]` evita copiar e colar.

---

## As convenções

### Nomes que contam a história

```
Deve_<ResultadoEsperado>_Quando_<Condição>
```

```
Deve_Aprovar_Quando_SinistroEstiverEmAnalise
Deve_LancarNaoEncontrado_Quando_SinistroNaoExistir
Deve_AceitarApenasUmaDecisao_Quando_AprovarENegarAoMesmoTempo
Deve_RetornarHealthy_Quando_BancoEstiverDisponivel
```

Quando um teste falha no CI, o nome sozinho já diz qual regra quebrou. O `DisplayName = nameof(...)` faz as ferramentas mostrarem exatamente esse nome.

Os sublinhados nos nomes de métodos violam uma regra de estilo do .NET (CA1707), que por isso é desligada **só** para a pasta de testes, no `.editorconfig`:

```ini
[tests/**.cs]
dotnet_diagnostic.CA1707.severity = none
```

### Traits: etiquetas para filtrar

```csharp
[Trait("Application", "Claims - Approve")]
[Trait("Integration", "Claims - Concorrência")]
```

Permitem rodar um grupo: `dotnet test --filter "Integration=Claims - Concorrência"`.

### Arrange, Act, Assert

Todo teste tem três blocos, separados por uma linha em branco:

```csharp
public async Task Deve_Aprovar_Quando_SinistroEstiverEmAnalise()
{
    var claim = ClaimBuilder.BuildWithStatus(ClaimStatus.InAnalysis);   // Arrange: prepare o cenário
    var useCase = CreateUseCase(claim);

    await useCase.ExecuteAsync(claim.Id);                               // Act: execute a ação

    claim.Status.ShouldBe(ClaimStatus.Approved);                        // Assert: confira o resultado
    claim.ApprovedAt.ShouldNotBeNull();
}
```

Com esse formato, qualquer pessoa encontra rapidamente o que está sendo testado (o *Act*, normalmente uma linha) e o que se espera.

### As pastas espelham o código

```
src/Backend/PolicyDesk.Application/Claims/Approve/ApproveClaimUseCase.cs
tests/src/PolicyDesk.Application.Tests/Claims/Approve/ApproveClaimUseCaseTests.cs
```

Para achar os testes de uma classe, basta seguir o mesmo caminho.

---

## Camada 1: testes de domínio

São os testes mais simples e mais numerosos: **sem dublês, sem banco, sem injeção de dependência**. Você cria o objeto e chama o método.

Um exemplo simplificado, no estilo dos testes de `ClaimsTests` (o teste real equivalente é `Deve_LancarExcecaoSemAlterar_Quando_AprovarSinistroForaDeAnalise`, que cobre todos os status de uma vez com `[Theory]`):

```csharp
[Fact]
public void Deve_LancarRegraDeNegocio_Quando_AprovarSinistroPendente()
{
    var claim = ClaimBuilder.Build();

    var exception = Should.Throw<DomainRuleException>(() => claim.Approve());

    exception.Message.ShouldBe(ResourcesMessageException.CLAIM_MUST_BE_IN_ANALYSIS_FOR_APPROVAL);
}
```

O que eles cobrem:

- Cada verificação dos métodos de fábrica (`Create`) de `Claim`, `Policy`, `Policyholder` e `User`, inclusive os limites de tamanho e de casas decimais.
- Cada transição válida **e cada transição inválida** da máquina de estados do sinistro.
- A validação e a normalização de CPF, e-mail e telefone, inclusive os casos difíceis: DDD inexistente, ramal, dígitos de outros alfabetos.
- `FieldLimits` (exatamente no limite e um caractere acima) e `MoneyLimits` (casas decimais e dígitos inteiros).
- O saldo da cobertura em `Policy.RegisterClaim`.
- O `BusinessClock`: à meia-noite, à 1h e às 2h59 em UTC do dia 11/03, ainda é dia 10/03 em Brasília; às 3h passa a ser dia 11.
- O formato da mensagem das exceções.

Essa é a camada que dá mais segurança por segundo de execução. Se uma regra de negócio pode ser testada aqui, ela **deve** ser testada aqui.

---

## Camada 2: testes de aplicação

Os casos de uso dependem de repositórios, que dependem de banco. Para testá-los sem banco, os repositórios são substituídos por **dublês** (*test doubles*), objetos falsos que imitam a interface.

O foco é a **orquestração**: o caso de uso buscou a entidade certa? Chamou o método certo? Lançou o erro certo quando algo estava errado, sem alterar a entidade?

```csharp
[Fact(DisplayName = nameof(Deve_LancarRegra_Quando_SinistroNaoEstiverEmAnalise))]
[Trait("Application", "Claims - Approve")]
public async Task Deve_LancarRegra_Quando_SinistroNaoEstiverEmAnalise()
{
    var claim = ClaimBuilder.Build();
    var useCase = CreateUseCase(claim);

    await useCase.ExecuteAsync(claim.Id).ShouldThrowAsync<DomainRuleException>();

    claim.Status.ShouldBe(ClaimStatus.Pending);
}

private static ApproveClaimUseCase CreateUseCase(Claim? claim = null)
{
    var claimsUpdateOnlyRepositoryBuilder = new ClaimsUpdateOnlyRepositoryBuilder();

    if (claim is not null)
        claimsUpdateOnlyRepositoryBuilder.GetByIdForUpdate(claim);

    return new ApproveClaimUseCase(
        claimsUpdateOnlyRepositoryBuilder.Build(),
        UnitOfWorkBuilder.Build(),
        LoggerBuilder.Build<ApproveClaimUseCase>());
}
```

Os dublês vêm dos builders do `CommonTestUtilities`: o teste diz só o que importa ("o repositório devolve este sinistro") e o resto já vem configurado. O `UnitOfWorkBuilder.Build()` devolve um `IUnitOfWork` que aceita o `CommitAsync` sem fazer nada.

> 💡 **Uma evolução possível.** Hoje os testes não conferem se o `CommitAsync` foi ou não chamado, porque o builder devolve só o objeto, e não o `Mock`. Expor o mock permitiria verificar `unitOfWork.Verify(work => work.CommitAsync(It.IsAny<CancellationToken>()), Times.Never)` nos caminhos de erro, o que pega um defeito sutil: um caso de uso que grava dados mesmo quando deveria ter abortado. Repare no `It.IsAny<CancellationToken>()`: como o parâmetro é opcional, escrever só `CommitAsync()` dentro da expressão do Moq não compila.

### Como os testes enxergam classes `internal`

Os casos de uso são `internal`: invisíveis fora do projeto `Application`. Para os testes conseguirem criá-los, o projeto declara:

```csharp
[assembly: InternalsVisibleTo("PolicyDesk.Application.Tests")]
```

A API e os outros projetos continuam sem enxergar as implementações; só o projeto de testes ganha acesso.

---

## Camada 3: testes de infraestrutura, com um banco de verdade

Algumas coisas **não podem** ser testadas com dublês: um `ON CONFLICT` do PostgreSQL, um índice parcial, a coluna `xmin`, uma check constraint. Um banco em memória não tem esses recursos, e um teste que passasse nele não provaria nada.

O **Testcontainers** resolve isso: ele sobe um PostgreSQL de verdade em um contêiner Docker, só para os testes, e o descarta no final.

```csharp
public sealed class PostgreSqlInfrastructureFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _database = new PostgreSqlBuilder("postgres:16-alpine")
        .WithDatabase("policydesk_infrastructure_tests")
        .WithUsername("policydesk")
        .WithPassword("test-password")
        .Build();

    public async Task InitializeAsync()
    {
        await _database.StartAsync();
        await using var dbContext = CreateDbContext();
        await dbContext.Database.MigrateAsync();
    }

    internal async Task<PolicyDeskDbContext> CreateCleanDbContextAsync()
    {
        var dbContext = CreateDbContext();
        await dbContext.Database.ExecuteSqlRawAsync(
            "TRUNCATE TABLE policies, policyholders CASCADE;");

        return dbContext;
    }
}
```

Como funciona:

- Uma **fixture** é um recurso compartilhado entre vários testes. Subir um contêiner leva alguns segundos, então ele sobe **uma vez por classe de teste** (`IClassFixture`), e não uma vez por teste.
- `IAsyncLifetime` dá ao xUnit os ganchos de início (`InitializeAsync`) e fim (`DisposeAsync`).
- **As migrations reais são aplicadas.** Os testes validam o esquema que vai para produção, e não um esquema gerado de outra forma.
- **Os testes de segurado, apólice e sinistro começam limpos.** O `CreateCleanDbContextAsync` roda um `TRUNCATE ... CASCADE`; o `CASCADE` alcança a tabela `claims` pela chave estrangeira. A tabela `users` não entra no `TRUNCATE`: os testes de usuário usam o `CreateDbContext()` e não dependem de banco vazio, porque cada um gera e-mails únicos.

O que só é testado aqui: o upsert com `ON CONFLICT`, o índice parcial de e-mail, o filtro de soft delete, a concorrência com `xmin`, as check constraints, a paginação, a tradução de exceções do `UnitOfWork` e a validação da configuração na subida.

---

## Camada 4: testes de integração da API

O topo da pirâmide: a aplicação **inteira**, de verdade, recebendo requisições HTTP. O `WebApplicationFactory<Program>` sobe a API em memória, sem abrir porta de rede, apontada para um PostgreSQL do Testcontainers:

```csharp
public class PolicyDeskApplicationFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");
        builder.ConfigureAppConfiguration((_, configuration) =>
        {
            configuration.AddInMemoryCollection(new Dictionary<string, string?>
            {
                ["ConnectionStrings:DbConnection"] = _database.GetConnectionString()
            });
            configuration.AddInMemoryCollection(JwtOptionsBuilder.Settings(Jwt));
        });
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<TimeProvider>();
            services.AddSingleton<TimeProvider>(Clock);
        });
    }
}
```

- O ambiente `Testing` não é `Production`, então o `Program.cs` aplica as migrations ao subir.
- A connection string é trocada pela do contêiner, e a seção `Jwt` recebe uma chave aleatória a cada execução.
- O relógio do sistema é trocado por um relógio controlado (veja abaixo).

A fábrica também fixa a cultura `pt-BR` nas threads de teste, para que as mensagens comparadas sejam sempre as mesmas, em qualquer máquina.

### Testando com um usuário autenticado

Todo endpoint de negócio exige token, e a API confere se o usuário do token existe e está ativo. Por isso a fábrica grava **um usuário de verdade** no banco, na primeira vez que precisa dele, e todo cliente criado por `CreateClient()` já sai com o token desse usuário:

```csharp
public Guid AuthenticatedUserId => _authenticatedUserId.Value;   // Lazy<Guid>: gravado uma vez por fábrica

public string CreateAccessToken(Guid? userId = null) =>
    new JwtAccessTokenGenerator(Options.Create(Jwt)).Generate(userId ?? AuthenticatedUserId);

protected override void ConfigureClient(HttpClient client)
{
    base.ConfigureClient(client);
    Authorize(client);   // Authorization: Bearer <token do usuário autenticado>
}
```

- Um teste comum não precisa pensar em autenticação: `Post`, `Get`, `Put` e `Delete` já vão com o token.
- Para testar o que acontece **sem** token, a classe base oferece `PostWithoutToken` e `GetWithoutToken`, que usam um cliente sem o cabeçalho.
- Para testar um token recusado, o teste gera o token que quiser: `Factory.CreateAccessToken(Guid.NewGuid())` (usuário inexistente), um gerador com outra chave, outro emissor ou outra audiência.
- Os testes de emissor e audiência usam a **chave certa**. Com outra chave, a assinatura já derrubaria o token, e o teste passaria mesmo com a validação de emissor desligada.
- Um teste que troca a connection string por um banco fora do ar precisa limpar o cabeçalho `Authorization`: com token, a autenticação tentaria consultar o usuário nesse banco.

### Classes base em camadas

Para testar um sinistro, é preciso antes ter um segurado e uma apólice. Para não repetir essa preparação em todo teste, as classes base acumulam ajudantes:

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

Um teste de sinistro chama `RegisterClaimForNewPolicy()`, que cadastra um segurado, emite uma apólice e abre um sinistro, **tudo pela própria API**, como um cliente real faria.

### Testando concorrência

Como testar que duas decisões simultâneas não são ambas aceitas? Disparando as duas ao mesmo tempo:

```csharp
var responses = await Task.WhenAll(
    Post($"/api/sinistros/{claim.Id}/aprovacao", new { }),
    Post($"/api/sinistros/{claim.Id}/negacao", new RequestDenyClaimJson { Motivo = "Not covered" }));

responses.Count(r => r.StatusCode == HttpStatusCode.NoContent).ShouldBe(1);
```

Repare que o teste **não exige** um status específico para a requisição que perde. Dependendo do momento exato, ela recebe `409` (as duas leram o mesmo estado e gravaram juntas) ou `400` (a outra já tinha gravado quando esta leu). O que o teste garante é a **regra**: nunca as duas são aceitas. Testes de concorrência que exigem uma ordem exata ficam instáveis ("flaky"), passando e falhando sem motivo aparente.

### Substituindo uma peça

Alguns cenários são difíceis de provocar de verdade, como um conflito garantido ou um erro inesperado. Para esses, o teste troca um serviço por uma versão "sabotada":

```csharp
var client = Factory
    .WithWebHostBuilder(builder => builder.ConfigureTestServices(services =>
        services.AddScoped<IApproveClaimUseCase, ConflictingApproveClaimUseCase>()))
    .CreateClient();
```

O `ClaimConcurrencyTests` usa essa técnica para forçar um conflito, e o `ErrorResponseTests` a usa (com um caso de uso que lança uma exceção) para provar que um erro inesperado vira um `500` com a mensagem genérica e o `traceId`.

---

## Controlando o tempo

Testes que dependem de `DateTime.Now` são um pesadelo: passam de dia e falham à noite, ou passam hoje e falham no ano que vem. O PolicyDesk evita isso com duas técnicas.

**1. Datas fixas.** Os testes nunca usam `DateTime.UtcNow.Date` como data de negócio. Eles usam datas de referência, definidas em um só lugar. O `DateTime.UtcNow` só aparece nos testes de entidade, para conferir com `ShouldBeInRange` que um carimbo como `CreatedAt` ou `ApprovedAt` foi gravado no instante da operação:

```csharp
public static class BusinessClockBuilder
{
    public static readonly DateTimeOffset DefaultUtcNow = new(2026, 3, 10, 15, 0, 0, TimeSpan.Zero);
    public static readonly DateOnly DefaultToday = new(2026, 3, 10);
    public static readonly DateTimeOffset LateEveningUtcNow = new(2026, 3, 11, 1, 0, 0, TimeSpan.Zero); // 22h de 10/03 em Brasília
}
```

**2. Um relógio controlado.** Como o sistema lê o tempo por um `TimeProvider` injetado (veja [Modelo de Domínio › BusinessClock](Modelo-de-Dominio#o-relógio-de-negócio-businessclock)), os testes de integração trocam o relógio real por um `FakeTimeProvider`, que começa em uma data fixa. Para testar o que acontece à noite em Brasília:

```csharp
Factory.Clock.AdjustTime(BusinessClockBuilder.LateEveningUtcNow);
```

É assim que cenários como "às 22h em Brasília, um sinistro com a data de amanhã é recusado" viram testes reproduzíveis, que dão o mesmo resultado a qualquer hora em que rodem.

---

## Utilitários compartilhados

O projeto `CommonTestUtilities` reúne o que todos os projetos de teste usam:

| Pasta | Conteúdo | Para quê |
| --- | --- | --- |
| `Entities/` | `ClaimBuilder`, `PolicyBuilder`, `PolicyholderBuilder`, `UserBuilder` | Criar entidades válidas com uma linha |
| `Requests/` | `Request*JsonBuilder` | Criar requisições válidas |
| `Generators/` | `CpfGenerator`, `BirthDateGenerator`, `PhoneGenerator`, `PasswordGenerator` | Gerar CPFs, datas, telefones e senhas que passam na validação |
| `Repositories/` | `*ReadOnlyRepositoryBuilder`, `*WriteOnlyRepositoryBuilder`, `*UpdateOnlyRepositoryBuilder` (por agregado) e `UnitOfWorkBuilder` | Configurar dublês de repositório de forma legível |
| `Loggers/` | `LoggerBuilder` | Um logger para os casos de uso (`LoggerBuilder.Build<T>()`) |
| `Security/` | `AccessTokenGeneratorBuilder`, `PasswordHashingBuilder`, `JwtOptionsBuilder` | Dublês do gerador de token e do hash de senha, e opções de JWT válidas (com emissor, audiência e chave configuráveis) |
| `Time/` | `BusinessClockBuilder` | As datas de referência |

A ideia central é o **Test Data Builder**: cada builder cria um objeto **válido** com valores padrão, e o teste sobrescreve **só o que importa para ele**. Um teste sobre o valor do sinistro escreve `RequestClaimJsonBuilder.Build(amount: 100)`, e não precisa se preocupar com descrição e data. Assim, cada teste mostra só o que é relevante. Detalhes em [Design Patterns › Test Data Builder](Design-Patterns#test-data-builder).

---

## Rodando os testes

```bash
# Todos (o Docker precisa estar rodando)
dotnet test

# Só os rápidos, sem Docker
dotnet test tests/src/PolicyDesk.Domain.Tests
dotnet test tests/src/PolicyDesk.Application.Tests

# Pelo nome
dotnet test --filter "FullyQualifiedName~Concurrency"

# Por etiqueta
dotnet test --filter "Application=Claims - Approve"
```

---

## Cobertura de código

**Cobertura** é a porcentagem do código que os testes executam. Ela é medida pelo **coverlet**, presente nos quatro projetos de teste.

```bash
dotnet test --collect:"XPlat Code Coverage"
```

Cada projeto gera um arquivo `coverage.cobertura.xml` em `TestResults/`. Para ver um relatório em HTML:

```bash
dotnet tool install --global dotnet-reportgenerator-globaltool
reportgenerator -reports:"tests/**/coverage.cobertura.xml" -targetdir:coverage-report
```

No CI, o mesmo relatório é gerado automaticamente: a tabela aparece no resumo de cada execução do GitHub Actions, e o HTML completo fica no artefato `test-results`. Veja [CI/CD e Deploy](CI-CD-e-Deploy#ci-ciyml).

Os números de referência, por camada:

| Assembly | Linhas cobertas |
| --- | --- |
| Domain | 100% |
| Communication | 100% |
| Application | 98% |
| Infrastructure | 97,9% |
| Exception | 92,1% |
| Api | 54,4% |
| **Total** | **83,6%** |

### Como interpretar a cobertura

Cobertura é um bom **alarme**, mas um péssimo **objetivo**:

- **Baixa cobertura** mostra código que nenhum teste executa. Isso vale investigar.
- **Alta cobertura não prova que os testes são bons.** Um teste que chama um método sem conferir nada aumenta a cobertura e não protege nada.
- **A Api tem cobertura menor** porque inclui código gerado pelo compilador (logs, expressões regulares, OpenAPI) e caminhos que os testes não ligam, como o Swagger.

Use a cobertura para encontrar regras sem teste, e não como meta a ser batida.

---

## Checklist para um novo teste

- [ ] Está no projeto da camada que contém a lógica testada? (Regra de negócio → Domain.Tests.)
- [ ] O nome segue `Deve_..._Quando_...`?
- [ ] Tem `DisplayName` e `Trait`?
- [ ] Usa os builders, sobrescrevendo só o que importa?
- [ ] Nos caminhos de erro, confere a exceção **e** que a entidade não foi alterada?
- [ ] Testa o caminho feliz **e** cada caminho de erro relevante?
- [ ] Usa datas fixas e o `FakeTimeProvider` para as datas de negócio, em vez de `DateTime.UtcNow`?
- [ ] Se depende de comportamento do banco, está em `Infrastructure.Tests` ou `Api.IntegrationTests`?

---

## Resumo

- Testes dão **confiança para mudar**, documentam regras e melhoram o design.
- A **pirâmide**: muitos testes de domínio (baratos), poucos testes de integração (caros).
- Casos de uso são testados com **dublês**, com foco na orquestração e no "não alterou nada quando deu erro".
- O **Testcontainers** dá um PostgreSQL de verdade para o que só um banco real prova.
- O **relógio é controlado** pelo teste; nenhuma data depende do dia em que o teste roda.
- **Builders** deixam cada teste mostrar só o que importa.

## Para aprofundar

- *Unit Testing: Principles, Practices, and Patterns*, Vladimir Khorikov.
- *Growing Object-Oriented Software, Guided by Tests*, Steve Freeman e Nat Pryce.
- "The Practical Test Pyramid", artigo de Ham Vocke no site de Martin Fowler.
- Documentação do Testcontainers para .NET.
- Próximo artigo sugerido: [Tutorial: Nova Funcionalidade](Tutorial-Nova-Funcionalidade).
