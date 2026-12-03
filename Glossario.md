# Glossário

Os termos de negócio e técnicos usados no PolicyDesk e nesta wiki, cada um com um link para o artigo que o explica em detalhe. Use esta página como um dicionário: quando um termo não estiver claro em algum artigo, procure-o aqui.

---

## Negócio (seguros)

| Termo | Inglês no código | Definição |
| --- | --- | --- |
| **Segurado** | `Policyholder` | Pessoa protegida pelo seguro e titular da apólice |
| **Apólice** | `Policy` | Contrato de seguro, com cobertura, prêmio e vigência |
| **Sinistro** | `Claim` | Ocorrência de um evento coberto e o pedido de indenização correspondente |
| **Cobertura** | `CoverageAmount` | Valor máximo que a seguradora paga pela apólice, somando os sinistros não negados |
| **Saldo da cobertura** | `RegisterClaim(amount, committedAmount)` | Cobertura menos a soma dos sinistros não negados; limite para um novo sinistro |
| **Prêmio** | `PremiumAmount` | Valor pago pelo segurado pela proteção. Não confundir com "prêmio" no sentido de recompensa |
| **Vigência** | `StartDate` / `EndDate` | Período em que a apólice cobre eventos |
| **Em vigor** | `IsInForce` | Apólice não cancelada cuja vigência inclui a data considerada |
| **Indenização** | — | Valor pago ao segurado em razão de um sinistro aprovado |
| **Negação** | `Deny` | Recusa do sinistro, com motivo |
| **Cancelamento** | `Cancel` | Encerramento antecipado da apólice |
| **Inativação** | `Deactivate` | Exclusão lógica do segurado ou do usuário |
| **Fuso de negócio** | `BusinessClock`, `Business:TimeZone` | Fuso usado para decidir que dia é hoje (`America/Sao_Paulo`) |
| **CPF** | `Cpf` | Cadastro de Pessoas Físicas: identificador de 11 dígitos, sendo os 2 últimos verificadores |

---

## Técnicos

