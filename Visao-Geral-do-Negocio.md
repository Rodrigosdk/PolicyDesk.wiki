# Visão Geral do Negócio

Antes de olhar o código, vale entender o problema que ele resolve. Esta página descreve o domínio de seguros na forma como o PolicyDesk o modela.

---

## O domínio em uma frase

Uma **seguradora** cadastra **segurados**, emite **apólices** para eles e, quando acontece um evento coberto, o segurado abre um **sinistro**, que é analisado, aprovado ou negado e, se aprovado, pago.

```mermaid
erDiagram
    SEGURADO ||--o{ APOLICE : "possui"
    APOLICE ||--o{ SINISTRO : "recebe"

    SEGURADO {
        uuid id
        string nome
        string cpf
        date data_nascimento
        string email
        string telefone
        bool ativo
    }
    APOLICE {
        uuid id
        uuid segurado_id
        string descricao
        decimal valor_cobertura
        decimal valor_premio
        date inicio_vigencia
        date fim_vigencia
        enum status
    }
    SINISTRO {
        uuid id
        uuid apolice_id
        string descricao
        decimal valor
        date data_ocorrencia
        enum status
        string motivo_negacao
    }
```

---

## Conceitos

### Segurado (`Policyholder`)

A pessoa física protegida pelo seguro. É identificada pelo **CPF**, que é único na base.

- Um segurado pode ser **inativado** (exclusão lógica). Ele deixa de aparecer nas consultas, mas o registro continua no banco para preservar o histórico das apólices.
- Se alguém tentar cadastrar um CPF que pertence a um segurado inativo, o cadastro **reativa** esse segurado com os dados novos, em vez de criar um registro duplicado.

### Apólice (`Policy`)

O contrato de seguro. Define:

- **Valor de cobertura**: o máximo que a seguradora paga pela apólice, somando todos os sinistros não negados.
- **Valor do prêmio**: o que o segurado paga pela proteção.
- **Vigência**: o intervalo de datas (início e fim) em que a cobertura vale.

Uma apólice nasce **Ativa** e pode ser **Cancelada**. Uma apólice ativa só está **em vigor** em uma data se essa data estiver dentro da vigência.

### O dia de hoje

Todas as regras que falam em "hoje" (data futura, apólice vigente) usam o dia no **fuso horário de negócio**, `America/Sao_Paulo` por padrão. Às 22h de 10/03 em Brasília, em UTC já é 11/03, mas para o sistema hoje ainda é 10/03.

### Sinistro (`Claim`)

O pedido de indenização por um evento ocorrido (um acidente, um furto, um dano). Tem um valor solicitado, uma data de ocorrência e passa por um fluxo de aprovação.

---

## Regras de negócio

As regras abaixo são a especificação funcional do sistema. A coluna **Onde** indica o arquivo em que cada regra é garantida.

### Segurados

| # | Regra | Onde |
| --- | --- | --- |
| S1 | Nome obrigatório, com no máximo 150 caracteres | `Policyholder`, `PolicyholderDataValidator` |
| S2 | CPF obrigatório e válido (dígitos verificadores); aceito com ou sem máscara e armazenado só com dígitos | `CpfValidator` |
| S3 | E-mail válido, com domínio contendo ponto; armazenado em minúsculas | `EmailValidator` |
| S4 | Telefone válido no país de destino (sem `+`, é tratado como brasileiro); sem ramal; armazenado em E.164 | `PhoneValidator` |
| S5 | Data de nascimento obrigatória e não futura (no fuso de negócio) | `Policyholder` |
| S6 | O CPF é único em toda a base (ativos e inativos); repetir o CPF de um segurado ativo é recusado | Índice único em `cpf` + `RegisterOrReactivateAsync` |
| S7 | Não pode haver dois segurados **ativos** com o mesmo e-mail | Índice único filtrado `IX_policyholders_email_active` |
| S8 | Cadastrar um CPF de segurado inativo reativa o registro, mantendo o id original | `PolicyholdersRepository.RegisterOrReactivateAsync` |
| S9 | Não é possível inativar um segurado com apólice ativa vigente ou com vigência futura | `DeactivatePolicyholderUseCase` |
| S10 | O CPF não pode ser alterado depois do cadastro | `Policyholder.Update` não recebe CPF |

