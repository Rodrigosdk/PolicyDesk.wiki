# Tratamento de Erros

O PolicyDesk tem **um único formato de erro** para toda a API, uma hierarquia de exceções que expressa o significado do erro e um ponto central que traduz esse significado em HTTP.

---

## O contrato

Toda resposta de erro é um **ProblemDetails** ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) com duas extensões: `errors` e `traceId`.

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json
X-Trace-Id: 4bf92f3577b34da6a3ce929d0e0e4736

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Bad Request",
  "status": 400,
  "instance": "/api/apolices",
  "errors": [
    "A descrição é obrigatória.",
    "O valor da cobertura deve ser maior que zero."
  ],
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

| Campo | Descrição |
| --- | --- |
| `type` | URI da seção da RFC 9110 correspondente ao status |
| `title` | Nome do status HTTP |
| `status` | Código HTTP (repetido no corpo para clientes que perdem o cabeçalho) |
| `instance` | Caminho da requisição que falhou |
| `errors` | **Sempre uma lista de strings** com mensagens prontas para exibir ao usuário |
| `traceId` | Identificador da requisição, igual ao cabeçalho `X-Trace-Id` |

**Garantia para o cliente**: `errors` está presente em **todas** as respostas de erro, sempre como lista. Isso vale também para erros gerados pelo framework, como rota inexistente (404), método não permitido (405) e content-type não suportado (415).

---

## A hierarquia de exceções

Projeto `src/Shared/PolicyDesk.Exception`.

```mermaid
classDiagram
    direction TB
    class Exception
    class PolicyDeskException {
        <<abstract>>
    }
    class ErrorOnValidationException {
        +GetErrors() List~string~
    }
    class DomainRuleException
    class NotFoundException
    class ConflictException

    Exception <|-- PolicyDeskException
    PolicyDeskException <|-- ErrorOnValidationException
    PolicyDeskException <|-- DomainRuleException
    PolicyDeskException <|-- NotFoundException
    PolicyDeskException <|-- ConflictException
```

| Exceção | Significado | Quem lança | HTTP |
| --- | --- | --- | --- |
| `ErrorOnValidationException` | Entrada inválida; pode carregar **vários** erros | Casos de uso, `UnitOfWork` | 400 |
| `DomainRuleException` | Invariante do domínio violada ou transição de estado proibida | Entidades, validadores do domínio | 400 |
| `NotFoundException` | O recurso não existe | Casos de uso | 404 |
| `ConflictException` | O registro mudou entre a leitura e a gravação | `UnitOfWork` | 409 |

### Por que exceções semânticas?

O domínio e a aplicação **não sabem nada de HTTP**. Eles dizem *o que* aconteceu ("não encontrado", "conflito"). Quem decide *como* isso aparece para o cliente é a camada de API. O mesmo caso de uso poderia ser exposto por gRPC, mensageria ou CLI com outro tradutor.

### `ErrorOnValidationException` e a lista de erros

```csharp
public class ErrorOnValidationException(List<string> errors) : PolicyDeskException(string.Join("; ", errors))
{
    public ErrorOnValidationException(string error) : this([error]) { }

    public List<string> GetErrors() => errors;
}
```

A mensagem da exceção (`Message`) junta os erros com `"; "`. Assim, ferramentas que leem a exceção como `System.Exception` (logs, APMs) mostram todos os erros, enquanto o filtro usa `GetErrors()` para montar a lista da resposta.

---

## O fluxo de tratamento

```mermaid
flowchart TD
    A[Exceção lançada] --> B{Onde?}
    B -->|Dentro de uma action MVC| C[ExceptionFilter]
    B -->|Em um middleware ou fora do MVC| D[UseExceptionHandler]
    B -->|JSON malformado / tipo errado| E[InvalidModelStateResponseFactory]
    B -->|Resposta sem corpo: 404 de rota, 405| F[UseStatusCodePages]

    C --> G[ProblemDetailsFactory]
    D --> G
    E --> G
    F --> G
    G --> H[CustomizeProblemDetails<br/>+ instance, traceId, errors]
    H --> I[application/problem+json]
```

### 1. `ExceptionFilter` (exceções nas actions)

```csharp
switch (context.Exception)
{
    case ErrorOnValidationException e: SetErrorResult(context, 400, e.GetErrors()); break;
    case DomainRuleException e:        SetErrorResult(context, 400, [e.Message]); break;
    case NotFoundException e:          SetErrorResult(context, 404, [e.Message]); break;
    case ConflictException e:          SetErrorResult(context, 409, [e.Message]); break;
    case BadHttpRequestException e:    SetErrorResult(context, e.StatusCode, [INVALID_REQUEST]); break;
    case OperationCanceledException when context.HttpContext.RequestAborted.IsCancellationRequested:
        logger.RequestCancelled(...);
        context.Result = new StatusCodeResult(499);
        break;
    default:
        logger.UnhandledException(context.Exception, ...);
        SetErrorResult(context, 500, [UNKNOWN_ERROR]);
        break;
}
```

