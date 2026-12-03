# Autenticação e usuários: quem está do outro lado da requisição

> **Para quem é este artigo:** para quem vai consumir a API e precisa obter e enviar um token, e para quem estuda como proteger uma API REST.
>
> **Pré-requisitos:** saber como uma requisição HTTP é montada (veja [Referência da API](Referencia-da-API)). Os conceitos de segurança são explicados do zero.
>
> **O que você vai aprender:** a diferença entre autenticação e autorização, como uma senha deve ser guardada, o que é um JWT, como o PolicyDesk emite e valida tokens, por que todo endpoint nasce protegido e quais concessões foram feitas.

---

## O problema: qualquer um pode aprovar um sinistro

Sem autenticação, uma API de seguros responde a qualquer pessoa que descubra o endereço dela. Um `POST /api/sinistros/{id}/pagamento` mandado por um desconhecido seria aceito como se viesse de um analista. Os dados pessoais dos segurados (CPF, e-mail, telefone) ficariam a um `GET` de distância de qualquer pessoa na internet.

A API precisa responder a duas perguntas antes de executar qualquer coisa:

1. **Quem é você?** Isso é **autenticação** (*authentication*, às vezes abreviada como *authn*).
2. **Você pode fazer isso?** Isso é **autorização** (*authorization*, ou *authz*).

Pense na portaria de um prédio: mostrar o documento é a autenticação; a lista de andares que o seu crachá abre é a autorização. Hoje o PolicyDesk faz a autenticação e uma autorização simples: **todo usuário autenticado pode tudo**. Ainda não há perfis (analista, gerente...).

---

## Os conceitos

### Senhas nunca são guardadas, só o hash delas

Se o banco guardasse as senhas como texto, um vazamento do banco entregaria a senha de todos os usuários, e muita gente usa a mesma senha em vários sites. Por isso a senha passa por uma **função de hash**: uma conta de mão única que transforma `"Senha@123"` em uma sequência de bytes da qual não dá para voltar ao texto original. No login, a senha digitada passa pela mesma conta, e os resultados são comparados.

Funções de hash comuns, como o SHA-256, são feitas para ser **rápidas**, e isso é péssimo para senhas: um atacante com uma placa de vídeo testa bilhões de senhas por segundo. Para senhas, usam-se funções **lentas de propósito**, que gastam tempo e memória em cada cálculo. O PolicyDesk usa a **Argon2id**, vencedora da *Password Hashing Competition* e a recomendação atual da OWASP.

Duas defesas extras:

- **Salt.** Um valor aleatório diferente para cada senha, misturado antes do hash. Duas pessoas com a mesma senha ficam com hashes diferentes, e tabelas pré-calculadas de hashes (*rainbow tables*) deixam de servir.
- **Comparação em tempo constante.** Comparar byte a byte e parar no primeiro diferente faz a comparação demorar mais quanto mais bytes acertam. Medindo esse tempo, um atacante descobriria o hash aos poucos. A comparação em tempo constante sempre olha todos os bytes.

### O token: um crachá que a API consegue conferir sozinha

Pedir e-mail e senha em toda requisição seria lento (o Argon2id é lento de propósito) e arriscado (a senha trafegaria o tempo todo). Em vez disso, o cliente faz login **uma vez** e recebe um **token**, que passa a enviar em cada requisição no cabeçalho:

```http
GET /api/segurados HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

`Bearer` significa "portador": quem porta o token é tratado como o dono dele, como uma ficha de chapelaria. Por isso o token precisa de HTTPS e de uma validade curta.

### JWT: o formato do token

O token do PolicyDesk é um **JWT** (*JSON Web Token*, RFC 7519). Ele tem três partes em Base64, separadas por ponto:

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiI5YjJm...In0 . SflKxwRJSMeKKF2QT4fwpM...
      cabeçalho                carga                   assinatura
```

| Parte | Conteúdo | Exemplo no PolicyDesk |
| --- | --- | --- |
| **Cabeçalho** | O algoritmo de assinatura | `{ "alg": "HS256", "typ": "JWT" }` |
| **Carga** (*payload*) | As **claims**: afirmações sobre o portador | `sub` (id do usuário), `jti` (id único do token), `iss`, `aud`, `iat`, `nbf`, `exp` |
| **Assinatura** | Um código calculado com uma chave secreta sobre as duas partes anteriores | HMAC-SHA256 com a `Jwt:SigningKey` |

