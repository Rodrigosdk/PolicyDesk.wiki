# Primeiros passos: colocando o PolicyDesk para rodar

> **Para quem é este artigo:** para quem quer rodar o projeto pela primeira vez, mesmo sem experiência com .NET, Docker ou PostgreSQL.
>
> **O que você vai aprender:** o que cada ferramenta faz, duas formas de subir a aplicação, como configurá-la e um roteiro para conversar com a API usando o terminal.

---

## O que vamos colocar no ar

O PolicyDesk é uma **API REST**. Vale entender as duas palavras:

- **API** (*Application Programming Interface*) é um programa feito para ser usado por outros programas, não por pessoas. Não tem telas. Quem usa a API é, por exemplo, um site, um aplicativo de celular ou outro sistema.
- **REST** é um estilo de API que usa o protocolo da web, o **HTTP**. Cada coisa do sistema tem um endereço (uma URL, como `/api/segurados`), e você diz o que quer fazer com ela pelo **método** HTTP: `GET` para ler, `POST` para criar ou executar uma ação, `PUT` para atualizar, `DELETE` para remover. Os dados vão e voltam em **JSON**, um formato de texto simples.

Para funcionar, a API precisa de um **banco de dados**, onde guarda segurados, apólices e sinistros. O PolicyDesk usa o **PostgreSQL**.

```mermaid
flowchart LR
    C["Você<br/>(curl, navegador, Swagger)"] -- "HTTP + JSON" --> API["PolicyDesk.Api<br/>porta 8080"]
    API -- "SQL" --> DB[("PostgreSQL<br/>porta 5432")]
```

---

## As ferramentas, e por que cada uma é necessária

