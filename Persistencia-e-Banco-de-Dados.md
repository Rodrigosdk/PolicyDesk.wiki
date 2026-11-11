# Persistência e Banco de Dados

Esta página detalha como o PolicyDesk guarda os dados: o esquema do banco, o mapeamento com EF Core, o controle de concorrência e o ciclo de migrations.

Código: `src/Backend/PolicyDesk.Infrastructure/DataAccess/`.

---

## Tecnologias

| Componente | Versão | Papel |
| --- | --- | --- |
| PostgreSQL | 17 (Compose), 16 (testes) | Banco relacional |
| Entity Framework Core | 10 | ORM, change tracking, migrations |
| Npgsql EF Core Provider | 10 | Tradução para PostgreSQL, suporte a `xmin` |

---

## Esquema

```mermaid
erDiagram
    policyholders ||--o{ policies : "policyholder_id (RESTRICT)"
    policies ||--o{ claims : "policy_id (RESTRICT)"

    policyholders {
        uuid id PK
        varchar_150 name
        varchar_11 cpf UK
        date birth_date
        varchar_254 email "UK parcial: active = TRUE"
        varchar_20 phone "E.164"
        timestamptz created_at
        timestamptz updated_at
        boolean active
        xid xmin "token de concorrência"
    }
    policies {
        uuid id PK
        uuid policyholder_id FK
        varchar_500 description
        numeric_18_2 coverage_amount
        numeric_18_2 premium_amount
        date start_date
        date end_date
        varchar_20 status "CHECK: Active, Cancelled"
        timestamptz cancelled_at
        timestamptz created_at
        timestamptz updated_at
        xid xmin
    }
    claims {
        uuid id PK
        uuid policy_id FK
        varchar_500 description
        numeric_18_2 amount
        date occurred_on
        varchar_20 status "CHECK: Pending, InAnalysis..."
        timestamptz approved_at
        varchar_1000 denial_reason
        timestamptz paid_at
        timestamptz created_at
        timestamptz updated_at
        xid xmin
    }
```

### Convenções de nomes

| Elemento | Convenção | Exemplo |
| --- | --- | --- |
| Tabelas | `snake_case`, plural | `policyholders`, `claims` |
| Colunas | `snake_case` | `coverage_amount`, `occurred_on` |
| Classes C# | `PascalCase` | `CoverageAmount`, `OccurredOn` |

O mapeamento é explícito em cada `*Map.cs` (`HasColumnName("coverage_amount")`). Alternativa: o pacote `EFCore.NamingConventions` aplica `snake_case` automaticamente.

### Tipos de data

| Dado | Tipo da coluna | Por quê |
| --- | --- | --- |
| `birth_date`, `start_date`, `end_date`, `occurred_on` | `date` | São datas de calendário, sem hora nem fuso. No C#, `DateOnly`, então não há conversão nem `.Date` no caminho |
| `created_at`, `approved_at`, `paid_at`... | `timestamp with time zone` | Instantes no tempo, sempre gravados em UTC |

### Valores monetários

`coverage_amount`, `premium_amount` e `amount` são `numeric(18,2)`, configurados com `HasPrecision(MoneyLimits.Precision, MoneyLimits.Scale)`. Sem precisão definida, a coluna `numeric` aceitaria qualquer escala. Com ela, o PostgreSQL arredondaria em silêncio um valor com 3 casas. Por isso `MoneyLimits` valida a mesma precisão antes de chegar ao banco: o cliente recebe `400`, e não um valor diferente do enviado.

### Status como texto e check constraints

O status é gravado pelo nome do enum (`HasConversion<string>()`) e limitado por uma check constraint montada a partir do próprio enum:

```csharp
builder.ToTable("claims", table =>
    table.HasCheckConstraint("CK_claims_status", EnumCheckConstraint.AllowedValues<ClaimStatus>("status")));

internal static class EnumCheckConstraint
{
    public static string AllowedValues<TEnum>(string column) where TEnum : struct, Enum =>
        $"{column} IN ({string.Join(", ", Enum.GetNames<TEnum>().Select(name => $"'{name}'"))})";
}
```

Gera `status IN ('Pending', 'InAnalysis', 'Approved', 'Denied', 'Paid')`. Um `UPDATE claims SET status = 'Unknown'` feito à mão é recusado pelo banco. Como a expressão vem do enum, incluir um valor muda o modelo, e o EF exige uma migration nova.