| Termo | Definição | Veja |
| --- | --- | --- |
| **Agregado** | Grupo de objetos tratado como unidade de consistência, acessado por uma raiz | [Modelo de Domínio](Modelo-de-Dominio#agregados-onde-termina-cada-entidade) |
| **Always-Valid** | Princípio de que uma entidade nunca existe em estado inválido | [Design Patterns](Design-Patterns#always-valid-entity-e-guard-clauses) |
| **Argon2id** | Função de hash lenta de propósito, recomendada para guardar senhas; resiste a ataques com placas de vídeo | [Autenticação e usuários](Autenticacao-e-Usuarios#senhas-nunca-são-guardadas-só-o-hash-delas) |
| **Autenticação** | Confirmar quem está fazendo a requisição | [Autenticação e usuários](Autenticacao-e-Usuarios) |
| **Autorização** | Decidir se quem está autenticado pode fazer a operação pedida | [Autenticação e usuários](Autenticacao-e-Usuarios) |
| **Anemic Domain Model** | Antipadrão em que entidades só têm dados e a lógica fica em serviços | [Design Patterns](Design-Patterns#domínio-rico-vs-domínio-anêmico) |
| **Artefato** | Resultado empacotado de um job do pipeline (o bundle de migrations, o relatório de cobertura), reaproveitado nos jobs seguintes | [CI/CD e Deploy](CI-CD-e-Deploy) |
| **GHCR** | *GitHub Container Registry* (`ghcr.io`): o registro de imagens Docker do GitHub, onde fica a imagem da API | [CI/CD e Deploy](CI-CD-e-Deploy#2-bundle-de-migrations-e-imagem-docker-em-paralelo) |
| **Imagem Docker** | Pacote com a aplicação e tudo de que ela precisa para rodar, gerado a partir do Dockerfile | [Qualidade e Convenções](Qualidade-e-Convencoes#o-dockerfile-explicado) |
| **AsNoTracking** | Consulta do EF Core que não registra as entidades no change tracker | [Persistência](Persistencia-e-Banco-de-Dados#rastreamento-o-ef-core-está-vigiando-seus-objetos) |
| **Bearer token** | Token enviado no cabeçalho `Authorization: Bearer ...`; quem o porta é tratado como o dono | [Autenticação e usuários](Autenticacao-e-Usuarios#o-token-um-crachá-que-a-api-consegue-conferir-sozinha) |
| **Captive dependency** | Serviço de vida longa que prende uma dependência de vida curta | [Arquitetura](Arquitetura#por-que-scoped-e-por-que-não-singleton-ou-transient) |
| **CD** | *Continuous Delivery/Deployment*: publicação automática de cada versão aprovada | [CI/CD e Deploy](CI-CD-e-Deploy) |
| **Change tracker** | Mecanismo do EF Core que detecta alterações em entidades carregadas | [Persistência](Persistencia-e-Banco-de-Dados) |
| **Claim (de um token)** | Uma afirmação dentro de um JWT, como `sub` (o id do usuário) ou `exp` (a validade). Não confundir com `Claim`, o sinistro | [Autenticação e usuários](Autenticacao-e-Usuarios#jwt-o-formato-do-token) |
| **Check constraint** | Restrição do banco que recusa valores fora de uma condição (`status IN (...)`) | [Persistência](Persistencia-e-Banco-de-Dados#status-como-texto-protegido-por-check-constraint) |
| **CI** | *Continuous Integration*: build e testes automáticos a cada mudança | [CI/CD e Deploy](CI-CD-e-Deploy) |
| **Composition Root** | Ponto único em que o grafo de dependências é montado | [Design Patterns](Design-Patterns#composition-root) |
| **CQS** | *Command-Query Separation*: métodos ou consultam ou alteram | [Design Patterns](Design-Patterns#repositórios-segregados-isp--cqs) |
| **Correlation ID** | Identificador que liga todos os registros de uma requisição | [Observabilidade](Observabilidade#o-traceid-um-fio-que-liga-tudo) |
| **`DateOnly`** | Tipo do .NET para uma data de calendário, sem horário nem fuso | [Modelo de Domínio](Modelo-de-Dominio) |
| **DTO** | *Data Transfer Object*: objeto só de dados para cruzar fronteiras | [Design Patterns](Design-Patterns#dto-e-mapeamento-manual) |
| **E.164** | Formato internacional de telefone: `+`, código do país e número, só com dígitos (`+5511987654321`) | [Modelo de Domínio](Modelo-de-Dominio#phonevalidator) |
| **Fail fast** | Falhar o quanto antes, com erro claro, em vez de seguir com estado inválido | [Primeiros Passos](Primeiros-Passos#fail-fast-a-aplicação-se-recusa-a-subir-mal-configurada) |
| **Fallback policy** | Política de autorização aplicada a todo endpoint sem atributo próprio; no PolicyDesk, exige usuário autenticado | [Autenticação e usuários](Autenticacao-e-Usuarios#a-validação-todo-endpoint-nasce-protegido) |
| **Guard clause** | Verificação de pré-condição no início de um método, com saída antecipada | [Design Patterns](Design-Patterns#always-valid-entity-e-guard-clauses) |
| **Hash de senha** | Conta de mão única aplicada à senha antes de guardá-la; no login, a senha digitada passa pela mesma conta e os resultados são comparados | [Autenticação e usuários](Autenticacao-e-Usuarios#senhas-nunca-são-guardadas-só-o-hash-delas) |
| **Health check** | Endpoint que informa se a aplicação e suas dependências estão operacionais | [Observabilidade](Observabilidade#health-check-você-está-vivo) |
| **Idempotente** | Operação que produz o mesmo resultado se repetida | [Primeiros Passos](Primeiros-Passos#migrations-mudando-a-estrutura-do-banco) |
| **Índice parcial** | Índice do PostgreSQL que cobre só as linhas que atendem a um `WHERE` | [Persistência](Persistencia-e-Banco-de-Dados#índices) |
| **Invariante** | Condição que deve ser sempre verdadeira para um objeto | [Modelo de Domínio](Modelo-de-Dominio) |
| **ISP** | *Interface Segregation Principle*: clientes não devem depender do que não usam | [Design Patterns](Design-Patterns#solid-no-policydesk) |
| **JWT** | *JSON Web Token* (RFC 7519): token com cabeçalho, carga e assinatura, usado como credencial nas requisições | [Autenticação e usuários](Autenticacao-e-Usuarios#jwt-o-formato-do-token) |
| **LGPD** | Lei Geral de Proteção de Dados (Lei nº 13.709/2018) | [Observabilidade](Observabilidade#logs-o-diário-de-bordo) |
| **Lost update** | Anomalia em que uma gravação concorrente sobrescreve outra sem perceber | [Design Patterns](Design-Patterns#optimistic-offline-lock) |
| **Migrations bundle** | Executável autocontido do EF Core que aplica as migrations pendentes | [Persistência](Persistencia-e-Banco-de-Dados#o-migrations-bundle) |
| **Migration** | Alteração versionada do esquema do banco | [Persistência](Persistencia-e-Banco-de-Dados#migrations-versionando-a-estrutura-do-banco) |
| **OIDC** | *OpenID Connect*: no pipeline, troca um token temporário do GitHub por um acesso à Azure, sem senha guardada | [CI/CD e Deploy](CI-CD-e-Deploy#autenticação-na-azure-com-oidc) |
| **OTLP** | *OpenTelemetry Protocol*: protocolo de envio de telemetria | [Observabilidade](Observabilidade) |
| **Paginação por offset** | Paginação com `Skip`/`Take`: pula as linhas das páginas anteriores | [Persistência](Persistencia-e-Banco-de-Dados#paginação-não-traga-a-tabela-inteira) |
| **Persistence ignorance** | Domínio que não conhece a forma como é persistido | [Persistência](Persistencia-e-Banco-de-Dados#o-mapeamento-dizendo-ao-ef-como-cada-classe-vira-tabela) |
| **ProblemDetails** | Formato padrão de erro em APIs HTTP (RFC 9457) | [Tratamento de Erros](Tratamento-de-Erros) |
| **Salt** | Valor aleatório misturado a cada senha antes do hash, para que senhas iguais tenham hashes diferentes | [Autenticação e usuários](Autenticacao-e-Usuarios#senhas-nunca-são-guardadas-só-o-hash-delas) |
| **Scoped** | Tempo de vida de DI: uma instância por requisição | [Arquitetura](Arquitetura#por-que-scoped-e-por-que-não-singleton-ou-transient) |
| **Singleton** | Tempo de vida de DI: uma instância para a aplicação inteira | [Arquitetura](Arquitetura#por-que-scoped-e-por-que-não-singleton-ou-transient) |
| **Shadow property** | Propriedade que existe no modelo do EF Core mas não na classe C# | [Persistência](Persistencia-e-Banco-de-Dados#concorrência-otimista-quando-duas-pessoas-mexem-no-mesmo-dado) |
| **Smoke test** | Teste rápido logo após o deploy, que só confirma que a aplicação subiu | [CI/CD e Deploy](CI-CD-e-Deploy) |
| **Soft delete** | Exclusão lógica: o registro é marcado, não apagado | [Design Patterns](Design-Patterns#soft-delete-com-global-query-filter) |
| **Span** | Unidade de trabalho dentro de um trace (uma requisição, uma consulta SQL) | [Observabilidade](Observabilidade) |
| **Tell, Don't Ask** | Mandar o objeto agir em vez de perguntar seu estado e decidir fora | [Design Patterns](Design-Patterns#domínio-rico-vs-domínio-anêmico) |
| **Transient** | Tempo de vida de DI: uma instância nova a cada pedido | [Arquitetura](Arquitetura#por-que-scoped-e-por-que-não-singleton-ou-transient) |
| **Testcontainers** | Biblioteca que sobe dependências reais em Docker durante os testes | [Estratégia de Testes](Estrategia-de-Testes) |
| **Trace** | Registro do caminho completo de uma requisição pelo sistema | [Observabilidade](Observabilidade) |
| **Unit of Work** | Coordena a gravação de todas as alterações de uma operação de negócio | [Design Patterns](Design-Patterns#unit-of-work) |
| **Upsert** | Inserir ou, se já existir, atualizar, de forma atômica | [Design Patterns](Design-Patterns#upsert-atômico) |
| **Value Object** | Objeto definido apenas por seus atributos, sem identidade | [Design Patterns](Design-Patterns#validadores-de-valor) |
| **`xmin`** | Coluna de sistema do PostgreSQL que identifica a versão de uma linha | [Persistência](Persistencia-e-Banco-de-Dados#concorrência-otimista-quando-duas-pessoas-mexem-no-mesmo-dado) |
