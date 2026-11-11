# Referência da API

Referência completa dos endpoints do PolicyDesk.

- **Base URL (Docker):** `http://localhost:8080`
- **Base URL (produção):** `https://policydesk-api-rodrigo.azurewebsites.net`
- **Formato:** JSON (`application/json`); erros em `application/problem+json`
- **Nomes de propriedades:** `camelCase`, em português, em todos os requests e responses
- **Documentação interativa:** `/swagger` (somente em Development)
- **Especificação OpenAPI:** `/openapi/v1.json` (somente em Development)

---

## Convenções gerais

| Aspecto | Comportamento |
| --- | --- |
| Identificadores | GUIDs. Um id em formato inválido não casa com a rota (`{id:guid}`) e resulta em `404` |
| Datas de calendário | Somente `"2026-05-10"` (`DateOnly`). Uma data com horário, como `"2026-05-10T00:00:00"`, recebe `400` |
| Instantes | ISO 8601 em UTC (`"2026-11-03T14:22:10.512Z"`), nos campos `criadoEm`, `atualizadoEm`, `dataAprovacao` e `dataPagamento` |
| "Hoje" | Calculado no fuso horário de negócio (`America/Sao_Paulo`), não em UTC |
| Strings | Espaços nas pontas são removidos e espaços repetidos viram um só, em todos os campos |
| Valores monetários | `decimal`, sem formatação (`50000.00`), com no máximo 16 dígitos inteiros e 2 casas decimais |
| Status | Texto em português (`Ativa`, `EmAnalise`...) |
| Tamanho máximo do corpo | 64 KB |
| URLs | Minúsculas |
| Cabeçalho `X-Trace-Id` | Presente em **todas** as respostas |
| Cabeçalho `Accept-Language` | `pt-BR` (padrão) ou `en`. Idioma ausente ou não suportado responde em português |

### Códigos de status

| Código | Quando |
| --- | --- |
| `200 OK` | Consulta bem-sucedida |
| `201 Created` | Recurso criado; corpo `{ "id": ... }` e cabeçalho `Location` |
| `204 No Content` | Ação executada, sem corpo de resposta |
| `400 Bad Request` | Validação, regra de negócio ou JSON malformado |
| `404 Not Found` | Recurso inexistente ou rota inválida |
| `409 Conflict` | Conflito de concorrência: o recurso mudou durante a operação |
| `499` | O cliente encerrou a conexão antes da resposta |
| `500 Internal Server Error` | Erro inesperado (detalhes apenas no log) |
| `503 Service Unavailable` | Apenas em `/health`, quando o banco está indisponível |

Detalhes do corpo de erro em [Tratamento de Erros](Tratamento-de-Erros).

### Paginação

As listagens de segurados e apólices são paginadas.

| Query | Tipo | Padrão | Regras |
| --- | --- | --- | --- |
| `pagina` | int | `1` | A partir de 1 |
| `tamanhoPagina` | int | `20` | De 1 a 100 |

Fora desses limites, a resposta é `400`. A ordenação é determinística: data de cadastro e depois id.

```json
{
  "itens": [ ... ],
  "pagina": 1,
  "tamanhoPagina": 20,
  "totalItens": 42,
  "totalPaginas": 3
}
```

---

## Segurados

### `GET /api/segurados`

Lista os segurados **ativos**, paginados.

```
GET /api/segurados?pagina=1&tamanhoPagina=20
```

**Resposta `200`**

```json
{
  "itens": [
    {
      "id": "9b2f3c1e-0d4a-4b8e-9f6a-2c1d3e4f5a6b",
      "nome": "Maria Silva",
      "cpf": "52998224725",
      "dataNascimento": "1990-05-10",
      "email": "maria@exemplo.com",
      "telefone": "+5511987654321",
      "criadoEm": "2026-11-03T14:22:10.512Z",
      "atualizadoEm": null
    }
  ],
  "pagina": 1,
  "tamanhoPagina": 20,
  "totalItens": 1,
  "totalPaginas": 1
}
```

### `GET /api/segurados/{id}`

Busca um segurado ativo.

| Resposta | Quando |
| --- | --- |
| `200` | Mesmo formato de um item da listagem |
| `404` | Não existe ou está inativo |

### `POST /api/segurados`

Cadastra um segurado ou **reativa** um inativo com o mesmo CPF.

**Corpo**

| Campo | Tipo | Obrigatório | Regras |
| --- | --- | --- | --- |
| `nome` | string | ✔️ | Até 150 caracteres |
| `cpf` | string | ✔️ | CPF válido, com ou sem máscara |
| `dataNascimento` | date | ✔️ | Não pode ser futura |
| `email` | string | ✔️ | E-mail válido, até 254 caracteres; único entre ativos |
| `telefone` | string | ✔️ | Válido no país de destino; sem `+`, é tratado como brasileiro; até 20 caracteres, sem ramal |

```json
{
  "nome": "Maria Silva",
  "cpf": "529.982.247-25",
  "dataNascimento": "1990-05-10",
  "email": "Maria@Exemplo.com",
  "telefone": "(11) 98765-4321"
}
```

