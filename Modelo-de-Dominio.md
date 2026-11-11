# Modelo de Domínio

O domínio é a parte do código que fala a língua do negócio. No PolicyDesk, ele é um **modelo rico**: as entidades não são só sacos de dados, elas **protegem as próprias regras**.

Código: `src/Backend/PolicyDesk.Domain/`.

---

## A classe base `Entity`

```csharp
public abstract class Entity
{
    public Guid Id { get; private set; } = Guid.NewGuid();
    public DateTime CreatedAt { get; private set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; protected set; }
}
```

Pontos a observar:

- **O Id nasce com a entidade**, gerado pela aplicação, e não pelo banco. A entidade é identificável antes de ser salva, então o caso de uso pode logar `claim.Id` ou devolvê-lo sem esperar o `INSERT`. No mapeamento isso aparece como `ValueGeneratedNever()`.
- **`set` privado em `Id` e `CreatedAt`**: ninguém de fora altera a identidade ou a data de criação.
- **`UpdatedAt` é `protected set`**: só as entidades filhas registram alterações, dentro dos próprios métodos de negócio.
- **Instantes em UTC**, sempre. O fuso de exibição é responsabilidade de quem consome a API.
- **Datas de calendário são `DateOnly`** (`BirthDate`, `StartDate`, `EndDate`, `OccurredOn`). Um dia não tem horário nem fuso, então o tipo não deixa espaço para um `.Date` esquecido.