### Índices

| Índice | Colunas | Tipo | Finalidade |
| --- | --- | --- | --- |
| PK | `id` | Único | Identidade |
| `IX_policyholders_cpf` | `cpf` | Único | CPF único na base; alvo do `ON CONFLICT` |
| `IX_policyholders_email_active` | `email` | Único **parcial** (`WHERE active = TRUE`) | E-mail único entre ativos |
| FKs | `policyholder_id`, `policy_id` | Não único | Consultas por relacionamento (o EF cria automaticamente) |

---

## Mapeamento com Fluent API

As entidades **não têm atributos de persistência** (`[Table]`, `[Column]`, `[MaxLength]`). Todo o mapeamento fica em classes `IEntityTypeConfiguration<T>`:

```csharp
internal class ClaimMap : IEntityTypeConfiguration<Claim>
{
    public void Configure(EntityTypeBuilder<Claim> builder)
    {
        builder.ToTable("claims", table =>
            table.HasCheckConstraint("CK_claims_status", EnumCheckConstraint.AllowedValues<ClaimStatus>("status")));

        builder.HasKey(claim => claim.Id);
        builder.Property(claim => claim.Id).HasColumnName("id").ValueGeneratedNever();
        builder.Property(claim => claim.Description)
            .HasColumnName("description")
            .HasMaxLength(FieldLimits.Description)
            .IsRequired();
        builder.Property(claim => claim.Amount).HasColumnName("amount").HasPrecision(MoneyLimits.Precision, MoneyLimits.Scale).IsRequired();
        builder.Property(claim => claim.OccurredOn).HasColumnName("occurred_on").HasColumnType("date").IsRequired();
        builder.Property(claim => claim.Status).HasColumnName("status").HasConversion<string>().HasMaxLength(FieldLimits.Status).IsRequired();
        // ...
        builder.Property<uint>("Version").IsRowVersion();

        builder.HasOne<Policy>()
            .WithMany()
            .HasForeignKey(claim => claim.PolicyId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

Por que Fluent API e não *Data Annotations*?

- O domínio continua **ignorante de persistência** (*persistence ignorance*): `Claim.cs` não sabe que existe uma tabela `claims`.
- Algumas configurações só existem na Fluent API: shadow properties, filtros globais, índices parciais, check constraints, `DeleteBehavior`.

O `DbContext` só aplica os mapeamentos:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfiguration(new PolicyholderMap());
    modelBuilder.ApplyConfiguration(new PolicyMap());
    modelBuilder.ApplyConfiguration(new ClaimMap());
}
```

### Setters privados e construtores privados