**Resposta `201`** (com o cabeçalho `Location: /api/segurados/{id}`)

```json
{ "id": "9b2f3c1e-0d4a-4b8e-9f6a-2c1d3e4f5a6b" }
```

| Resposta | Quando |
| --- | --- |
| `201` | Cadastrado ou reativado. Na reativação, devolve o **id original** |
| `400` | Validação; CPF ou e-mail já usado por segurado ativo |

> O CPF é gravado só com dígitos, o e-mail em minúsculas e o telefone em **E.164** (`(11) 98765-4321` → `+5511987654321`). Quem exibe o número precisa formatá-lo.

### `PUT /api/segurados/{id}`

Atualiza os dados de um segurado ativo. **O CPF não pode ser alterado.**

**Corpo**

| Campo | Tipo | Obrigatório |
| --- | --- | --- |
| `nome` | string | ✔️ |
| `dataNascimento` | date | ✔️ |
| `email` | string | ✔️ |
| `telefone` | string | ✔️ |

As regras são as mesmas do cadastro.

| Resposta | Quando |
| --- | --- |
| `204` | Atualizado |
| `400` | Validação ou e-mail já usado por outro segurado ativo |
| `404` | Segurado inexistente ou inativo |
| `409` | O segurado foi alterado por outra operação ao mesmo tempo |

### `DELETE /api/segurados/{id}`

**Inativa** o segurado (exclusão lógica). O registro permanece no banco.

| Resposta | Quando |
| --- | --- |
| `204` | Inativado |
| `400` | Possui apólice ativa vigente hoje (no fuso de negócio) ou com vigência futura |
| `404` | Segurado inexistente ou já inativo |
| `409` | Uma apólice foi emitida para ele durante a operação |

---

## Apólices

### `GET /api/apolices`

Lista apólices, paginadas, com filtros opcionais.