> ⚠️ **A carga não é secreta.** Base64 não é criptografia: qualquer pessoa decodifica um JWT em [jwt.io](https://jwt.io). Por isso o token do PolicyDesk carrega só o id do usuário, nada de nome, e-mail ou CPF.

O que impede alguém de editar o `sub` para virar outro usuário é a **assinatura**: mudar qualquer byte da carga invalida a assinatura, e só quem tem a chave consegue gerar uma nova. Como a API é ao mesmo tempo quem emite e quem confere, ela usa um algoritmo **simétrico** (HS256), com uma única chave para assinar e conferir.

| Claim | Nome | Para que serve |
| --- | --- | --- |
| `sub` | *subject* | Quem é o portador: o id do usuário |
| `jti` | *JWT ID* | Um id único por token; dois logins seguidos geram tokens diferentes |
| `iss` | *issuer* | Quem emitiu o token |
| `aud` | *audience* | Para quem o token foi emitido |
| `iat` | *issued at* | Quando foi emitido |
| `nbf` | *not before* | A partir de quando vale |
| `exp` | *expiration* | Até quando vale |

---

## Como aparece no PolicyDesk

### O caminho completo

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant API as PolicyDesk.Api
    participant DB as PostgreSQL

    C->>API: POST /api/usuarios { nome, email, senha }
    API->>DB: INSERT users (senha com hash Argon2id)
    API-->>C: 201 { nome, token: { accessToken } }

    C->>API: POST /api/autenticacao/entrar { email, senha }
    API->>DB: SELECT usuário ativo pelo e-mail
    API-->>C: 200 { nome, token: { accessToken } }

    C->>API: GET /api/segurados + Authorization: Bearer ...
    Note over API: confere assinatura, emissor,<br/>audiência e validade
    API->>DB: o usuário do token existe e está ativo?
    API-->>C: 200 (ou 401)
```

### Onde fica cada peça

| Peça | Arquivo | Camada |
| --- | --- | --- |
| Entidade `User` | `Domain/Entities/User.cs` | Domínio |
| Contratos `IPasswordHashing` e `IAccessTokenGenerator` | `Domain/Security/` | Domínio |
| Repositórios de usuário | `Domain/Repositories/Users/`, `Infrastructure/DataAccess/Repositories/UsersRepository.cs` | Domínio e infraestrutura |
| Cadastro | `Application/Users/Register/RegisterUserUseCase.cs` | Aplicação |
| Login | `Application/Authentication/Login/LoginUseCase.cs` | Aplicação |
| Hash Argon2id | `Infrastructure/Security/PasswordHashing/Argon2PasswordHasher.cs` | Infraestrutura |
| Geração do JWT | `Infrastructure/Security/Tokens/JwtAccessTokenGenerator.cs` | Infraestrutura |
| Configuração `Jwt` | `Infrastructure/Configuration/JwtOptions.cs` | Infraestrutura |
| Validação do token e política de acesso | `Api/Security/AuthenticationSetup.cs` | API |
| Cadeado no Swagger | `Api/Security/BearerSecurityTransformer.cs` | API |
| Endpoints | `Api/Controllers/UsersController.cs`, `Api/Controllers/AuthenticationController.cs` | API |

O domínio só declara **o que** precisa ("gere um token para este usuário", "confira esta senha"); a infraestrutura decide **como** (JWT, Argon2id). É a mesma regra de dependência de sempre (veja [Arquitetura](Arquitetura)): trocar o Argon2id por outro algoritmo não toca em nenhum caso de uso.

### Cadastro: usuário e login são coisas diferentes

O cadastro fica em `POST /api/usuarios`, no `UsersController`; o login fica em `POST /api/autenticacao/entrar`, no `AuthenticationController`. Criar um usuário é uma operação sobre o recurso "usuários"; entrar é uma operação de autenticação. Separar os dois deixa cada controller com uma só responsabilidade e abre espaço para outros endpoints de usuário no futuro, que vão exigir token.

O `RegisterUserUseCase`:

1. Valida nome (até 150 caracteres), e-mail e senha (no mínimo 8 caracteres, contando os espaços, que chegam como foram digitados; veja [Design Patterns › Normalização na borda](Design-Patterns#normalização-na-borda)), **acumulando** os erros (padrão Notification, veja [Tratamento de Erros](Tratamento-de-Erros#vários-erros-de-uma-vez)).
2. Recusa com `400` um e-mail já usado por um usuário **ativo**.
3. Grava o usuário com o hash da senha.
4. Devolve `201` com o nome e um token, para o cliente já sair logado.

Um usuário inativado continua inativo para sempre. Cadastrar de novo o e-mail dele cria **outro** usuário: o índice único `IX_users_email_active` só considera as linhas com `active = TRUE`, igual ao dos segurados (veja [Persistência › Índices](Persistencia-e-Banco-de-Dados#índices)). Se dois cadastros com o mesmo e-mail chegarem juntos, o índice barra o segundo, e o `UnitOfWork` traduz o erro do banco na mesma mensagem de e-mail em uso.

### O hash da senha

```csharp
internal sealed class Argon2PasswordHasher : IPasswordHashing
{
    private const int DegreeOfParallelism = 1;
    private const int Iteration = 1;
    private const int MemorySize = 20 * 1024; // 20MB
    private const int SaltSize = 20;
    private const int HashSize = 32;

    public string HashPassword(string password)
    {
        var salt = RandomNumberGenerator.GetBytes(SaltSize);
        var hash = HashPassword(password, salt);
        // salt e hash juntos, em Base64, em uma única coluna
        ...
    }

    public bool VerifyPassword(string password, string passwordHash)
    {
        // separa o salt do hash, recalcula com o mesmo salt e compara
        return CryptographicOperations.FixedTimeEquals(hash, newHash);
    }
}
```

- O salt é gerado por `RandomNumberGenerator`, o gerador criptográfico do .NET, e não por `Random`, que é previsível.
- Salt e hash ficam juntos na coluna `password`, então não é preciso uma coluna a mais para o salt.
- `FixedTimeEquals` é a comparação em tempo constante.

### Login: a mesma resposta para todo erro

```csharp
var user = await usersReadOnlyRepository.GetByEmailAsync(EmailValidator.Normalize(request.Email), cancellationToken);
if (user is null)
{
    passwordHashing.HashPassword(request.Senha);
    throw InvalidCredentials();
}

if (!passwordHashing.VerifyPassword(request.Senha, user.Password))
{
    throw InvalidCredentials();
}
```

Repare em duas decisões:

- **Senha errada, e-mail inexistente e usuário inativo recebem a mesma resposta:** `401` com "E-mail ou senha inválidos.". Se as mensagens fossem diferentes ("e-mail não encontrado"), qualquer um descobriria quais e-mails têm conta, a chamada **enumeração de usuários**.
- **Quando o e-mail não existe, a senha é hasheada mesmo assim.** Sem isso, a resposta para um e-mail inexistente sairia mais rápido (não há Argon2id para calcular), e o tempo de resposta denunciaria o que a mensagem esconde.

Um usuário inativo cai no primeiro caso: o filtro global de inativos (veja [Persistência › Soft delete](Persistencia-e-Banco-de-Dados#soft-delete-e-filtro-global)) faz o `GetByEmailAsync` não enxergá-lo.

### A geração do token

```csharp
internal sealed class JwtAccessTokenGenerator(IOptions<JwtOptions> options) : IAccessTokenGenerator
{
    private readonly JsonWebTokenHandler _handler = new();

    public string Generate(Guid userId)
    {
        var jwtOptions = options.Value;

        var descriptor = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(
            [
                new Claim(JwtRegisteredClaimNames.Sub, userId.ToString()),
                new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
            ]),
            Issuer = jwtOptions.Issuer,
            Audience = jwtOptions.Audience,
            Expires = DateTime.UtcNow.AddMinutes(jwtOptions.ExpirationMinutes),
            SigningCredentials = new SigningCredentials(jwtOptions.CreateSigningKey(), SecurityAlgorithms.HmacSha256)
        };

        return _handler.CreateToken(descriptor);
    }
}
```

O `iat` e o `nbf` não aparecem no código: a biblioteca os preenche com a hora atual.

> 💡 **Por que a hora real, e não o `BusinessClock`?** O [relógio de negócio](Modelo-de-Dominio#o-relógio-de-negócio-businessclock) existe para responder "que dia é hoje em Brasília", uma pergunta das regras de negócio. A validade de um token é um instante em UTC, sem fuso, e é conferida pela própria biblioteca com a hora real. Usar o relógio de negócio na emissão, mas a hora real na validação, faria os dois discordarem nos testes, em que o relógio de negócio fica parado em uma data fixa.

### A validação: todo endpoint nasce protegido

```csharp
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();

