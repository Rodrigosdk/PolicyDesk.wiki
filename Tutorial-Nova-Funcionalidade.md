# Tutorial: Nova Funcionalidade

Este tutorial implementa uma funcionalidade nova **atravessando todas as camadas**, na mesma ordem e com os mesmos padrões do restante do código. É o melhor jeito de fixar o que as outras páginas explicam.

> ⚠️ Esta funcionalidade **não existe** no código. É um exercício. Faça em uma branch própria.

---

## O requisito

> **Reabrir sinistro negado.** Um sinistro negado pode ser reaberto para nova análise, desde que seja informada uma justificativa. Ao reabrir, o sinistro volta para `InAnalysis` e o motivo da negação anterior é apagado.

Endpoint desejado:

```
POST /api/sinistros/{id}/reabertura
{ "justificativa": "Documentação complementar enviada pelo segurado." }
```

| Resposta | Quando |
| --- | --- |
| `204` | Reaberto |
| `400` | Justificativa vazia ou sinistro não está negado |
| `404` | Sinistro inexistente |
| `409` | Conflito de concorrência |

---

## Visão geral dos passos

```mermaid
flowchart LR
    A[1. Teste de domínio] --> B[2. Entidade]
    B --> C[3. Mensagens]
    C --> D[4. Request DTO]
    D --> E[5. Teste de aplicação]
    E --> F[6. Caso de uso]
    F --> G[7. Registro na DI]
    G --> H[8. Log]
    H --> I[9. Controller]
    I --> J[10. Teste de integração]
```

A ordem vai **de dentro para fora**, seguindo a regra de dependência: primeiro o domínio, que não depende de nada; por último a API.

---

## Passo 1 — Teste de domínio (comece pelo teste)

`tests/src/PolicyDesk.Domain.Tests/Entities/ClaimsTests.cs`

```csharp
[Fact(DisplayName = nameof(Deve_VoltarParaAnalise_Quando_ReabrirSinistroNegado))]
[Trait("Domain", "Claims - Reopen")]
public void Deve_VoltarParaAnalise_Quando_ReabrirSinistroNegado()
{
    var claim = ClaimBuilder.BuildWithStatus(ClaimStatus.Denied);

    claim.Reopen();

    claim.Status.ShouldBe(ClaimStatus.InAnalysis);
    claim.DenialReason.ShouldBeNull();
    claim.UpdatedAt.ShouldNotBeNull();
}

[Theory(DisplayName = nameof(Deve_LancarRegraDeDominio_Quando_ReabrirSinistroNaoNegado))]
[Trait("Domain", "Claims - Reopen")]
[InlineData(ClaimStatus.Pending)]
[InlineData(ClaimStatus.InAnalysis)]
[InlineData(ClaimStatus.Approved)]
[InlineData(ClaimStatus.Paid)]
public void Deve_LancarRegraDeDominio_Quando_ReabrirSinistroNaoNegado(ClaimStatus status)
{
    var claim = ClaimBuilder.BuildWithStatus(status);

    Should.Throw<DomainRuleException>(() => claim.Reopen());
}
```

O código não compila ainda, porque `Reopen()` não existe. Isso é esperado no ciclo **Red → Green → Refactor** do TDD.

> 💡 Repare que o `Object Mother` (`BuildWithStatus`) leva o sinistro até `Denied` passando pelas transições reais. Você não precisa (e não consegue) forçar o status.

---

## Passo 2 — Comportamento na entidade

`src/Backend/PolicyDesk.Domain/Entities/Claim.cs`

```csharp
public void Reopen()
{
    EnsureStatus(ClaimStatus.Denied, ResourcesMessageException.CLAIM_MUST_BE_DENIED_FOR_REOPENING);

    Status = ClaimStatus.InAnalysis;
    DenialReason = null;
    UpdatedAt = DateTime.UtcNow;
}
```

**Decisão de design:** a justificativa é validada aqui? Ela não é guardada na entidade (o requisito não pede histórico), então a validação pode ficar só na aplicação. Se o requisito mudasse para "guardar a justificativa", ela viraria parâmetro de `Reopen(string justification)` e seria validada aqui também, como acontece em `Deny(reason)`.