### 2. `InvalidModelStateResponseFactory` (corpo malformado)

Por padrão, `[ApiController]` responde a um JSON inválido com `ValidationProblemDetails`, cujo `errors` é um **dicionário**:

```json
{ "errors": { "$.amount": ["The JSON value could not be converted to System.Decimal."] } }
```

O PolicyDesk substitui essa fábrica para manter a **lista**:

```json
{ "errors": ["The JSON value could not be converted to System.Decimal. Path: $.amount ..."] }
```

Se não houver mensagem utilizável, usa `INVALID_REQUEST`: "A requisição é inválida. Verifique o formato e os campos enviados."

### 3. `UseExceptionHandler` + `UseStatusCodePages`

Redes de segurança para o que escapa do MVC. Ambas usam o serviço de ProblemDetails registrado com `AddProblemDetails`, então passam pela mesma personalização.

---

## Casos especiais

### 409 — Conflito de concorrência

```json
{
  "status": 409,
  "errors": ["O registro foi alterado por outra operação. Consulte novamente e repita a solicitação."]
}
```

**O que o cliente deve fazer:** buscar o recurso de novo, mostrar o estado atual ao usuário e deixá-lo decidir se repete a ação. Repetir automaticamente pode não fazer sentido: se o sinistro foi negado por outro analista, aprová-lo agora vai falhar com 400.

### 499 — Cliente desistiu

Quando o cliente fecha a conexão, o `CancellationToken` cancela a operação (inclusive a consulta no banco). A resposta 499 nunca chega ao cliente, que já foi embora, mas aparece nos logs e métricas, diferenciando "o cliente desistiu" de "o servidor falhou".

### 500 — Erro inesperado

```json
{
  "status": 500,
  "errors": ["Ocorreu um erro inesperado. Tente novamente mais tarde."],
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

A exceção completa (tipo, mensagem, stack trace) vai **apenas** para o log, com o EventId `9001`. Com o `traceId`, a equipe encontra o log e o trace exatos.

---

## Mensagens

Todas as mensagens ficam em `ResourcesMessageException.resx` e são acessadas por propriedades fortemente tipadas, geradas no `ResourcesMessageException.Designer.cs`:

```csharp
throw new NotFoundException(ResourcesMessageException.CLAIM_NOT_FOUND);
```

Vantagens:

- Nenhum texto de erro espalhado pelo código.
- Um erro de digitação no nome da chave é **erro de compilação**.
- Os testes comparam com a mesma constante, sem duplicar o texto.

### Mensagens com parâmetros

Algumas mensagens têm marcadores, preenchidos com a cultura atual:

```xml
<data name="POLICYHOLDER_NAME_TOO_LONG">
    <value>O nome deve ter no máximo {0} caracteres.</value>
</data>
```

```csharp
public static string PolicyholderNameTooLong =>
    string.Format(CultureInfo.CurrentCulture, ResourcesMessageException.POLICYHOLDER_NAME_TOO_LONG, PolicyholderName);
```

### Localização

As mensagens existem em **português** (padrão) e **inglês**. O pipeline lê o cabeçalho `Accept-Language` e define a cultura da requisição:

```csharp
options.DefaultRequestCulture = new RequestCulture("pt-BR");
options.SupportedCultures = [new CultureInfo("pt-BR"), new CultureInfo("en")];
options.RequestCultureProviders = [new AcceptLanguageHeaderRequestCultureProvider()];
```

| `Accept-Language` | Idioma da resposta |
| --- | --- |
| ausente | Português |
| `pt-BR` | Português |
| `en`, `en-US` | Inglês |
| `fr` (não suportado) | Português |

```http
POST /api/segurados
Accept-Language: en

{ "errors": ["Invalid CPF."], ... }
```

São dois arquivos com as mesmas chaves:

| Arquivo | Idioma |
| --- | --- |
| `ResourcesMessageException.resx` | Português (recurso neutro, embutido no assembly principal) |
| `ResourcesMessageException.en.resx` | Inglês (vira um assembly satélite `en/PolicyDesk.Exception.resources.dll`) |

O `ResourceManager` do .NET escolhe o arquivo pela `CultureInfo.CurrentUICulture` da requisição, sem nenhum `if` no código. O projeto declara o idioma do recurso neutro:

```xml
<!-- PolicyDesk.Exception.csproj -->
<PropertyGroup>
    <NeutralLanguage>pt-BR</NeutralLanguage>