A pasta se chama `SeedWorks`, termo popularizado pelo guia *.NET Microservices: Architecture for Containerized .NET Applications* (Microsoft) para o "código-semente" reaproveitado por todas as entidades. É uma aplicação do padrão **Layer Supertype** (Fowler). Veja [Design Patterns](Design-Patterns#entity-e-layer-supertype).

---

## O relógio de negócio: `BusinessClock`

"Hoje" depende de onde se está. Entre 21h e meia-noite no horário de Brasília, em UTC já é o dia seguinte. Se as regras de data usassem o dia em UTC, um sinistro com a data de amanhã seria aceito nesse intervalo.

```csharp
public sealed class BusinessClock(TimeProvider timeProvider, TimeZoneInfo timeZone)
{
    public DateTime UtcNow => timeProvider.GetUtcNow().UtcDateTime;

    public DateOnly Today => DateOnly.FromDateTime(TimeZoneInfo.ConvertTime(timeProvider.GetUtcNow(), timeZone).DateTime);
}
```

- O fuso vem da configuração `Business:TimeZone` (`America/Sao_Paulo`), validada na inicialização.
- O `TimeProvider` é injetado. Nos testes ele vira um `FakeTimeProvider`, e "22h em Brasília" passa a ser um cenário reproduzível, que não depende da hora em que o teste roda.
- **Quem decide que dia é hoje é o caso de uso.** As entidades e os repositórios recebem `today` como parâmetro (`new Policyholder(..., clock.Today)`, `HasActiveOrFuturePolicyAsync(id, today)`). O domínio continua puro: não consulta relógio nenhum.

Usam `BusinessClock.Today`: a data de ocorrência futura do sinistro, a data de nascimento futura do segurado e a verificação de apólice vigente ou futura na inativação. Os instantes (`CreatedAt`, `ApprovedAt`...) continuam em `DateTime.UtcNow`, porque nenhuma regra depende deles.

---

## Entidades

### `Claim` (Sinistro)

```csharp
public class Claim : Entity
{
    public Claim(Guid policyId, string description, decimal amount, DateOnly occurredOn)
    {
        if (policyId == Guid.Empty)
            throw new DomainRuleException(ResourcesMessageException.POLICY_REQUIRED);
        if (string.IsNullOrWhiteSpace(description))
            throw new DomainRuleException(ResourcesMessageException.DESCRIPTION_REQUIRED);
        if (FieldLimits.Exceeds(description, FieldLimits.Description))
            throw new DomainRuleException(FieldLimits.DescriptionTooLong);
        if (amount <= 0)
            throw new DomainRuleException(ResourcesMessageException.CLAIM_AMOUNT_MUST_BE_POSITIVE);
        if (!MoneyLimits.IsValid(amount))
            throw new DomainRuleException(MoneyLimits.ClaimAmountInvalidPrecision);
        if (occurredOn == default)
            throw new DomainRuleException(ResourcesMessageException.CLAIM_OCCURRENCE_DATE_REQUIRED);

        PolicyId = policyId;
        Description = description.Trim();
        Amount = amount;
        OccurredOn = occurredOn;
    }

    private Claim() { }   // usado pelo EF Core

    public ClaimStatus Status { get; private set; } = ClaimStatus.Pending;
    // ...

    public void Approve()
    {
        EnsureStatus(ClaimStatus.InAnalysis, ResourcesMessageException.CLAIM_MUST_BE_IN_ANALYSIS_FOR_APPROVAL);

        Status = ClaimStatus.Approved;
        ApprovedAt = DateTime.UtcNow;
        UpdatedAt = ApprovedAt;
    }

    private void EnsureStatus(ClaimStatus expected, string error)
    {
        if (Status != expected)
            throw new DomainRuleException(error);
    }
}
```

| Propriedade | Tipo | Observação |
| --- | --- | --- |
| `PolicyId` | `Guid` | Apólice a que pertence |
| `Description` | `string` | Até 500 caracteres, sem espaços nas pontas |
| `Amount` | `decimal` | Maior que zero, até 2 casas decimais |
| `OccurredOn` | `DateOnly` | Coluna `date` |
| `Status` | `ClaimStatus` | Começa em `Pending` |
| `ApprovedAt` | `DateTime?` | Preenchido em `Approve()` |
| `DenialReason` | `string?` | Preenchido em `Deny()`, até 1000 caracteres |
| `PaidAt` | `DateTime?` | Preenchido em `RegisterPayment()` |

**Métodos de transição**

| Método | Exige status | Novo status | Efeitos |
| --- | --- | --- | --- |
| `StartAnalysis()` | `Pending` | `InAnalysis` | `UpdatedAt` |
| `Approve()` | `InAnalysis` | `Approved` | `ApprovedAt`, `UpdatedAt` |
| `Deny(reason)` | `InAnalysis` | `Denied` | `DenialReason`, `UpdatedAt` |
| `RegisterPayment()` | `Approved` | `Paid` | `PaidAt`, `UpdatedAt` |

> 💡 **Para estudo**: repare que **não existe** `claim.Status = ClaimStatus.Paid` em lugar nenhum fora da entidade. O setter é privado. A única forma de chegar a `Paid` é chamando `RegisterPayment()`, que só funciona a partir de `Approved`. A máquina de estados é garantida pelo compilador, não pela disciplina do programador.

### `Policy` (Apólice)

| Propriedade | Regra |
| --- | --- |
| `PolicyholderId` | Obrigatório |
| `Description` | Obrigatória, até 500 caracteres |
| `CoverageAmount` | > 0, até 2 casas decimais |
| `PremiumAmount` | > 0, até 2 casas decimais |
| `StartDate`, `EndDate` | `DateOnly`, obrigatórias, `EndDate > StartDate` |
| `Status` | `Active` ao nascer |
| `CancelledAt` | Preenchido em `Cancel()` |

Comportamentos:

```csharp
public bool IsCancelled => Status == PolicyStatus.Cancelled;

public bool IsInForce(DateOnly date) => !IsCancelled && date >= StartDate && date <= EndDate;

public void RegisterClaim(decimal amount, decimal committedAmount)
{
    if (committedAmount + amount > CoverageAmount)
        throw new DomainRuleException(ResourcesMessageException.CLAIM_AMOUNT_EXCEEDS_COVERAGE);

    UpdatedAt = DateTime.UtcNow;
}

public void Cancel()
{
    if (IsCancelled)
        throw new DomainRuleException(ResourcesMessageException.POLICY_ALREADY_CANCELLED);

    Status = PolicyStatus.Cancelled;
    CancelledAt = DateTime.UtcNow;
    UpdatedAt = CancelledAt;
}
```

`IsInForce` é uma **pergunta de negócio** feita à entidade. O caso de uso de sinistro não reimplementa a comparação de datas; ele pergunta à apólice se ela cobre a data. Esse é o princípio **Tell, Don't Ask** aplicado a consultas: o conhecimento sobre vigência mora com os dados de vigência.

`RegisterClaim` guarda a regra do **saldo da cobertura**: a soma dos sinistros comprometidos (os que não foram negados) mais o novo valor não pode passar da cobertura. O caso de uso só busca a soma no repositório (`SumCommittedAmountAsync`) e entrega à apólice. Tocar `UpdatedAt` é intencional: muda a versão da apólice no banco, e dois cadastros simultâneos que estourariam a cobertura juntos não passam. Um deles recebe `409`.

### `Policyholder` (Segurado)

```csharp
public Policyholder(string name, string cpf, DateOnly birthDate, string email, string phone, DateOnly today)
{
    Name = NormalizeNameOrThrow(name);
    Cpf = CpfValidator.NormalizeOrThrow(cpf);
    BirthDate = EnsureValidBirthDate(birthDate, today);
    Email = EmailValidator.NormalizeOrThrow(email);
    Phone = EnsureValidPhone(phone);
}
```

Destaques:

- **Normalização na entrada**: o CPF vira só dígitos (`"529.982.247-25"` → `"52998224725"`), o e-mail vai para minúsculas, o telefone vai para E.164 (`"(83) 9 8647-1687"` → `"+5583986471687"`) e o nome perde os espaços das pontas. Comparações e índices únicos funcionam sem surpresas.
- **`Update` valida tudo antes de alterar qualquer campo**:

  ```csharp
  public void Update(string name, DateOnly birthDate, string email, string phone, DateOnly today)
  {
      var normalizedName = NormalizeNameOrThrow(name);
      var validBirthDate = EnsureValidBirthDate(birthDate, today);
      var normalizedEmail = EmailValidator.NormalizeOrThrow(email);
      var validPhone = EnsureValidPhone(phone);

      Name = normalizedName;
      // ...
  }
  ```

  Se o telefone for inválido, o nome **não** fica alterado pela metade. A entidade nunca passa por um estado parcialmente atualizado. Isso é **atomicidade em memória**.

- **`RegisterPolicy()`** parece não fazer nada de útil (só toca `UpdatedAt`), mas tem um papel importante de **concorrência**: ao emitir uma apólice, o segurado é alterado, o que muda sua versão no banco. Uma inativação simultânea passa a falhar com conflito. Detalhes em [Persistência › Proteção entre agregados](Persistencia-e-Banco-de-Dados#proteção-de-invariantes-entre-agregados).

- **`Deactivate()`** faz a exclusão lógica (`Active = false`).

---

## O construtor privado para o EF Core

Todas as entidades têm:

```csharp
// Usado pelo EF Core ao carregar do banco: não reaplica as regras de criação
private Claim() { }
```

Por quê? O construtor público **valida**. Se o EF Core usasse esse construtor para materializar registros antigos, uma regra nova (por exemplo, "nome com no máximo 150 caracteres") poderia **impedir a leitura** de dados gravados antes dela existir. As regras de criação valem para dados novos; dados já persistidos são lidos como estão.

---

## Validadores de valor

Ficam em `Domain/Validations/` e são classes estáticas, puras e sem estado. Cada uma segue a mesma forma:

| Método | Função |
| --- | --- |
| `Normalize(x)` | Coloca o valor na forma canônica, sem lançar exceção |
| `IsValid(x)` | Responde verdadeiro/falso, sem lançar exceção |
| `NormalizeOrThrow(x)` | Normaliza e lança `DomainRuleException` se inválido |

Essa separação permite dois usos diferentes:

- A **camada de aplicação** usa `IsValid` para **acumular** todos os erros e devolvê-los de uma vez ao cliente.
- A **entidade** usa `NormalizeOrThrow` para **garantir** a invariante, falhando no primeiro problema.

### `CpfValidator`: o algoritmo dos dígitos verificadores

O CPF tem 11 dígitos: 9 de base e 2 verificadores, calculados por módulo 11.

```csharp
private static int CalculateCheckDigit(string digits, int length)
{
    var sum = 0;
    for (var i = 0; i < length; i++)
        sum += (digits[i] - '0') * (length + 1 - i);

    var remainder = sum * 10 % 11;
    return remainder == 10 ? 0 : remainder;
}
```

Exemplo com `529.982.247-25`:

**1º dígito** (`length = 9`, pesos de 10 a 2):

| Dígito | 5 | 2 | 9 | 9 | 8 | 2 | 2 | 4 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Peso | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 |
| Produto | 50 | 18 | 72 | 63 | 48 | 10 | 8 | 12 | 14 |

Soma = 295 → `295 × 10 % 11` = `2950 % 11` = **2** ✔️ (o 10º dígito é 2)

**2º dígito** (`length = 10`, pesos de 11 a 2, incluindo o 2 recém-calculado):
Soma = 5·11 + 2·10 + 9·9 + 9·8 + 8·7 + 2·6 + 2·5 + 4·4 + 7·3 + 2·2 = 347 → `3470 % 11` = **5** ✔️

Além do cálculo, o validador rejeita CPFs com todos os dígitos iguais (`111.111.111-11`), que passam no módulo 11 mas não são emitidos.

> 💡 **Para estudo**: os testes geram CPFs válidos com `CpfGenerator`, que usa a fórmula equivalente `resto < 2 ? 0 : 11 - resto`. Prove para si mesmo que `(soma × 10) mod 11` e `11 − (soma mod 11)` dão o mesmo resultado (tratando 10 e 11 como 0).

### `EmailValidator`

Usa `MailAddress.TryCreate` do .NET e acrescenta duas regras: o endereço normalizado precisa ser idêntico ao interpretado (rejeita formas como `"Nome <a@b.com>"`) e o domínio precisa ter um ponto que não esteja nas pontas (rejeita `user@localhost`). O tamanho máximo é 254 caracteres (limite prático da RFC 5321).

### `PhoneValidator`

Usa a biblioteca **libphonenumber-csharp** (porta da biblioteca do Google usada pelo Android), que conhece o plano de numeração de cada país.

```csharp
var parsed = PhoneUtil.Parse(phone, "BR");
if (parsed.HasExtension || !PhoneUtil.IsValidNumber(parsed))
    return false;
// ...
return PhoneUtil.Format(number, PhoneNumberFormat.E164);
```

| Entrada | Resultado |
| --- | --- |
| `(83) 9 8647-1687` | ✔️ `+5583986471687` (sem `+`, é tratado como brasileiro) |
| `+44 20 7946 0958` | ✔️ `+442079460958` |
| `(20) 9 8647-1687` | ❌ DDD 20 não existe |
| `(83) 8647-1687` | ❌ celular sem o 9 |
| `+55 83 98647-1687 ramal 12` | ❌ números com ramal são recusados |
| `٠١٢٣...` | ❌ dígitos de outros alfabetos são recusados |

Gravar em **E.164** dá uma forma única ao número: duas máscaras diferentes do mesmo telefone viram o mesmo texto. A migration `NormalizePhonesToE164` converteu os telefones antigos e é **irreversível** (a formatação original se perdeu).

### `MoneyLimits`

```csharp
public const int Precision = 18;
public const int Scale = 2;

public static bool IsValid(decimal amount) =>
    decimal.Round(amount, Scale) == amount && Math.Abs(amount) < MaxExclusive;
```

Espelha a coluna `numeric(18,2)`: no máximo 16 dígitos inteiros e 2 casas decimais. Sem essa regra, o PostgreSQL **arredondaria em silêncio** `1000.005` para `1000.01`, e o valor gravado seria diferente do enviado. A validação é usada pelos casos de uso (para acumular a mensagem de erro) e pelos construtores de `Policy` e `Claim` (para garantir a invariante).

### `FieldLimits`

Centraliza os tamanhos máximos:

```csharp
public const int Cpf = 11;
public const int Email = 254;
public const int PolicyholderName = 150;
public const int Phone = 20;
public const int Description = 500;
public const int DenialReason = 1000;
public const int Status = 20;
```

Essas constantes são usadas **em três lugares**: na validação da aplicação, nas invariantes das entidades e no mapeamento do EF Core (`HasMaxLength(FieldLimits.Description)`). Uma única fonte de verdade evita que a validação aceite 600 caracteres e o banco corte em 500.

---

## Enums e status gravados como texto

```csharp
public enum ClaimStatus
{
    Pending,
    InAnalysis,
    Approved,
    Denied,
    Paid
}
```

Os status são gravados **pelo nome** (`HasConversion<string>()`, coluna `varchar(20)`). Por isso:

- O enum fica só com os nomes, na ordem do fluxo. Reordená-lo não muda os dados gravados.
- O banco fica legível: `SELECT * FROM claims` mostra `InAnalysis`, e não `3`.
- Uma **check constraint** (`CK_claims_status`, `CK_policies_status`) restringe a coluna aos valores do enum. A lista é montada a partir do próprio enum, então incluir um valor gera uma alteração de modelo pendente, e o `dotnet ef migrations add` a percebe.
- O custo: **renomear** um valor passa a exigir uma migration de dados.

O contrato da API tem enums próprios, em português (`StatusSinistro.EmAnalise`, `StatusApolice.Ativa`), convertidos por `StatusMapping` na camada de aplicação. O domínio não vaza para o JSON, e o `Communication` não depende do `Domain`.

---

## Contratos de repositório

O domínio declara **o que** precisa da persistência, sem dizer **como**:

```csharp
public interface IClaimsReadOnlyRepository
{
    Task<Claim?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IEnumerable<Claim>> GetByPolicyIdAsync(Guid policyId, CancellationToken cancellationToken = default);
    Task<decimal> SumCommittedAmountAsync(Guid policyId, CancellationToken cancellationToken = default);
}

public interface IClaimsUpdateOnlyRepository
{
    Task<Claim?> GetByIdForUpdateAsync(Guid id, CancellationToken cancellationToken = default);
}

public interface IClaimsWriteOnlyRepository
{
    Task AddAsync(Claim claim);
}

public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken cancellationToken = default);
}
```

As listagens paginadas devolvem um `PagedResult<T>`, também declarado no domínio:

```csharp
public sealed record PagedResult<T>(IReadOnlyList<T> Items, int TotalCount);
```

Todos os métodos assíncronos têm o sufixo `Async`, inclusive nos casos de uso (`ExecuteAsync`, `ListAsync`).

A divisão em três interfaces é explicada em [Design Patterns › Repositórios segregados](Design-Patterns#repositórios-segregados-isp--cqs).

---

## Agregados

Em termos de **Domain-Driven Design**, cada entidade é a raiz do próprio agregado:

| Agregado | Raiz | Referência a outros agregados |
| --- | --- | --- |
| Segurado | `Policyholder` | — |
| Apólice | `Policy` | `PolicyholderId` (apenas o Id) |
| Sinistro | `Claim` | `PolicyId` (apenas o Id) |

As entidades **não têm propriedades de navegação** (`policy.Policyholder`, `policy.Claims`). Elas se referenciam **por identidade**, como recomenda Vaughn Vernon em *Implementing Domain-Driven Design*. Isso mantém os agregados pequenos e evita carregar grafos de objetos sem querer.

A consequência é que **regras que envolvem dois agregados** ficam no caso de uso. Por exemplo, o saldo da cobertura envolve a apólice e os sinistros dela: o `RegisterClaimUseCase` busca a soma dos sinistros comprometidos e entrega à apólice, que decide em `RegisterClaim`. A regra mora na entidade, e a orquestração entre os agregados fica no caso de uso.