services.AddOptions<JwtBearerOptions>(JwtBearerDefaults.AuthenticationScheme)
    .Configure<IOptions<JwtOptions>>((options, jwtOptions) =>
    {
        options.MapInboundClaims = false;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = jwtOptions.Value.Issuer,
            ValidAudience = jwtOptions.Value.Audience,
            IssuerSigningKey = jwtOptions.Value.CreateSigningKey(),
            ValidAlgorithms = [SecurityAlgorithms.HmacSha256],
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateIssuerSigningKey = true,
            ValidateLifetime = true,
            ClockSkew = TimeSpan.Zero
        };
        options.Events = new JwtBearerEvents
        {
            OnChallenge = WriteUnauthorizedProblemAsync,
            OnTokenValidated = EnsureActiveUserAsync
        };
    });

services.AddAuthorizationBuilder()
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
```

Linha a linha:

| Configuração | O que faz | Por quê |
| --- | --- | --- |
| `ValidIssuer` / `ValidateIssuer` | Recusa token de outro emissor | Um token emitido por outro sistema não vale aqui |
| `ValidAudience` / `ValidateAudience` | Recusa token emitido para outra aplicação | Se a mesma chave for reaproveitada em outro sistema ou ambiente, um token de lá não entra aqui |
| `IssuerSigningKey` / `ValidateIssuerSigningKey` | Confere a assinatura com a chave | Ninguém sem a chave consegue forjar um token |
| `ValidAlgorithms = [HmacSha256]` | Aceita só HS256 | Fecha ataques que trocam o algoritmo no cabeçalho (por exemplo, `"alg": "none"`) |
| `ValidateLifetime` + `ClockSkew = TimeSpan.Zero` | Recusa token vencido, sem tolerância | O padrão da biblioteca aceita até 5 minutos depois do `exp` |
| `MapInboundClaims = false` | Mantém o nome original das claims (`sub`) | Sem isso, o .NET renomeia `sub` para uma URL longa do padrão da Microsoft |
| `OnChallenge` | Escreve o `401` no formato de erro da API | Veja abaixo |
| `OnTokenValidated` | Confere se o usuário do token existe e está ativo | Veja abaixo |
| Política de fallback | Exige usuário autenticado em todo endpoint sem atributo | Seguro por padrão |

A **política de fallback** é o que dispensa um `[Authorize]` em cada controller. Ela vale para todo endpoint que não declara nenhum atributo de autorização. A exceção precisa ser explícita, com `[AllowAnonymous]`:

| Endpoint | Como fica aberto |
| --- | --- |
| `POST /api/usuarios` | `[AllowAnonymous]` só na action de cadastro do `UsersController` |
| `POST /api/autenticacao/entrar` | `[AllowAnonymous]` no `AuthenticationController` inteiro |
| `GET /health` | `.AllowAnonymous()` no `Program.cs` |
| `/openapi/v1.json` e o redirecionamento de `/` para o Swagger | `.AllowAnonymous()` no `Program.cs` |

Assim, um controller novo **nasce protegido**. Esquecer um `[Authorize]` deixaria um endpoint aberto sem ninguém perceber; esquecer um `[AllowAnonymous]` só deixa um endpoint fechado, e o erro aparece no primeiro teste.

> 💡 **Quando usar `[Authorize]`, então?** Quando a regra for além de "estar autenticado": `[Authorize(Roles = "Analista")]` ou `[Authorize(Policy = "...")]`. Enquanto não houver perfis, o atributo seria redundante.

### O usuário do token ainda existe?

Um token assinado e dentro da validade continua matematicamente válido mesmo se o usuário for inativado depois do login. Por isso, depois das validações da biblioteca, o evento `OnTokenValidated` consulta o banco:

```csharp
private static async Task EnsureActiveUserAsync(TokenValidatedContext context)
{
    var subject = context.Principal?.FindFirstValue(JwtRegisteredClaimNames.Sub)
                  ?? context.Principal?.FindFirstValue(ClaimTypes.NameIdentifier);

    if (!Guid.TryParse(subject, out var userId))
    {
        context.Fail(ResourcesMessageException.AUTHENTICATION_REQUIRED);
        return;
    }

    var usersReadOnlyRepository = context.HttpContext.RequestServices.GetRequiredService<IUsersReadOnlyRepository>();

    if (!await usersReadOnlyRepository.ExistActiveUserWithGuidAsync(userId, context.HttpContext.RequestAborted))
        context.Fail(ResourcesMessageException.AUTHENTICATION_REQUIRED);
}
```

- `context.Fail(...)` é o que de fato recusa o token. Só retornar do método não recusa nada: a requisição seguiria autenticada.
- `Guid.TryParse` cobre o token sem `sub` e o `sub` que não é um id.
- O `RequestAborted` cancela a consulta se o cliente desistir da requisição.
- O repositório é obtido do escopo da requisição (`RequestServices`), porque é `Scoped` e o evento é configurado uma vez só (veja [Arquitetura › Injeção de dependência](Arquitetura#injeção-de-dependência-quem-cria-quem)).

### O `401` no formato da API

Por padrão, o JWT Bearer responde a uma requisição sem token com um `401` **sem corpo**. No PolicyDesk, o `UseStatusCodePages` ainda completaria essa resposta, mas com uma mensagem genérica do framework (`"Unauthorized"`, em inglês), fora da promessa de mensagens claras e traduzidas (veja [Tratamento de Erros](Tratamento-de-Erros#o-contrato-problemdetails)). O `OnChallenge` assume a resposta e escreve o erro no formato de sempre, com a mensagem no idioma pedido:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Unauthorized",
  "status": 401,
  "errors": ["É necessário estar autenticado para acessar este recurso."],
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

A mensagem é a mesma para qualquer motivo (sem token, assinatura errada, vencido, usuário inativo). Dizer o motivo exato ajudaria quem tenta forjar um token.

### A configuração

```json
"Jwt": {
  "Issuer": "PolicyDesk",
  "Audience": "PolicyDesk",
  "ExpirationMinutes": 60
}
```

A chave de assinatura, `Jwt:SigningKey`, **nunca** fica no `appsettings.json`. Ela vem de fora, como a connection string:

| Ambiente | De onde vem a chave |
| --- | --- |
| `dotnet run` | User Secrets: `dotnet user-secrets set "Jwt:SigningKey" "$(openssl rand -base64 48)" --project src/Backend/PolicyDesk.Api` |
| Docker Compose | Variável `JWT_SIGNING_KEY`, com um valor padrão **só para uso local** |
| Produção | Secret `JWT_SIGNING_KEY` do GitHub, gravado pelo Bicep no App Service como `Jwt__SigningKey` (veja [CI/CD e Deploy](CI-CD-e-Deploy)) |

A seção inteira é validada na subida (**fail fast**, veja [Primeiros Passos](Primeiros-Passos#fail-fast-a-aplicação-se-recusa-a-subir-mal-configurada)): sem emissor, sem audiência, com validade menor ou igual a zero ou com uma chave de menos de 32 bytes, a API não sobe. Uma chave HMAC curta pode ser descoberta por força bruta, e 32 bytes (256 bits) é o mínimo para o HS256.

> ⚠️ **Trocar a chave invalida todos os tokens emitidos.** Isso acontece, por exemplo, ao rodar de novo o `bootstrap.sh`. Os usuários só precisam entrar de novo.

### No Swagger

O `BearerSecurityTransformer` declara o esquema `Bearer` no documento OpenAPI e marca com um cadeado só as rotas que exigem token (ele pula as que têm `[AllowAnonymous]`). No Swagger UI, clique em **Authorize**, cole o `accessToken` (sem a palavra `Bearer`) e todas as chamadas seguintes vão com o cabeçalho.

---

## Concessões conscientes

| Decisão | Ganho | Custo |
| --- | --- | --- |
| Consultar o usuário no banco a cada requisição autenticada | Inativar um usuário corta o acesso na hora, sem esperar o token vencer | Uma consulta a mais por requisição. Se o banco cair, uma requisição autenticada responde `500`, e não `401`. Requisições sem token, como o `/health`, não são afetadas |
| `ClockSkew = TimeSpan.Zero` | O token vence exatamente no `exp` | Com várias instâncias e relógios levemente diferentes, um token recém-emitido pode ser recusado por alguns segundos. Hoje há uma instância só |
| Sem refresh token | Menos código e menos estado no servidor | Depois de 60 minutos, o usuário entra de novo. O campo `token.refreshToken` já existe no contrato, mas vem vazio |
| Sem perfis nem permissões | Simplicidade | Todo usuário autenticado pode tudo, inclusive pagar sinistros |
| Sem revogação de token individual | Nenhum armazenamento de tokens | Para cortar o acesso de alguém, é preciso inativar o usuário |
| HS256 com chave simétrica | Simples: a API emite e confere | Outro sistema que quisesse conferir os tokens precisaria da mesma chave, que também permite emitir. Com vários serviços, o caminho é RS256 (chave pública e privada) ou um provedor de identidade |

---

## Como é testado

| Nível | O que cobre |
| --- | --- |
| Domínio (`UsersTests`) | As invariantes do `User`: nome, e-mail e senha obrigatórios, inativação |
| Aplicação (`RegisterUserUseCaseTests`, `LoginUseCaseTests`) | Validações acumuladas, e-mail em uso, credenciais inválidas, o token devolvido |
| Infraestrutura (`UsersRepositoryTests`, `JwtAccessTokenGeneratorTests`) | O índice único entre ativos, o filtro de inativos, `ExistActiveUserWithGuidAsync`, as claims e a validade do token |
| Integração (`AuthenticationTests`, `LoginTests`, `RegisterUserTests`) | O `401` sem token e com token de outra chave, de outro emissor, de outra audiência, vencido, sem `sub`, de usuário inexistente e de usuário inativo; o acesso com o token do login; o `/health` e o login sem token; o cadeado no OpenAPI |

Dois detalhes que vale conhecer:

- **Os testes de emissor e audiência usam a chave certa.** Se usassem outra chave, a assinatura já derrubaria o token, e o teste passaria mesmo com a validação de emissor desligada. Com a chave certa, só a validação que está sendo testada pode recusar o token.
- **Os testes de integração autenticam com um usuário de verdade.** A `PolicyDeskApplicationFactory` grava um usuário ativo no banco (`AuthenticatedUserId`) e gera o token padrão para ele. Um id aleatório seria recusado pelo `OnTokenValidated`.

Mais em [Estratégia de Testes](Estrategia-de-Testes#camada-4-testes-de-integração-da-api).

---

## Experimente

1. Chame `GET /api/segurados` sem token e leia o `401`.
2. Cadastre-se em `POST /api/usuarios`, cole o `accessToken` em [jwt.io](https://jwt.io) e encontre o seu id no `sub`.
3. Mude uma letra da carga do token e repita a chamada: a assinatura não confere mais.
4. Entre com a senha errada e depois com um e-mail que não existe. Compare as respostas.
5. Inative o seu usuário no banco (`UPDATE users SET active = false, deactivated_at = now()`) e repita uma chamada com o token antigo, ainda dentro da validade.
6. Para praticar: crie um endpoint `GET /api/usuarios/eu` que devolva o nome do usuário do token. Ele precisa de `[AllowAnonymous]`? Como o caso de uso descobre o id?

---

## Resumo

- **Autenticação** responde "quem é você"; **autorização**, "você pode fazer isso". Hoje, todo usuário autenticado pode tudo.
- Senhas são guardadas com **Argon2id**, com salt aleatório e comparação em tempo constante.
- O login devolve um **JWT** assinado com HS256, válido por 60 minutos, com o id do usuário em `sub`.
- A API confere assinatura, emissor, audiência e validade, e ainda se o usuário do token existe e está ativo.
- Uma **política de fallback** exige token em todo endpoint; a exceção é declarada com `[AllowAnonymous]`.
- Todo `401` sai no formato de erro da API, com a mesma mensagem para qualquer motivo.

## Para aprofundar

- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519).
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) e [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html).
- Documentação do ASP.NET Core: "Overview of ASP.NET Core authentication" e "Authorization in ASP.NET Core".
- Próximo artigo sugerido: [Referência da API](Referencia-da-API), para ver os endpoints com o token.