| Ferramenta | O que é | Para que serve aqui | Obrigatória? |
| --- | --- | --- | --- |
| [Docker](https://www.docker.com/) | Roda programas dentro de **contêineres**: caixas isoladas que já vêm com tudo de que o programa precisa | Subir o PostgreSQL (e a API) sem instalar nada direto na sua máquina | Sim |
| Docker Compose | Parte do Docker que sobe **vários** contêineres de uma vez, descritos em um arquivo YAML | Subir API e banco com um comando | Vem com o Docker |
| [.NET SDK 10](https://dotnet.microsoft.com/download) | O kit de desenvolvimento da plataforma .NET, da Microsoft: compilador C#, ferramentas de teste e de execução | Compilar, rodar fora do Docker e rodar os testes | Só para desenvolver |
| `dotnet-ef` | Ferramenta de linha de comando do Entity Framework Core | Criar e aplicar **migrations** (mudanças no banco) | Só para mexer no banco |
| Uma IDE | Editor com recursos de programação | Rider, Visual Studio ou VS Code com a extensão C# Dev Kit | Recomendada |

> 💡 **Por que Docker?** Sem ele, você teria que instalar o PostgreSQL, criar usuário, criar banco e configurar a porta, e cada pessoa da equipe faria isso de um jeito. Com o Docker, todo mundo roda **exatamente** o mesmo banco, na mesma versão, com um comando. E, quando você termina, apaga o contêiner sem deixar rastro.

### Versões fixadas no repositório

Dois arquivos na raiz garantem que todo mundo use as mesmas versões das ferramentas:

- **`global.json`** diz qual SDK do .NET usar (`10.0.100` ou mais novo dentro do .NET 10). Se você tiver o .NET 9 instalado, o comando `dotnet` vai avisar que falta o 10, em vez de compilar com a versão errada.
- **`.config/dotnet-tools.json`** é o *manifesto de ferramentas locais*. Ele declara o `dotnet-ef` na versão 10.0.15. Você não instala nada globalmente: basta rodar `dotnet tool restore` na pasta do projeto.

---

## Opção 1: tudo no Docker (o jeito mais rápido)

Use esta opção se você só quer ver a API funcionando, sem abrir o código.

```bash
git clone https://github.com/Rodrigosdk/PolicyDesk.git
cd PolicyDesk
docker compose -f docker/compose.yml up --build
```

O que cada parte faz:

- `docker compose`: chama o Compose.
- `-f docker/compose.yml`: diz qual arquivo usar. Os arquivos do Docker ficam na pasta `docker/`.
- `up`: sobe os serviços descritos no arquivo.
- `--build`: compila a imagem da API antes de subir, para pegar o código mais recente.

O arquivo descreve dois **serviços** (contêineres):

| Serviço | Imagem | Porta | O que faz |
| --- | --- | --- | --- |
| `db` | `postgres:17-alpine` | 5432 | O banco. Os dados ficam em um **volume** chamado `policy-desk-data`, que sobrevive quando o contêiner é recriado. Um *health check* (`pg_isready`) avisa quando o banco está pronto |
| `api` | Construída a partir do `docker/Dockerfile` | 8080 | A API. Só sobe depois que o banco responde ao *health check*, para não tentar conectar em um banco que ainda está iniciando |

Quando aparecer no terminal algo como `Now listening on: http://[::]:8080`, abra:

- http://localhost:8080/swagger: o **Swagger UI**, uma página que lista todos os endpoints e deixa você testá-los clicando em "Try it out".
- http://localhost:8080/health: deve mostrar `Healthy`.

> A API roda no ambiente `Development` dentro do Compose. Nesse ambiente, o Swagger fica disponível e as **migrations** (os comandos que criam as tabelas) rodam sozinhas quando a API sobe. Em produção, as migrations não rodam ao subir, e o Swagger só aparece porque a variável `Swagger__Enabled` vem ligada.

Para parar, aperte `Ctrl+C`. Para apagar os contêineres, use `docker compose -f docker/compose.yml down`. Os dados continuam no volume. Para apagar também os dados, acrescente `-v`.

### Com as ferramentas de desenvolvimento

Um segundo arquivo, `docker/compose.dev.yml`, **complementa** o primeiro com duas ferramentas úteis para estudar o sistema:

```bash
docker compose -f docker/compose.yml -f docker/compose.dev.yml up -d --build
```

Quando você passa dois `-f`, o Compose junta os arquivos: o segundo acrescenta serviços e configurações ao primeiro. O `-d` (*detached*) roda tudo em segundo plano e devolve o terminal.

| Serviço | Endereço | O que é |
| --- | --- | --- |
| `dashboard` (Aspire Dashboard) | http://localhost:18888 | Mostra os logs, os *traces* (o caminho de cada requisição, inclusive o SQL executado) e as métricas da API. Veja [Observabilidade](Observabilidade) |
| `pgadmin` | http://localhost:5050 | Interface web para olhar o banco: tabelas, dados, consultas. O servidor **PolicyDesk (local)** já aparece cadastrado; na primeira conexão, informe a senha `policy-desk-local` |

O Compose usa o nome de projeto fixo `policydesk`, então os dois modos compartilham o mesmo volume de dados.

---

## Opção 2: a API na sua máquina, com `dotnet run`

Use esta opção para desenvolver: você pode colocar *breakpoints*, alterar o código e reiniciar rápido. O banco continua no Docker.

```bash
# 1. Suba só o banco e as ferramentas, sem a API
docker compose -f docker/compose.yml -f docker/compose.dev.yml up -d db dashboard pgadmin

# 2. Informe a connection string e a chave do token (veja a explicação abaixo)
dotnet user-secrets set "ConnectionStrings:DbConnection" \
  "Host=localhost;Port=5432;Database=PolicyDesk;Username=admin;Password=policy-desk-local" \
  --project src/Backend/PolicyDesk.Api
dotnet user-secrets set "Jwt:SigningKey" "$(openssl rand -base64 48)" \
  --project src/Backend/PolicyDesk.Api

# 3. Rode a API
dotnet run --project src/Backend/PolicyDesk.Api
```

A API sobe em http://localhost:5045 (com o Swagger em `/swagger`).

**O que é uma connection string?** É o "endereço completo" do banco: onde ele está (`Host`, `Port`), qual banco usar (`Database`) e com que usuário e senha entrar. A API precisa dela para se conectar.

**O que é a `Jwt:SigningKey`?** A chave secreta com que a API assina os tokens de acesso. Quem a tiver consegue emitir tokens válidos, por isso ela nunca vai para o Git. O `openssl rand -base64 48` gera 48 bytes aleatórios; a API exige pelo menos 32. No Docker Compose, uma chave padrão só para uso local já vem configurada. Veja [Autenticação e usuários](Autenticacao-e-Usuarios#a-configuração).

**O que são User Secrets?** Um lugar fora da pasta do projeto, no seu usuário do sistema operacional, onde o .NET guarda configurações sensíveis em desenvolvimento. Assim, a senha não vai parar no Git por acidente. Em produção, o mesmo valor vem de uma variável de ambiente.

O arquivo `Properties/launchSettings.json` já define duas coisas para o `dotnet run`: o ambiente `Development` e o endereço do Aspire Dashboard (`OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317`). Por isso a telemetria aparece no dashboard mesmo com a API fora do Docker.

---

## Como a configuração funciona

O .NET lê configurações de várias **fontes**, em camadas. Uma fonte mais abaixo na lista sobrescreve as de cima:

1. `appsettings.json`: valores padrão, versionados no Git.
2. `appsettings.Development.json`: ajustes para desenvolvimento (só vale no ambiente `Development`).
3. User Secrets: só em desenvolvimento.
4. Variáveis de ambiente: como produção e o Docker passam configurações.

As chaves usam `:` para indicar hierarquia (`ConnectionStrings:DbConnection`). Em variáveis de ambiente, o `:` vira `__` (dois sublinhados), porque nem todo sistema aceita `:` no nome: `ConnectionStrings__DbConnection`.

| Chave | Obrigatória | O que configura |
| --- | --- | --- |
| `ConnectionStrings:DbConnection` | Sim | Onde está o PostgreSQL e como entrar nele |
| `Business:TimeZone` | Sim (já vem no `appsettings.json`) | O fuso usado para decidir que dia é hoje. Padrão: `America/Sao_Paulo` |
| `Jwt:SigningKey` | Sim | A chave que assina os tokens, com pelo menos 32 bytes. No Compose, vem de `JWT_SIGNING_KEY`, com um padrão só para uso local |
| `Jwt:Issuer`, `Jwt:Audience`, `Jwt:ExpirationMinutes` | Sim (já vêm no `appsettings.json`) | Emissor e audiência do token (`PolicyDesk`) e a validade em minutos (`60`) |
| `ASPNETCORE_ENVIRONMENT` | Não | `Development` liga o Swagger e os logs legíveis (em outros ambientes, o Swagger depende de `Swagger__Enabled=true`). Fora de `Production`, as migrations rodam ao subir |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Não | Para onde enviar logs, traces e métricas. Sem ela, nada é enviado |
| `POSTGRES_PASSWORD` | Não | A senha do banco no Docker Compose. Padrão: `policy-desk-local` |

### Fail fast: a aplicação se recusa a subir mal configurada

A connection string, o fuso horário e a seção `Jwt` são **validados no momento em que a API sobe**. Se a connection string faltar, se o fuso não existir (por exemplo, `America/Inexistente`) ou se a chave do token tiver menos de 32 bytes, a API não sobe e mostra uma mensagem dizendo o que configurar.

Esse comportamento se chama **fail fast** (falhar rápido). A alternativa seria a API subir normalmente e quebrar só na primeira requisição que usasse o banco, talvez horas depois, com um erro confuso. É bem melhor descobrir o problema na hora do deploy, com uma mensagem clara. O artigo [Design Patterns › Options Pattern](Design-Patterns#options-pattern) mostra como isso é feito.

---

## Seu primeiro fluxo completo, pelo terminal

Agora vamos percorrer o ciclo inteiro do negócio (cadastrar, segurar, abrir sinistro e pagar) usando o **curl**, um programa de linha de comando que faz requisições HTTP. Se preferir, faça o mesmo pelo Swagger.

```bash
API=http://localhost:8080/api
```

**0. Crie seu usuário e guarde o token.** Todo endpoint de negócio exige um token de acesso, e o cadastro já devolve um:

```bash
curl -X POST $API/usuarios -H "Content-Type: application/json" -d '{
  "nome": "Ana Analista",
  "email": "ana@exemplo.com",
  "senha": "Senha@123"
}'
```

A resposta traz `"token": { "accessToken": "eyJ..." }`. Copie o valor do `accessToken` e guarde-o em uma variável, junto com o cabeçalho:

```bash
AUTH="Authorization: Bearer <ACCESS_TOKEN>"
```

Se você tiver o `jq` instalado, dá para fazer os dois passos de uma vez:

```bash
AUTH="Authorization: Bearer $(curl -s -X POST $API/autenticacao/entrar -H "Content-Type: application/json" \
  -d '{ "email": "ana@exemplo.com", "senha": "Senha@123" }' | jq -r .token.accessToken)"
```

O token vale por 60 minutos. Depois disso, as chamadas passam a responder `401`: entre de novo em `POST $API/autenticacao/entrar` para pegar outro. Todos os comandos abaixo levam `-H "$AUTH"`.

**1. Cadastre uma segurada.**

```bash
curl -i -X POST $API/segurados -H "$AUTH" -H "Content-Type: application/json" -d '{
  "nome": "Maria Silva",
  "cpf": "529.982.247-25",
  "dataNascimento": "1990-05-10",
  "email": "maria@exemplo.com",
  "telefone": "(11) 98765-4321"
}'
```

- `-i` mostra os cabeçalhos da resposta, além do corpo.
- `-X POST` escolhe o método.
- `-H` adiciona um cabeçalho: aqui, o token de acesso e o aviso de que o corpo é JSON.
- `-d` é o corpo da requisição.

A resposta deve ser `HTTP/1.1 201 Created`, com o corpo `{ "id": "..." }` e um cabeçalho `Location` apontando para o novo recurso. Guarde o `id`.

**2. Veja como ela foi gravada.**

```bash
curl -H "$AUTH" "$API/segurados?pagina=1&tamanhoPagina=10"
```

Repare em três detalhes: o CPF voltou só com dígitos (`52998224725`), o e-mail está em minúsculas, e o telefone está no formato internacional (`+5511987654321`). O sistema **normaliza** os dados na entrada. Repare também que a lista vem dentro de um objeto com `itens`, `pagina` e `totalItens`: as listagens são **paginadas**.

**3. Emita uma apólice para ela.**

```bash
curl -X POST $API/apolices -H "$AUTH" -H "Content-Type: application/json" -d '{
  "seguradoId": "<ID_DA_SEGURADA>",
  "descricao": "Seguro auto",
  "valorCobertura": 50000,
  "valorPremio": 2400,
  "inicioVigencia": "2026-01-01",
  "fimVigencia": "2026-12-31"
}'
```

**4. Abra um sinistro na apólice.**

```bash
curl -X POST $API/apolices/<ID_DA_APOLICE>/sinistros -H "$AUTH" -H "Content-Type: application/json" -d '{
  "descricao": "Colisão traseira",
  "valor": 8000,
  "dataOcorrencia": "2026-10-15"
}'
```

A data de ocorrência precisa estar dentro da vigência e não pode ser futura.

**5. Leve o sinistro até o pagamento.**

```bash
curl -X POST -H "$AUTH" $API/sinistros/<ID_DO_SINISTRO>/analise
curl -X POST -H "$AUTH" $API/sinistros/<ID_DO_SINISTRO>/aprovacao
curl -X POST -H "$AUTH" $API/sinistros/<ID_DO_SINISTRO>/pagamento
```

Cada comando responde `204 No Content`: deu certo, e não há nada para devolver.

**6. Confira o resultado.**

```bash
curl -H "$AUTH" $API/sinistros/<ID_DO_SINISTRO>
```

O `status` deve ser `Pago`, com `dataAprovacao` e `dataPagamento` preenchidas.

### Agora, tente dar errado

Aprender como o sistema recusa coisas é tão importante quanto vê-lo funcionar:

| Tente | O que deve acontecer |
| --- | --- |
| Repetir qualquer chamada sem `-H "$AUTH"` | `401`: é necessário estar autenticado |
| Entrar com a senha errada | `401`: "E-mail ou senha inválidos." |
| Pagar um sinistro recém-aberto | `400`: só sinistros aprovados podem ser pagos |
| Abrir sinistros que, somados, passem dos R$ 50.000 | `400`: o valor excede o saldo da cobertura |
| Enviar `"dataOcorrencia": "2026-10-15T00:00:00"` | `400`: datas não aceitam horário |
| Inativar (`DELETE /api/segurados/{id}`) a Maria com a apólice em vigor | `400`: ela tem apólice ativa |
| Repetir qualquer erro com `-H "Accept-Language: en"` | A mesma mensagem, em inglês |
| `curl -i -H "$AUTH" $API/segurados/00000000-0000-0000-0000-000000000000` | `404`, com o corpo de erro padrão |

Todas as respostas de erro têm o mesmo formato, explicado em [Tratamento de Erros](Tratamento-de-Erros). Todas trazem o cabeçalho `X-Trace-Id`: copie esse valor e procure no Aspire Dashboard para ver tudo o que aconteceu naquela requisição.

---

## Comandos do dia a dia

```bash
# Restaurar as ferramentas locais (dotnet-ef)
dotnet tool restore

# Compilar. Qualquer aviso do compilador é tratado como erro
dotnet build

# Rodar todos os testes (o Docker precisa estar rodando)
dotnet test

# Rodar só os testes rápidos, que não precisam de Docker
dotnet test tests/src/PolicyDesk.Domain.Tests
dotnet test tests/src/PolicyDesk.Application.Tests

# Rodar só os testes cujo nome contém um texto
dotnet test --filter "FullyQualifiedName~ClaimWorkflow"

# Medir a cobertura de código
dotnet test --collect:"XPlat Code Coverage"
```

### Migrations: mudando a estrutura do banco

Uma **migration** é um arquivo de código que descreve uma mudança na estrutura do banco (criar uma tabela, adicionar uma coluna) de um jeito versionado, como um commit para o banco. O Entity Framework compara as classes do código com a última migration e gera a próxima.

```bash
# Criar uma migration nova depois de mudar uma entidade ou um mapeamento
dotnet ef migrations add NomeDaMudanca \
  --project src/Backend/PolicyDesk.Infrastructure \
  --output-dir DataAccess/Migrations

# Ver o SQL que seria executado, sem executar nada
dotnet ef migrations script --idempotent \
  --project src/Backend/PolicyDesk.Infrastructure \
  --output migrations.sql

# Gerar o executável de migrations usado no deploy
dotnet ef migrations bundle --self-contained -r linux-x64 \
  --project src/Backend/PolicyDesk.Infrastructure \
  --startup-project src/Backend/PolicyDesk.Infrastructure

# Aplicar as migrations em um banco específico
ConnectionStrings__DbConnection="Host=...;..." \
  dotnet ef database update --project src/Backend/PolicyDesk.Infrastructure
```

Os dois primeiros comandos **não precisam de banco rodando**. O artigo [Persistência e Banco de Dados](Persistencia-e-Banco-de-Dados#migrations-versionando-a-estrutura-do-banco) explica o porquê, e como as migrations chegam à produção.

---

## Quando algo dá errado

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| `port is already allocated` ao subir o Compose | Outro programa já usa a porta 5432 ou 8080 (talvez um PostgreSQL instalado na máquina) | Pare o outro programa ou mude a porta no `compose.yml` |
| A API sai logo depois de subir, falando de `ConnectionStrings:DbConnection` | A connection string não foi configurada | Refaça o passo 2 da Opção 2 |
| A API sai logo depois de subir, falando da seção `Jwt` | Falta a `Jwt:SigningKey`, ou ela tem menos de 32 bytes | Refaça o passo 2 da Opção 2 |
| `401` em toda chamada | Falta o cabeçalho `Authorization`, ou o token venceu (60 minutos) | Entre de novo e atualize a variável `AUTH` |
| Os testes falham com erro de Docker | O Docker não está rodando | Inicie o Docker e rode de novo |
| `A compatible .NET SDK was not found` | Falta o .NET 10 | Instale o .NET SDK 10 |
| `400` em toda data enviada | A data foi enviada com horário | Use só `"AAAA-MM-DD"` |

---

## Resumo

- O PolicyDesk é uma API REST que guarda dados em um PostgreSQL.
- O Docker sobe tudo com um comando; o `compose.dev.yml` acrescenta o dashboard de telemetria e o pgAdmin.
- Configurações vêm em camadas, e as obrigatórias são validadas na subida (**fail fast**).
- Todo endpoint de negócio exige o token de acesso que o cadastro de usuário e o login devolvem.
- O sistema normaliza o que recebe (CPF, e-mail, telefone) e recusa o que quebra as regras, sempre com o mesmo formato de erro.

## Próximos passos

- Para entender como o código está organizado: [Arquitetura](Arquitetura).
- Para conhecer todos os endpoints: [Referência da API](Referencia-da-API).
- Para publicar na nuvem: [CI/CD e Deploy](CI-CD-e-Deploy).