| Query | Tipo | Descrição |
| --- | --- | --- |
| `seguradoId` | GUID | Apenas apólices deste segurado |
| `status` | `Ativa` \| `Cancelada` | Apenas apólices neste status |
| `pagina`, `tamanhoPagina` | int | Ver [Paginação](#paginação) |

```
GET /api/apolices?seguradoId=9b2f3c1e-0d4a-4b8e-9f6a-2c1d3e4f5a6b&status=Ativa&pagina=1
```

**Resposta `200`**

```json
{
  "itens": [
    {
      "id": "1f0e2d3c-4b5a-6978-8796-a5b4c3d2e1f0",
      "seguradoId": "9b2f3c1e-0d4a-4b8e-9f6a-2c1d3e4f5a6b",
      "descricao": "Seguro auto",
      "valorCobertura": 50000.00,
      "valorPremio": 2400.00,
      "inicioVigencia": "2026-01-01",
      "fimVigencia": "2026-12-31",
      "status": "Ativa",
      "criadoEm": "2026-11-03T14:25:00.000Z",
      "atualizadoEm": null
    }
  ],
  "pagina": 1,
  "tamanhoPagina": 20,
  "totalItens": 1,
  "totalPaginas": 1
}
```

| Resposta | Quando |
| --- | --- |
| `200` | Página (possivelmente vazia) |
| `400` | `status` inexistente; `pagina` ou `tamanhoPagina` fora dos limites |

### `GET /api/apolices/{id}`

| Resposta | Quando |
| --- | --- |
| `200` | Mesmo formato de um item da listagem |
| `404` | Apólice inexistente |

### `POST /api/apolices`

Emite uma apólice.

**Corpo**

| Campo | Tipo | Obrigatório | Regras |
| --- | --- | --- | --- |
| `seguradoId` | GUID | ✔️ | Segurado existente e ativo |
| `descricao` | string | ✔️ | Até 500 caracteres |
| `valorCobertura` | decimal | ✔️ | > 0; até 16 dígitos inteiros e 2 casas decimais |
| `valorPremio` | decimal | ✔️ | > 0; até 16 dígitos inteiros e 2 casas decimais |
| `inicioVigencia` | date | ✔️ | — |
| `fimVigencia` | date | ✔️ | Posterior a `inicioVigencia` |

```json
{
  "seguradoId": "9b2f3c1e-0d4a-4b8e-9f6a-2c1d3e4f5a6b",
  "descricao": "Seguro auto",
  "valorCobertura": 50000,
  "valorPremio": 2400,
  "inicioVigencia": "2026-01-01",
  "fimVigencia": "2026-12-31"
}
```

**Resposta `201`** (com o cabeçalho `Location: /api/apolices/{id}`)

```json
{ "id": "1f0e2d3c-4b5a-6978-8796-a5b4c3d2e1f0" }
```

| Resposta | Quando |
| --- | --- |
| `201` | Emitida |
| `400` | Validação (inclusive mais de 2 casas decimais) ou segurado inativo |
| `404` | Segurado inexistente |
| `409` | O segurado foi inativado durante a operação |

### `POST /api/apolices/{id}/cancelamento`

Cancela a apólice. Sem corpo.

| Resposta | Quando |
| --- | --- |
| `204` | Cancelada |
| `400` | Já estava cancelada |
| `404` | Apólice inexistente |
| `409` | Alterada por outra operação ao mesmo tempo |

---

## Sinistros

### `POST /api/apolices/{id}/sinistros`

Abre um sinistro na apólice `{id}`.

**Corpo**

| Campo | Tipo | Obrigatório | Regras |
| --- | --- | --- | --- |
| `descricao` | string | ✔️ | Até 500 caracteres |
| `valor` | decimal | ✔️ | > 0; até 2 casas decimais; cabe no **saldo disponível** da cobertura |
| `dataOcorrencia` | date | ✔️ | Não futura (no fuso de negócio) e dentro da vigência |

O saldo disponível é a cobertura menos a soma dos sinistros da apólice que **não foram negados**. Negar um sinistro libera o valor dele.

```json
{
  "descricao": "Colisão traseira no estacionamento",
  "valor": 8000,
  "dataOcorrencia": "2026-10-15"
}
```

**Resposta `201`** (com o cabeçalho `Location: /api/sinistros/{id}`)

```json
{ "id": "7c6b5a49-3827-4615-9504-f3e2d1c0b9a8" }
```

| Resposta | Quando |
| --- | --- |
| `201` | Registrado com status `Pendente` |
| `400` | Validação; apólice cancelada; data fora da vigência; valor acima do saldo da cobertura |
| `404` | Apólice inexistente |
| `409` | Outro sinistro da mesma apólice foi gravado ao mesmo tempo |

### `GET /api/apolices/{id}/sinistros`

Lista os sinistros da apólice, do mais antigo para o mais recente. Não é paginada: uma apólice tem poucos sinistros.

**Resposta `200`**

```json
[
  {
    "id": "7c6b5a49-3827-4615-9504-f3e2d1c0b9a8",
    "apoliceId": "1f0e2d3c-4b5a-6978-8796-a5b4c3d2e1f0",
    "descricao": "Colisão traseira no estacionamento",
    "valor": 8000.00,
    "dataOcorrencia": "2026-10-15",
    "status": "Aprovado",
    "motivoNegacao": null,
    "dataAprovacao": "2026-11-03T15:01:44.120Z",
    "dataPagamento": null,
    "criadoEm": "2026-11-03T14:30:00.000Z",
    "atualizadoEm": "2026-11-03T15:01:44.120Z"
  }
]
```

| Resposta | Quando |
| --- | --- |
| `200` | Lista (possivelmente vazia) |
| `404` | Apólice inexistente |

### `GET /api/sinistros/{id}`

| Resposta | Quando |
| --- | --- |
| `200` | Mesmo formato de um item da listagem |
| `404` | Sinistro inexistente |

### Transições de status

Todas são `POST`, sem corpo (exceto a negação), e respondem `204` em caso de sucesso.

| Endpoint | De | Para | Corpo |
| --- | --- | --- | --- |
| `POST /api/sinistros/{id}/analise` | `Pendente` | `EmAnalise` | — |
| `POST /api/sinistros/{id}/aprovacao` | `EmAnalise` | `Aprovado` | — |
| `POST /api/sinistros/{id}/negacao` | `EmAnalise` | `Negado` | `{ "motivo": "..." }` |
| `POST /api/sinistros/{id}/pagamento` | `Aprovado` | `Pago` | — |

**Corpo da negação**

| Campo | Tipo | Obrigatório | Regras |
| --- | --- | --- | --- |
| `motivo` | string | ✔️ | Até 1000 caracteres |

```json
{ "motivo": "Evento não coberto pela apólice." }
```

**Respostas comuns às transições**

| Resposta | Quando |
| --- | --- |
| `204` | Transição realizada |
| `400` | O sinistro não está no status de origem exigido; motivo ausente (negação) |
| `404` | Sinistro inexistente |
| `409` | Outra transição foi gravada ao mesmo tempo |

---

## Health check

### `GET /health`

| Resposta | Corpo | Quando |
| --- | --- | --- |
| `200` | `Healthy` | API e banco operacionais |
| `503` | `Unhealthy` | Banco inacessível |

É também o endpoint usado pelo smoke test do pipeline de deploy (ver [CI/CD e Deploy](CI-CD-e-Deploy)).

---

## Pontos de atenção do contrato

Itens que um consumidor deve conhecer, registrados como melhorias possíveis:

- **API sem versionamento**: as mudanças de contrato (nomes em português, paginação, datas sem horário) foram feitas sem `/v2`. Um consumidor antigo quebra.
- **Telefone em E.164**: a resposta não preserva a formatação digitada.
- **Datas calculadas no fuso de negócio**: um cliente que calcule "hoje" em UTC (por exemplo, `new Date().toISOString()`) recebe "data futura" entre 21h e meia-noite no horário de Brasília.
- **Sinistros de uma apólice sem paginação**: a listagem devolve todos os registros.