**Atualize o diagrama de estados** na página [Visão Geral do Negócio](Visao-Geral-do-Negocio): `Denied --> InAnalysis: Reopen()`.

---

## Passo 3 — Mensagens

`src/Shared/PolicyDesk.Exception/ResourcesMessageException.resx`

```xml
<data name="CLAIM_MUST_BE_DENIED_FOR_REOPENING" xml:space="preserve">
    <value>Somente sinistros negados podem ser reabertos.</value>
</data>
<data name="CLAIM_REOPEN_JUSTIFICATION_REQUIRED" xml:space="preserve">
    <value>A justificativa da reabertura é obrigatória.</value>
</data>
```

E as mesmas chaves em inglês, em `ResourcesMessageException.en.resx`:

```xml
<data name="CLAIM_MUST_BE_DENIED_FOR_REOPENING" xml:space="preserve">
    <value>Only denied claims can be reopened.</value>
</data>
<data name="CLAIM_REOPEN_JUSTIFICATION_REQUIRED" xml:space="preserve">
    <value>The reopening justification is required.</value>
</data>
```

Se a chave faltar no arquivo em inglês, nada quebra: quem pedir `Accept-Language: en` recebe o texto em português. Por isso vale conferir os dois arquivos.

A IDE regenera o `ResourcesMessageException.Designer.cs`. Agora os testes do passo 1 devem passar.

```bash
dotnet test tests/src/PolicyDesk.Domain.Tests --filter "Domain=Claims - Reopen"
```

---

## Passo 4 — DTO de entrada

`src/Shared/PolicyDesk.Communication/Requests/RequestReopenClaimJson.cs`

```csharp
namespace PolicyDesk.Communication.Requests;

public class RequestReopenClaimJson
{
    public string Justificativa { get; set; } = string.Empty;
}
```

---

## Passo 5 — Teste do caso de uso

`tests/src/PolicyDesk.Application.Tests/Claims/Reopen/ReopenClaimUseCaseTests.cs`

```csharp
public class ReopenClaimUseCaseTests
{
    [Fact(DisplayName = nameof(Deve_ReabrirEConfirmar_Quando_SinistroEstiverNegado))]
    [Trait("Application", "Claims - Reopen")]
    public async Task Deve_ReabrirEConfirmar_Quando_SinistroEstiverNegado()
    {
        var claim = ClaimBuilder.BuildWithStatus(ClaimStatus.Denied);
        var (useCase, unitOfWork) = CreateUseCase(claim);

        await useCase.ExecuteAsync(claim.Id, new RequestReopenClaimJson { Justificativa = "Novos documentos" });

        claim.Status.ShouldBe(ClaimStatus.InAnalysis);
        unitOfWork.Verify(work => work.CommitAsync(), Times.Once);
    }

    [Fact(DisplayName = nameof(Deve_LancarValidacaoSemConfirmar_Quando_JustificativaForVazia))]
    [Trait("Application", "Claims - Reopen")]
    public async Task Deve_LancarValidacaoSemConfirmar_Quando_JustificativaForVazia()
    {
        var claim = ClaimBuilder.BuildWithStatus(ClaimStatus.Denied);
        var (useCase, unitOfWork) = CreateUseCase(claim);

        await Should.ThrowAsync<ErrorOnValidationException>(() =>
            useCase.ExecuteAsync(claim.Id, new RequestReopenClaimJson { Justificativa = "  " }));

        unitOfWork.Verify(work => work.CommitAsync(), Times.Never);
    }

    [Fact(DisplayName = nameof(Deve_LancarNaoEncontradoSemConfirmar_Quando_SinistroNaoExistir))]
    [Trait("Application", "Claims - Reopen")]
    public async Task Deve_LancarNaoEncontradoSemConfirmar_Quando_SinistroNaoExistir()
    {
        var (useCase, unitOfWork) = CreateUseCase();

        await Should.ThrowAsync<NotFoundException>(() =>
            useCase.ExecuteAsync(Guid.NewGuid(), new RequestReopenClaimJson { Justificativa = "x" }));

        unitOfWork.Verify(work => work.CommitAsync(), Times.Never);
    }

    private static (ReopenClaimUseCase, Mock<IUnitOfWork>) CreateUseCase(Claim? claim = null)
    {
        var repositoryBuilder = new ClaimsUpdateOnlyRepositoryBuilder();
        if (claim is not null)
            repositoryBuilder.GetByIdForUpdate(claim);

        var unitOfWork = UnitOfWorkBuilder.Build();
        var useCase = new ReopenClaimUseCase(
            repositoryBuilder.Build(),
            unitOfWork.Object,
            NullLogger<ReopenClaimUseCase>.Instance);

        return (useCase, unitOfWork);
    }
}
```