</PropertyGroup>
```

Isso gera o atributo `[assembly: NeutralResourcesLanguage("pt-BR")]`, exigido pelo analisador **CA1824**. Em requisições `pt-BR`, o .NET usa direto o recurso embutido, sem procurar um satélite que não existe.

Os `LocalizationTests` cobrem, de ponta a ponta, o idioma da resposta conforme o `Accept-Language`, o retorno ao português para idiomas não suportados e a formatação das mensagens com parâmetros em inglês. Uma chave que falte no `.en.resx` não quebra nada: o `ResourceManager` devolve o texto em português. Por isso, ao criar uma mensagem, é preciso adicioná-la aos dois arquivos.

> As mensagens com parâmetros são formatadas com a cultura da requisição. Por isso o limite aparece certo nos dois idiomas: `"O tamanho da página deve estar entre 1 e 100."` / `"The page size must be between 1 and 100."`.

---

## Tabela de referência de mensagens

| Chave | Mensagem | HTTP |
| --- | --- | --- |
| `POLICYHOLDER_NOT_FOUND` | Segurado não encontrado. | 404 |
| `POLICY_NOT_FOUND` | Apólice não encontrada. | 404 |
| `CLAIM_NOT_FOUND` | Sinistro não encontrado. | 404 |
| `INVALID_CPF` | CPF inválido. | 400 |
| `INVALID_EMAIL` | E-mail inválido. | 400 |
| `INVALID_PHONE` | Telefone inválido. | 400 |
| `POLICYHOLDER_ACTIVE_CPF_EXISTS` | Já existe um segurado ativo com este CPF. | 400 |
| `POLICYHOLDER_ACTIVE_EMAIL_EXISTS` | Já existe um segurado ativo com este e-mail. | 400 |
| `POLICYHOLDER_HAS_ACTIVE_POLICY` | Não é possível remover um segurado com apólice ativa. | 400 |
| `POLICYHOLDER_INACTIVE` | O segurado está inativo. | 400 |
| `POLICY_ALREADY_CANCELLED` | A apólice já está cancelada. | 400 |
| `POLICY_END_DATE_MUST_BE_AFTER_START_DATE` | A data de fim deve ser posterior à data de início. | 400 |
| `POLICY_CANCELLED_CANNOT_REGISTER_CLAIM` | Não é possível registrar sinistro em uma apólice cancelada. | 400 |
| `CLAIM_DATE_OUTSIDE_POLICY_PERIOD` | A data do sinistro está fora da vigência da apólice. | 400 |
| `CLAIM_AMOUNT_EXCEEDS_COVERAGE` | O valor do sinistro excede o saldo disponível da cobertura da apólice. | 400 |
| `CLAIM_AMOUNT_INVALID_PRECISION` | O valor do sinistro deve ter no máximo {0} dígitos inteiros e {1} casas decimais. | 400 |
| `CLAIM_OCCURRENCE_DATE_IN_FUTURE` | A data de ocorrência não pode estar no futuro. | 400 |
| `CLAIM_MUST_BE_PENDING_FOR_ANALYSIS` | Somente sinistros pendentes podem entrar em análise. | 400 |
| `CLAIM_MUST_BE_IN_ANALYSIS_FOR_APPROVAL` | Somente sinistros em análise podem ser aprovados. | 400 |
| `CLAIM_MUST_BE_IN_ANALYSIS_FOR_DENIAL` | Somente sinistros em análise podem ser negados. | 400 |
| `CLAIM_MUST_BE_APPROVED_FOR_PAYMENT` | Somente sinistros aprovados podem ser pagos. | 400 |
| `CLAIM_DENIAL_REASON_REQUIRED` | O motivo da negação é obrigatório. | 400 |
| `INVALID_POLICY_STATUS` | Status de apólice inválido. | 400 |
| `INVALID_PAGE` | A página deve ser maior ou igual a 1. | 400 |
| `INVALID_PAGE_SIZE` | O tamanho da página deve estar entre 1 e {0}. | 400 |
| `CONCURRENCY_CONFLICT` | O registro foi alterado por outra operação. Consulte novamente e repita a solicitação. | 409 |
| `INVALID_REQUEST` | A requisição é inválida. Verifique o formato e os campos enviados. | 400 |
| `UNKNOWN_ERROR` | Ocorreu um erro inesperado. Tente novamente mais tarde. | 500 |

A lista completa está no próprio `.resx`. Duas mensagens não chegam ao cliente: `MISSING_CONNECTION_STRING` e `INVALID_BUSINESS_TIME_ZONE` aparecem no log quando a aplicação não consegue subir.