### Apólices

| # | Regra | Onde |
| --- | --- | --- |
| P1 | Só pode ser emitida para um segurado existente e **ativo** | `RegisterPolicyUseCase` |
| P2 | Descrição obrigatória (até 500 caracteres) | `Policy` |
| P3 | Cobertura e prêmio maiores que zero, com no máximo 2 casas decimais | `Policy`, `MoneyLimits` |
| P4 | Data de fim posterior à data de início | `Policy` |
| P5 | Uma apólice cancelada não pode ser cancelada de novo | `Policy.Cancel` |

### Sinistros

| # | Regra | Onde |
| --- | --- | --- |
| C1 | Só pode ser aberto em uma apólice existente e **não cancelada** | `RegisterClaimUseCase` |
| C2 | A data de ocorrência deve estar **dentro da vigência** da apólice | `Policy.IsInForce` |
| C3 | A data de ocorrência não pode ser futura (no fuso de negócio) | `RegisterClaimUseCase` |
| C4 | O valor deve ser maior que zero, com no máximo 2 casas decimais | `Claim`, `MoneyLimits` |
| C4.1 | A soma dos sinistros **não negados** da apólice mais o novo valor **não pode exceder a cobertura**. Negar um sinistro libera o saldo | `Policy.RegisterClaim` |
| C5 | Só segue o fluxo de status definido abaixo; qualquer outra transição é recusada | `Claim` |
| C6 | Negar exige um motivo (até 1000 caracteres) | `Claim.Deny` |

---

## Ciclo de vida do sinistro

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Pending: registrar
    Pending --> InAnalysis: StartAnalysis()
    InAnalysis --> Approved: Approve()
    InAnalysis --> Denied: Deny(motivo)
    Approved --> Paid: RegisterPayment()
    Denied --> [*]
    Paid --> [*]
```

| Status (domínio) | Na API | Significado | Próximos passos possíveis |
| --- | --- | --- | --- |
| `Pending` | `Pendente` | Recém-aberto, aguardando triagem | Iniciar análise |
| `InAnalysis` | `EmAnalise` | Um analista está avaliando | Aprovar ou negar |
| `Approved` | `Aprovado` | Indenização aprovada, aguardando pagamento | Registrar pagamento |
| `Denied` | `Negado` | Recusado, com motivo registrado | Nenhum (estado final) |
| `Paid` | `Pago` | Indenização paga | Nenhum (estado final) |

Cada transição registra uma data (`ApprovedAt`, `PaidAt`) ou um dado (`DenialReason`) e atualiza `UpdatedAt`.

## Ciclo de vida da apólice

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Active: emitir
    Active --> Cancelled: Cancel()
    Cancelled --> [*]
```

Na API, os status da apólice aparecem como `Ativa` e `Cancelada`.

## Ciclo de vida do segurado

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Ativo: cadastrar
    Ativo --> Ativo: atualizar
    Ativo --> Inativo: inativar (sem apólice vigente ou futura)
    Inativo --> Ativo: cadastrar o mesmo CPF (reativação)
```

---

## Fora do escopo

Para manter o foco na engenharia, alguns aspectos de um sistema de seguros real não foram implementados:

- Autenticação e autorização de usuários.
- Cálculo atuarial do prêmio (o valor é informado na emissão).
- Múltiplas coberturas por apólice, franquias e carências.
- Pagamentos parciais ou integração com meios de pagamento.

Esses pontos são bons exercícios de extensão. Veja o [Tutorial: Nova Funcionalidade](Tutorial-Nova-Funcionalidade).
