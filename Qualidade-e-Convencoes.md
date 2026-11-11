# Qualidade e Convenções

Esta página reúne as regras que mantêm o código consistente, a maioria delas **verificada automaticamente no build**.

---

## Configuração global do build

`Directory.Build.props`, na raiz, vale para **todos** os projetos da solução:

```xml
<PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

| Configuração | Efeito |
| --- | --- |
| `Nullable` | O compilador acompanha o que pode ser `null`. `Claim?` deixa explícito que `GetByIdAsync` pode não encontrar nada |
| `AnalysisLevel = latest-recommended` | Ativa o conjunto recomendado de regras dos analisadores do .NET (CA*) |
| `EnforceCodeStyleInBuild` | As regras de estilo do `.editorconfig` (IDE*) também rodam no `dotnet build`, não só na IDE |
| `TreatWarningsAsErrors` | Qualquer aviso **quebra o build**. Não existe "depois eu arrumo" |

Ativar os analisadores exigiu alguns ajustes no código, que mostram o tipo de problema que eles apontam:

| Regra | Ajuste feito |
| --- | --- |
| CA1305 | `string.Format` passou a receber `CultureInfo.CurrentCulture` explicitamente em `FieldLimits` |
| CA1824 | `NeutralLanguage` declarado como `pt-BR` no projeto de exceções |

O SDK é fixado pelo `global.json` (`10.0.100` com `rollForward: latestFeature`), então a máquina local e o CI compilam com a mesma versão principal e as mesmas regras de análise.

**Por que tratar avisos como erros?** Em projetos que toleram avisos, eles se acumulam até ninguém mais lê-los, e um aviso importante (um `null` possível, um `await` esquecido) se perde no meio de 300 irrelevantes. Com zero avisos como regra, cada novo aviso é notado.

---

## Gerenciamento central de pacotes

`Directory.Packages.props` define a versão de **todos** os pacotes NuGet em um só lugar:

```xml
<PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
</PropertyGroup>

<ItemGroup Label="Aplicação">
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="10.0.14" />
    <!-- ... -->
</ItemGroup>
```

Nos `.csproj`, os pacotes aparecem **sem versão**:

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore" />
```

Isso impede que dois projetos usem versões diferentes do mesmo pacote e transforma uma atualização em uma alteração de uma linha.

---

## `.editorconfig`

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space

[*.cs]
indent_size = 4
csharp_style_namespace_declarations = file_scoped:warning
dotnet_sort_system_directives_first = true
dotnet_diagnostic.CA1863.severity = none