---

## Passo 6 — Caso de uso

`src/Backend/PolicyDesk.Application/Claims/Reopen/IReopenClaimUseCase.cs`

```csharp
namespace PolicyDesk.Application.Claims.Reopen;

public interface IReopenClaimUseCase
{
    Task ExecuteAsync(Guid claimId, RequestReopenClaimJson request, CancellationToken cancellationToken = default);
}
```

`src/Backend/PolicyDesk.Application/Claims/Reopen/ReopenClaimUseCase.cs`

```csharp
namespace PolicyDesk.Application.Claims.Reopen;

internal class ReopenClaimUseCase(
    IClaimsUpdateOnlyRepository claimsUpdateOnlyRepository,
    IUnitOfWork unitOfWork,
    ILogger<ReopenClaimUseCase> logger) : IReopenClaimUseCase
{
    public async Task ExecuteAsync(Guid claimId, RequestReopenClaimJson request, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(request.Justificativa))
            throw new ErrorOnValidationException(ResourcesMessageException.CLAIM_REOPEN_JUSTIFICATION_REQUIRED);

        var claim = await claimsUpdateOnlyRepository.GetByIdForUpdateAsync(claimId, cancellationToken)
                    ?? throw new NotFoundException(ResourcesMessageException.CLAIM_NOT_FOUND);

        claim.Reopen();
        await unitOfWork.CommitAsync(cancellationToken);
        logger.ClaimReopened(claim.Id);
    }
}
```

Confira o roteiro: **validar → carregar → delegar → confirmar → logar**. Ele é idêntico ao de `DenyClaimUseCase`. Consistência é uma forma de documentação.

Perguntas para refletir:

- Por que `IClaimsUpdateOnlyRepository` e não `IClaimsReadOnlyRepository`? *(A entidade precisa estar rastreada para o `Commit` gerar o `UPDATE`.)*
- Por que a classe é `internal`? *(Ninguém fora do assembly deve instanciá-la; o acesso é pela interface.)*
- O que protege contra dois analistas reabrindo e aprovando ao mesmo tempo? *(O `xmin` do sinistro; um deles recebe 409.)*

---

## Passo 7 — Registro na injeção de dependência

`src/Backend/PolicyDesk.Application/DependencyInjectionExtension.cs`

```csharp
// Claims
services.AddScoped<IReopenClaimUseCase, ReopenClaimUseCase>();
```

Esquecer este passo resulta em erro **na primeira requisição** ao endpoint (`Unable to resolve service`). O teste de integração do passo 10 pega isso.

---

## Passo 8 — Evento de log

`src/Backend/PolicyDesk.Application/Logging/ApplicationLogs.cs`

```csharp
[LoggerMessage(EventId = 1006, Level = LogLevel.Information, Message = "Sinistro {ClaimId} reaberto")]
public static partial void ClaimReopened(this ILogger logger, Guid claimId);
```

O EventId segue a faixa `1xxx` dos sinistros, no próximo número livre. Nada de dados pessoais, e **a justificativa não vai para o log**: é texto livre e pode conter qualquer coisa digitada pelo usuário.

---

## Passo 9 — Endpoint

`src/Backend/PolicyDesk.Api/Controllers/ClaimsController.cs`

```csharp
[HttpPost("sinistros/{id:guid}/reabertura")]
[ProducesResponseType(StatusCodes.Status204NoContent)]
public async Task<IActionResult> Reopen(
    [FromRoute] Guid id,
    [FromBody] RequestReopenClaimJson request,
    [FromServices] IReopenClaimUseCase useCase,
    CancellationToken cancellationToken)
{
    await useCase.ExecuteAsync(id, request, cancellationToken);
    return NoContent();
}
```

