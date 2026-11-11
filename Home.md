# PolicyDesk — Wiki

Bem-vindo à documentação técnica do **PolicyDesk**, uma API REST em .NET 10 para gestão de seguros: segurados, apólices e o ciclo de vida de sinistros.

Esta wiki tem dois objetivos:

1. **Documentar a aplicação**: como executar, como a API se comporta, quais regras de negócio existem e onde cada coisa mora no código.
2. **Servir de material de estudo**: cada decisão de arquitetura e cada padrão de projeto usado é explicado com o problema que resolve, o código real do projeto, as alternativas e os custos envolvidos.

---

## Por onde começar

| Se você quer... | Leia |
| --- | --- |
| Entender o que o sistema faz e quais são as regras de negócio | [Visão Geral do Negócio](Visao-Geral-do-Negocio) |
| Rodar o projeto na sua máquina | [Primeiros Passos](Primeiros-Passos) |
| Entender como o código está organizado | [Arquitetura](Arquitetura) |
| Estudar as entidades, invariantes e máquinas de estado | [Modelo de Domínio](Modelo-de-Dominio) |
| **Estudar os padrões de projeto aplicados** | [Design Patterns](Design-Patterns) |
| Entender o acesso a dados, concorrência e migrations | [Persistência e Banco de Dados](Persistencia-e-Banco-de-Dados) |
| Consumir a API | [Referência da API](Referencia-da-API) |
| Entender o contrato de erros | [Tratamento de Erros](Tratamento-de-Erros) |
| Investigar uma requisição em produção | [Observabilidade](Observabilidade) |
| Escrever ou entender os testes | [Estratégia de Testes](Estrategia-de-Testes) |
| Conhecer as regras de qualidade do código | [Qualidade e Convenções](Qualidade-e-Convencoes) |
| Implementar uma nova funcionalidade do zero | [Tutorial: Nova Funcionalidade](Tutorial-Nova-Funcionalidade) |
| Entender o pipeline e publicar na Azure | [CI/CD e Deploy](CI-CD-e-Deploy) |
| Consultar um termo | [Glossário](Glossario) |

---

## O projeto em uma página

```mermaid
flowchart LR
    Client([Cliente HTTP]) -->|JSON| API[PolicyDesk.Api]
    API --> APP[PolicyDesk.Application<br/>casos de uso]
    APP --> DOM[PolicyDesk.Domain<br/>entidades e regras]
    API --> INF[PolicyDesk.Infrastructure<br/>EF Core]
    INF -->|implementa contratos de| DOM
    INF --> DB[(PostgreSQL)]
    API -. OTLP .-> DASH[Aspire Dashboard]
    GHA[GitHub Actions] -. deploy .-> AZ[Azure App Service F1]
```

| Item | Valor |
| --- | --- |
| Plataforma | .NET 10 / ASP.NET Core / C# 14 |
| Banco de dados | PostgreSQL 17 (testes usam 16 via Testcontainers) |
| ORM | Entity Framework Core 10 + Npgsql |
| Estilo arquitetural | Clean Architecture com domínio rico |
| Contrato da API | JSON em português, listagens paginadas, datas `DateOnly` |
| Formato de erro | ProblemDetails (RFC 9457), mensagens em português (padrão) e inglês |
| Observabilidade | OpenTelemetry (logs, traces, métricas) |
| Testes | xUnit, Shouldly, Moq, Bogus, Testcontainers (mais de 460 testes) |
| CI/CD | GitHub Actions, CodeQL, Dependabot |
| Hospedagem | Azure App Service F1 + Azure Database for PostgreSQL (Bicep) |
| Licença | MIT |

---

## Roteiro de estudo sugerido

Para quem está usando o projeto como material de aprendizado, a ordem abaixo vai do mais concreto ao mais abstrato:

1. **[Primeiros Passos](Primeiros-Passos)**: suba a aplicação e faça algumas chamadas pelo Swagger.
2. **[Visão Geral do Negócio](Visao-Geral-do-Negocio)**: entenda o problema antes da solução.
3. **[Modelo de Domínio](Modelo-de-Dominio)**: leia `Claim.cs` junto com a página e observe como as regras ficam nas entidades.
4. **[Arquitetura](Arquitetura)**: siga uma requisição do controller até o banco.
5. **[Design Patterns](Design-Patterns)**: estude cada padrão já sabendo onde ele aparece.
6. **[Persistência e Banco de Dados](Persistencia-e-Banco-de-Dados)**: concorrência otimista e upsert são os tópicos mais avançados.
7. **[Estratégia de Testes](Estrategia-de-Testes)**: veja como cada camada é testada de forma diferente.
8. **[Tutorial: Nova Funcionalidade](Tutorial-Nova-Funcionalidade)**: pratique implementando algo novo seguindo os mesmos padrões.
9. **[CI/CD e Deploy](CI-CD-e-Deploy)**: veja como cada mudança é verificada e publicada.