[tests/**.cs]
dotnet_diagnostic.CA1707.severity = none

[**/Migrations/*.cs]
generated_code = true
```

| Regra | Motivo |
| --- | --- |
| `end_of_line = lf` | Evita diffs falsos entre Windows e Linux |
| `file_scoped` como **warning** | Com `TreatWarningsAsErrors`, namespaces com chaves quebram o build. Um nível de indentação a menos em todo arquivo |
| `CA1863` desligada | A regra sugere cachear `CompositeFormat` para `string.Format`. Nas mensagens de erro, que são raras, o ganho não compensa a complexidade |
| `CA1707` desligada só em testes | Permite `Deve_X_Quando_Y` nos testes sem afrouxar a regra no código de produção |
| `generated_code` nas migrations | Os analisadores não cobram estilo de código gerado pelo EF |

---

## Convenções de código

### Nomes

| Elemento | Convenção | Exemplo |
| --- | --- | --- |
| Caso de uso | `<Verbo><Agregado>UseCase` | `ApproveClaimUseCase` |
| Interface de caso de uso | `I` + nome | `IApproveClaimUseCase` |
| Repositório | `I<Agregado>{ReadOnly\|WriteOnly\|UpdateOnly}Repository` | `IClaimsReadOnlyRepository` |
| Request | `Request<Recurso>Json` | `RequestClaimJson` |
| Response | `Response<Recurso>Json` | `ResponseClaimJson` |
| Mapeamento EF | `<Entidade>Map` | `ClaimMap` |
| Teste | `Deve_<Resultado>_Quando_<Condição>` | `Deve_AprovarEConfirmar_Quando_SinistroEstiverEmAnalise` |
| Entidade | singular | `Policyholder`, `Policy`, `Claim` |
| Busca para alterar | sufixo `ForUpdate` | `GetByIdForUpdateAsync` |
| Método assíncrono | sufixo `Async` (exceto actions de controller) | `ExecuteAsync`, `CommitAsync` |
| Contrato da API | propriedades em português | `ValorCobertura`, `DataOcorrencia` |
| Enum do contrato | nome em português, sem valores numéricos | `StatusSinistro.EmAnalise` |

### Visibilidade

A regra é **o mínimo necessário**:

| Tipo | Visibilidade | Motivo |
| --- | --- | --- |
| Interfaces de casos de uso e repositórios | `public` | São os contratos entre camadas |
| Implementações de casos de uso | `internal` | Só o contêiner de DI as instancia |
| Repositórios, `DbContext`, `UnitOfWork`, mapeamentos | `internal` | Detalhes da infraestrutura |
| Repositórios | `sealed` | Não foram projetados para herança |

Os testes acessam os tipos `internal` via `InternalsVisibleTo`.

### Recursos modernos de C# usados

| Recurso | Versão | Exemplo |
| --- | --- | --- |
| Primary constructors | C# 12 | `class ApproveClaimUseCase(IClaimsUpdateOnlyRepository repo, ...)` |
| Collection expressions | C# 12 | `[domainRuleException.Message]`, `IgnoreQueryFilters([ActiveFilter])` |
| Raw string literals | C# 11 | O SQL do upsert entre `"""` |
| File-scoped namespaces | C# 10 | `namespace PolicyDesk.Domain.Entities;` |
| Pattern matching com propriedades | C# 8+ | `exception is PostgresException { SqlState: ..., ConstraintName: ... }` |
| `throw` como expressão | C# 7 | `?? throw new NotFoundException(...)` |
| Source generators | .NET 6+ | `[LoggerMessage]`, `[GeneratedRegex]` |
| `DateOnly` | .NET 6+ | `BirthDate`, `StartDate`, `OccurredOn` |
| `TimeProvider` | .NET 8+ | `BusinessClock` recebe o relógio por injeção |

### Comentários

Comentários explicam **por quê**, nunca **o quê**. O código já diz o que faz; o comentário registra a decisão que não é óbvia:

```csharp
// Usado pelo EF Core ao carregar do banco: não reaplica as regras de criação
private Claim() { }
```

```csharp
// Gravado no OnStarting: o tratamento de exceções limpa os cabeçalhos antes de escrever o erro
```

```csharp
// PostConfigure: o AddControllers() registra a fábrica padrão e sobrescreveria um Configure comum.
```

---

## Convenções de Git

- **Mensagens de commit em português**, com uma linha só, no infinitivo, dizendo o que a mudança faz:

  ```
  Usar o fuso horário de negócio nas regras de data e guardar as datas como DateOnly (#16)
  Adicionar o pipeline de CI/CD com deploy no Azure App Service F1
  ```

  Os pull requests entram com *squash*, e o número do PR fica no fim da mensagem. O detalhe (o que mudou, o que exige atenção, como testar) vai na descrição do PR, não no commit.

- **Branches**: o trabalho acontece em `feature/<nome>`, integrado em `developer` via pull request; `main` recebe as versões estáveis.

---

## Segurança e privacidade

| Prática | Onde |
| --- | --- |
| Sem dados pessoais nos logs (LGPD) | `ObservabilitySetup` (HTTP logging restrito), catálogos de log |
| Sem detalhes de exceção na resposta | `ExceptionFilter` (`default`) |
| Segredos fora do código | User Secrets em desenvolvimento, variáveis de ambiente no Docker, App Settings e secrets do environment `production` no deploy |
| Deploy sem senha guardada | Login OIDC na Azure, com permissão só sobre o Web App |
| Pacotes vulneráveis bloqueiam o CI | `dotnet list package --vulnerable` no `ci.yml` |
| Análise estática de segurança | CodeQL em PRs, pushes e semanalmente |
| Dependências atualizadas | Dependabot (NuGet, Actions, Docker) |
| Contêiner sem root | `USER $APP_UID` no `docker/Dockerfile` |
| Banco só com TLS | `SSL Mode=Require` na connection string de produção |
| Limite de tamanho do corpo | 64 KB no Kestrel |
| SQL parametrizado | `SqlQuery` com string interpolada |
| Proteção contra *mass assignment* | DTOs separados das entidades |
| Migrations fora da aplicação em produção | `Program.cs` e o bundle aplicado pelo pipeline |

---

## Docker

Os arquivos ficam em `docker/`: `Dockerfile`, `Dockerfile.dockerignore`, `compose.yml` (API e banco) e `compose.dev.yml` (Aspire Dashboard e pgAdmin).

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish src/Backend/PolicyDesk.Api/PolicyDesk.Api.csproj \
    --configuration Release --output /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
USER $APP_UID
ENTRYPOINT ["dotnet", "PolicyDesk.Api.dll"]
```

| Técnica | Benefício |
| --- | --- |
| **Multi-stage build** | A imagem final só tem o runtime ASP.NET e os binários, sem SDK nem código-fonte. Menor e com menos superfície de ataque |
| `USER $APP_UID` | Usuário não-root, pré-criado nas imagens oficiais do .NET 8+ |
| Porta 8080 | Portas acima de 1024 não exigem privilégios de root |
| `UseAppHost=false` | Dispensa o executável nativo; a imagem já tem o `dotnet` |
| `Dockerfile.dockerignore` | Exclui `bin/`, `obj/` e outros artefatos do contexto de build. O nome `<Dockerfile>.dockerignore` faz o Docker usá-lo só com esse Dockerfile |

A imagem Docker serve para rodar localmente. Em produção, o pipeline publica o pacote da API direto no App Service, sem contêiner (ver [CI/CD e Deploy](CI-CD-e-Deploy)).

---

## Verificação automática

Tudo o que esta página descreve é conferido a cada pull request pelo GitHub Actions:

| Verificação | Ferramenta |
| --- | --- |
| Build sem avisos, com analisadores e estilo | `dotnet build -c Release` |
| Todos os testes, inclusive com PostgreSQL real | `dotnet test` + Testcontainers |
| Pacotes com vulnerabilidade conhecida | `dotnet list package --vulnerable --include-transitive` |
| Vulnerabilidades no código | CodeQL (`security-and-quality`) |

Detalhes em [CI/CD e Deploy](CI-CD-e-Deploy).