O controller não tem `try/catch`, não valida nada e não conhece regras. Erros viram respostas HTTP no `ExceptionFilter`.

**Por que `POST /reabertura` e não `PATCH` com `{ "status": "InAnalysis" }`?** A API modela **ações de negócio** como sub-recursos (`/analise`, `/aprovacao`, `/pagamento`). Um `PATCH` no status exporia a máquina de estados ao cliente e misturaria transições com regras diferentes em um só endpoint.

---

## Passo 10 — Teste de integração

`tests/src/PolicyDesk.Api.IntegrationTests/Claims/Workflow/ClaimWorkflowTests.cs`

```csharp
[Fact(DisplayName = nameof(Deve_PermitirNovaAprovacao_Quando_SinistroNegadoForReaberto))]
[Trait("Integration", "Claims - Workflow")]
public async Task Deve_PermitirNovaAprovacao_Quando_SinistroNegadoForReaberto()
{
    var claim = await RegisterClaimForNewPolicy();
    await Post($"/api/sinistros/{claim.Id}/analise", new { });
    await Post($"/api/sinistros/{claim.Id}/negacao", new RequestDenyClaimJson { Motivo = "Faltam documentos" });

    var reopen = await Post($"/api/sinistros/{claim.Id}/reabertura",
        new RequestReopenClaimJson { Justificativa = "Documentos enviados" });
    var approve = await Post($"/api/sinistros/{claim.Id}/aprovacao", new { });

    reopen.StatusCode.ShouldBe(HttpStatusCode.NoContent);
    approve.StatusCode.ShouldBe(HttpStatusCode.NoContent);
    var saved = await FindClaim(claim.Id);
    saved.Status.ShouldBe(ClaimStatus.Approved);
    saved.DenialReason.ShouldBeNull();
}
```

Este teste exercita **tudo junto**: roteamento, desserialização, DI, caso de uso, entidade, EF Core, PostgreSQL.

---

## Checklist final

- [ ] Testes de domínio, aplicação e integração passando
- [ ] `dotnet build` sem avisos
- [ ] Nova regra na tabela de [Visão Geral do Negócio](Visao-Geral-do-Negocio)
- [ ] Diagrama de estados atualizado
- [ ] Endpoint documentado na [Referência da API](Referencia-da-API)
- [ ] Mensagens na tabela de [Tratamento de Erros](Tratamento-de-Erros)
- [ ] Evento de log na tabela de [Observabilidade](Observabilidade)
- [ ] Mensagens nos dois `.resx` (português e inglês)
- [ ] CI verde no pull request (build, testes e CodeQL)

---

## Desafios extras

Em ordem crescente de dificuldade:

1. **Histórico de reaberturas.** Guarde a justificativa e a data de cada reabertura. Isso exige uma nova entidade (ou um *owned type*), uma migration e uma decisão: o histórico faz parte do agregado `Claim`?
2. **Limite de reaberturas.** Um sinistro só pode ser reaberto duas vezes. Onde mora essa regra?
3. **Saldo da cobertura na reabertura.** Um sinistro negado não conta no saldo da cobertura. Ao reabri-lo, ele volta a contar. Se outro sinistro já usou esse saldo, a reabertura estouraria a cobertura. Mova a regra para que `ReopenClaimUseCase` também chame `policy.RegisterClaim(...)` e escreva o teste que prova o `400`.
4. **ETag e `If-Match`.** Exponha a versão (`xmin`) como `ETag` no `GET` e exija `If-Match` nas transições, respondendo `412 Precondition Failed` quando divergir.
5. **Paginação por cursor.** Troque a paginação por offset de `GET /api/apolices` por uma paginação *keyset* (`?depois=<id>`). O que muda na ordenação e no contrato de resposta?
6. **Value Object `Cpf`.** Substitua `string Cpf` por um tipo próprio e ajuste o mapeamento com `HasConversion`.
7. **Pagamento parcial.** Permita pagar um sinistro aprovado em parcelas até o valor total. Que novos estados e entidades isso exige?