O EF Core consegue preencher propriedades com `private set` e usar um construtor `private` sem parâmetros. Isso permite manter o encapsulamento do domínio sem concessões ao ORM. Veja [Modelo de Domínio › O construtor privado](Modelo-de-Dominio#o-construtor-privado-para-o-ef-core).

---

## Rastreamento: `AsNoTracking` vs. consultas rastreadas

O EF Core mantém um **change tracker**: um registro das entidades carregadas e de seus valores originais. No `SaveChanges`, ele compara e gera os `UPDATE`s.

| Método | Rastreado? | Usado quando |
| --- | --- | --- |
| `GetByIdAsync`, `GetPageAsync`, `GetByPolicyIdAsync` (ReadOnly) | Não (`AsNoTracking`) | Só leitura: listagens, buscas para resposta |
| `GetByIdForUpdateAsync` (UpdateOnly) | Sim | A entidade vai ser alterada e salva |
| `GetByIdIncludingInactiveAsync` | Sim, de propósito | A emissão de apólice altera o segurado retornado |

Vantagens do `AsNoTracking` nas leituras:

- Menos memória e CPU (o EF não guarda cópias dos valores originais).
- **Segurança**: se um caso de uso de leitura alterasse uma entidade sem querer e alguém chamasse `CommitAsync`, nada seria salvo.

Veja [Design Patterns › Repositórios segregados](Design-Patterns#repositórios-segregados-isp--cqs).

---

## Paginação

As listagens de segurados e apólices são paginadas no banco, com `Skip`/`Take` e um `COUNT` separado:

```csharp
var totalCount = await query.CountAsync(cancellationToken);
var items = await query
    .OrderBy(policy => policy.CreatedAt)
    .ThenBy(policy => policy.Id)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync(cancellationToken);

return new PagedResult<Policy>(items, totalCount);
```

- **Ordenação determinística**: sem `ORDER BY`, o PostgreSQL não garante ordem, e um mesmo registro poderia aparecer em duas páginas. `CreatedAt` sozinho também não basta (dois cadastros no mesmo instante), por isso o desempate por `Id`.
- **Paginação por offset**: simples e suficiente para o volume do projeto. Em tabelas muito grandes, páginas altas ficam lentas (o banco lê e descarta as linhas puladas); a alternativa seria paginação por cursor (*keyset*).
- Os limites (`pagina ≥ 1`, `1 ≤ tamanhoPagina ≤ 100`) são validados no caso de uso, antes da consulta.

---

## Concorrência otimista com `xmin`

Todo `UPDATE` no PostgreSQL cria uma nova versão da linha, identificada pela coluna de sistema `xmin` (o id da transação que a gravou). O Npgsql permite mapeá-la como token de concorrência:

```csharp
builder.Property<uint>("Version").IsRowVersion();
```

- `Version` é uma **shadow property**: existe no modelo do EF, não na classe C#.
- O Npgsql reconhece `uint` + `IsRowVersion()` e mapeia para `xmin`. **Nenhuma coluna nova é criada**: a migration `AddConcurrencyTokens` contém um `AddColumn("xmin")` para manter o modelo do EF atualizado, mas o gerador de SQL do Npgsql sabe que `xmin` é coluna de sistema e não emite DDL. Rodando `dotnet ef migrations script` para essa migration, o único comando gerado é o `INSERT` no `__EFMigrationsHistory`.

### O que acontece no `SaveChanges`

```sql
-- O EF Core gera:
UPDATE claims
SET status = @p0, approved_at = @p1, updated_at = @p2
WHERE id = @p3 AND xmin = @p4      -- @p4 = xmin lido no SELECT
RETURNING xmin;
```

- **1 linha afetada**: sucesso, e o novo `xmin` é lido de volta.
- **0 linhas afetadas**: alguém alterou a linha depois da leitura. O EF lança `DbUpdateConcurrencyException`, o `UnitOfWork` a converte em `ConflictException` e a API responde **409**.

### Proteção de invariantes entre agregados

A regra "não inativar segurado com apólice vigente" envolve **duas tabelas**. O token de uma não protege a outra. A solução é fazer a emissão de apólice também escrever na linha do segurado:

```csharp
// RegisterPolicyUseCase
var policyholder = await policyholdersUpdateOnlyRepository.GetByIdIncludingInactiveAsync(...);  // rastreado
// ...
policyholder.RegisterPolicy();          // toca UpdatedAt → o segurado entra no UPDATE
await policiesWriteOnlyRepository.AddAsync(policy);
await unitOfWork.CommitAsync(cancellationToken);
```

```mermaid
sequenceDiagram
    participant E as Emissão de apólice
    participant DB as policyholders (xmin=100)
    participant I as Inativação

    E->>DB: SELECT (xmin=100, active=true)
    I->>DB: SELECT (xmin=100)
    I->>DB: verifica apólices → nenhuma
    E->>DB: INSERT policy + UPDATE policyholder WHERE xmin=100
    Note over DB: xmin vira 101
    I->>DB: UPDATE policyholder SET active=false WHERE xmin=100
    DB-->>I: 0 linhas → 409 Conflict
```

Qualquer que seja a ordem, só uma das operações conclui. Se a inativação gravar primeiro, a emissão falha com 409 e **a apólice não é gravada**, porque o `INSERT` está na mesma transação do `UPDATE` que falhou.

O cadastro de sinistro usa a mesma técnica para o **saldo da cobertura**: `policy.RegisterClaim(...)` toca o `UpdatedAt` da apólice, carregada rastreada. Dois sinistros simultâneos que juntos passariam da cobertura disputam a mesma linha de `policies`, e só um é gravado. A soma vem de uma consulta agregada:

```csharp
return dbContext.Claims
    .Where(claim => claim.PolicyId == policyId && claim.Status != ClaimStatus.Denied)
    .SumAsync(claim => claim.Amount, cancellationToken);
```

Explicação conceitual completa em [Design Patterns › Optimistic Offline Lock](Design-Patterns#optimistic-offline-lock).

---

## Upsert de segurado com `ON CONFLICT`

O cadastro de segurado não usa o change tracker; ele executa SQL diretamente:

```csharp
savedIds = await dbContext.Database.SqlQuery<Guid>($"""
    INSERT INTO policyholders
        (id, name, cpf, birth_date, email, phone, created_at, updated_at, active)
    VALUES
        ({policyholder.Id}, {policyholder.Name}, {policyholder.Cpf}, {policyholder.BirthDate},
         {policyholder.Email}, {policyholder.Phone}, {policyholder.CreatedAt}, {policyholder.UpdatedAt},
         {policyholder.Active})
    ON CONFLICT (cpf) DO UPDATE
    SET name = EXCLUDED.name,
        birth_date = EXCLUDED.birth_date,
        email = EXCLUDED.email,
        phone = EXCLUDED.phone,
        active = TRUE,
        updated_at = CURRENT_TIMESTAMP
    WHERE policyholders.active = FALSE
    RETURNING id AS "Value"
    """).ToListAsync(cancellationToken);
```

Pontos de estudo:

1. **`SqlQuery` com string interpolada parametriza**: cada `{...}` vira `@p0`, `@p1`... Não há concatenação de strings nem risco de SQL injection.
2. **`EXCLUDED`** é a pseudo-tabela do PostgreSQL com os valores que se tentou inserir.
3. **O `WHERE` no `DO UPDATE`** faz o conflito com um segurado **ativo** não atualizar nada (nenhuma linha retornada), o que o repositório interpreta como "CPF já existe".
4. **`RETURNING id`** devolve o id gravado. Na reativação, é o **id original** do segurado, e não o novo id gerado pela entidade, que nunca chega a ser usado. É esse id que o `201` responde.
5. **Atomicidade**: verificar e gravar acontecem na mesma instrução. Não há janela entre "não existe" e "inserir" em que outra requisição possa entrar.
6. **A entidade ainda valida**: o `new Policyholder(...)` acontece antes, no caso de uso. O SQL manual não pula as regras de domínio.

Se o e-mail colidir com outro segurado ativo, o índice parcial lança `23505 unique_violation`, capturado e devolvido como `ActiveEmailAlreadyExists`.

---

## Soft delete e filtro global

```csharp
builder.HasQueryFilter(ActiveFilter, policyholder => policyholder.Active);
```

Todas as consultas LINQ a `Policyholders` (o `DbSet`) recebem `WHERE active = TRUE`. Para ignorar o filtro, ele é desligado pelo nome:

```csharp
.IgnoreQueryFilters([PolicyholderMap.ActiveFilter])
```

Observações:

- O filtro **não se aplica a SQL manual** (`SqlQuery`). Por isso o upsert enxerga os inativos e pode reativá-los.
- `HasActiveOrFuturePolicyAsync` consulta `Policies`, que não tem filtro. Ele recebe o dia de hoje como parâmetro, calculado no fuso de negócio pelo caso de uso.

---

## Migrations

### Histórico

| Migration | Data | O que faz |
| --- | --- | --- |
| `InitialCreate` | 2026-10-22 | Tabela `policyholders` |
| `CreatePolicies` | 2026-10-23 | Tabela `policies` e FK para segurados |
| `CreateClaims` | 2026-11-01 | Tabela `claims` e FK para apólices |
| `AddConcurrencyTokens` | 2026-11-02 | Mapeia `xmin` como token nas três entidades |
| `RemoveUnusedActiveColumns` | 2026-11-02 | Remove colunas `active` não usadas de apólices e sinistros |
| `AddTextFieldMaxLengths` | 2026-11-03 | Limites de tamanho nas colunas de texto, a partir de `FieldLimits` |
| `NormalizePhonesToE164` | 2026-11-04 | Converte para E.164 os telefones já gravados no formato antigo. **Irreversível** |
| `AddMoneyPrecision` | 2026-11-07 | Colunas monetárias em `numeric(18,2)`. Arredonda valores com mais casas e falha se algum tiver mais de 16 dígitos inteiros |
| `StoreStatusAsText` | 2026-11-08 | Status de apólices e sinistros como texto; converte os inteiros existentes (o `Down` volta aos inteiros) |
| `AddStatusCheckConstraints` | 2026-11-08 | `CK_policies_status` e `CK_claims_status` |

> Antes de aplicar `AddMoneyPrecision` em um banco com dados, confira: `SELECT amount FROM claims WHERE amount <> round(amount, 2)` (e o equivalente para `policies`).

### Aplicação automática vs. controlada

```csharp
if (!app.Environment.IsProduction())
{
    await ExecuteMigrationsAsync();
}
```

| Ambiente | Como o esquema é aplicado |
| --- | --- |
| Development, Testing | Automaticamente, na inicialização (`MigrateAsync`) |
| Production | Por um passo explícito do pipeline de deploy: um *migrations bundle*, aplicado antes de publicar a nova versão |

**Por que não migrar automaticamente em produção?**

- Com várias réplicas subindo ao mesmo tempo, todas tentariam aplicar a mesma migration.
- O usuário do banco da aplicação precisaria de permissão de DDL (`CREATE`, `ALTER`, `DROP`), o que amplia o estrago de uma eventual invasão.
- Migrations destrutivas devem ser revisadas e aplicadas de forma controlada, com backup.

### Migrations bundle no deploy

O pipeline de CD gera um **migrations bundle**: um executável autocontido (`efbundle`) com todas as migrations e o runtime do .NET. O job de deploy roda o bundle contra o banco de produção e só depois publica a API.

```bash
dotnet ef migrations bundle --self-contained -r linux-x64 \
  --project src/Backend/PolicyDesk.Infrastructure \
  --startup-project src/Backend/PolicyDesk.Infrastructure \
  --output efbundle

./efbundle --connection "$DB_CONNECTION"
```

- **Não precisa do SDK nem do código-fonte** no ambiente que aplica: o artefato gerado no CI é o mesmo que roda no deploy.
- **Idempotente**: consulta o `__EFMigrationsHistory` e aplica só o que falta.
- **Migrar antes de publicar** exige migrations compatíveis com a versão anterior da API, que continua no ar durante alguns segundos. Remover ou renomear uma coluna deve ser feito em duas etapas (*expand/contract*).

Detalhes do pipeline em [CI/CD e Deploy](CI-CD-e-Deploy).

### `DesignTimeDbContextFactory`

```csharp
internal class DesignTimeDbContextFactory : IDesignTimeDbContextFactory<PolicyDeskDbContext>
{
    private const string ReferenceConnectionString = "Host=localhost;Port=5432;Database=PolicyDesk";

    public PolicyDeskDbContext CreateDbContext(string[] args)
    {
        var connectionString = Environment.GetEnvironmentVariable("ConnectionStrings__DbConnection");
        // ...
    }
}
```

As ferramentas `dotnet ef` procuram essa fábrica antes de tentar subir a aplicação. Com ela:

- `migrations add`, `migrations script` e `migrations bundle` funcionam sem banco e sem o projeto da API (não abrem conexão).
- `database update` usa a variável de ambiente, se definida.

### Migrations como código gerado

O `.editorconfig` marca a pasta de migrations como gerada:

```ini
[**/Migrations/*.cs]
generated_code = true
```

Assim, os analisadores não cobram estilo de um código que não foi escrito à mão.

---

## Boas práticas aplicadas

| Prática | Onde |
| --- | --- |
| Limites de tamanho iguais na validação e no banco | `FieldLimits` usado em `HasMaxLength` |
| FKs com `Restrict` (sem exclusão em cascata) | Todos os relacionamentos |
| Id gerado pela aplicação (`ValueGeneratedNever`) | Todas as entidades |
| Enums gravados como texto, com check constraint | `PolicyStatus`, `ClaimStatus` |
| Precisão monetária igual na validação e no banco | `MoneyLimits` usado em `HasPrecision` |
| Datas de calendário como `DateOnly` ↔ `date` | Todas as entidades |
| Listagens paginadas com ordenação determinística | Segurados e apólices |
| Leituras sem rastreamento | Repositórios ReadOnly |
| `CancellationToken` em todas as consultas | Todos os repositórios |
| Retornos materializados (`ToListAsync`), nunca `IQueryable` | Todos os repositórios |
