# Testes de integração com infraestrutura real

Os serviços são testados contra Postgres, MongoDB, DynamoDB Local e ElasticMQ de verdade, com o `Program.cs` de cada serviço de pé. Mocks e provedores em memória ficam só onde não há o que provar contra um banco.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Unitários | camada de serviço, repositório mockado | mantidos |
| Integração | nenhuma | Postgres, MongoDB, DynamoDB Local e ElasticMQ reais, mais o host real de cada serviço |
| Cobertura de linhas | medida só nos unitários | 84,6% (5.968 de 7.051 linhas), 442 testes, 0 ignorados |
| CI | build e testes | + cobertura com piso de 40%, auditoria de dependências |
| Verificação no cluster | manual | `scripts/smoke.sh` e `scripts/security-test.sh` |

## Como ver funcionando

Só precisa de Docker. O SDK do .NET roda num contêiner.

```bash
cd orchestration
scripts/test-all.sh                  # os oito projetos; imprime a tabela e o agregado
scripts/test-all.sh orders catalog   # só alguns (users catalog orders payments notifications platform function bridge)
MIN_SERVICE=40 MIN_TOTAL=50 scripts/test-all.sh   # pisos; sai com erro abaixo deles
```

Um projeto só, com SDK local:

```bash
cd users-api/tests/FiapGames.Users.Tests
dotnet test --collect:"XPlat Code Coverage" --settings coverlet.runsettings
```

Desligue o Cloudflare WARP antes da primeira execução: as imagens (`postgres`, `mongo`, `dynamodb-local`, `elasticmq`) são puxadas na primeira vez.

## Como é construído

- **Fixtures de infraestrutura** em `tests/*/Fixtures/`: `PostgresFixture` (Testcontainers, `postgres:16-alpine`, aplica todas as migrations a um banco vazio), `InfraFixtures.cs` no catálogo (Postgres, MongoDB e Redis), `DynamoLocalFixture` e `ElasticMqFixture` no `notifications-function`, `ElasticMqFixture` no `sqs-bridge`. Cada uma sobe o contêiner uma vez por coleção.
- **Host real**: um `WebApplicationFactory<Program>` por serviço (`UsersApiFactory`, `OrdersApiFactory`, `CatalogApiFactory`...) liga o `Program.cs`, a autenticação RS256 com um par de chaves gerado no teste, os endpoints e as migrations.
- **Broker**: o RabbitMQ é trocado pelo harness em memória do MassTransit (`AddMassTransitTestHarness`). Chamadas a outros serviços e provedores externos usam falsos.
- **Sem Docker, o teste pula**: `Xunit.SkippableFact` e `Skip.If(UnavailableReason is not null, ...)` mostram o motivo. Nenhum teste passa em silêncio.
- **O que se prova contra o banco real**: o índice único parcial de `order_items`, as tabelas do outbox, as migrations escritas à mão, o upsert atômico de avaliações no MongoDB, a reivindicação condicional do DynamoDB que dá idempotência às notificações, a fila de mensagens mortas do runner local.
- **Cobertura**: cada `tests/*/coverlet.runsettings` exclui só código gerado (`**/obj/**`, `*.Designer.cs`, `*ModelSnapshot.cs` e `GeneratedCodeAttribute`). `CompilerGeneratedAttribute` não entra na exclusão: ele esconde o corpo dos métodos `async` e inflaria o número. As migrations escritas à mão contam.
- **`scripts/test-all.sh`** monta o socket do Docker, usa a rede do host e `TESTCONTAINERS_HOST_OVERRIDE=localhost` com o Ryuk desligado, e remove os arquivos de cobertura criados como root por outro contêiner.

## Configuração

| Onde | O quê |
|---|---|
| `MIN_SERVICE`, `MIN_TOTAL` | pisos do `test-all.sh` (padrão 40 e 50) |
| `DYNAMODB_ENDPOINT`, `SQS_ENDPOINT` | usam um DynamoDB Local ou SQS que você já subiu, em vez do Testcontainers |
| `ci.yml` de cada repositório | passo de teste com cobertura, falha abaixo de 40% das linhas; job de auditoria de dependências |
| `tests/*.csproj` | `SSH.NET` fixado em 2026.0.1 |

## Verificação

- O resultado vigente, por projeto, está em [TEST_COVERAGE.md](../test-coverage/TEST_COVERAGE.md).
- Uma invariante foi quebrada de propósito para conferir o teste: sem o índice único parcial de `order_items`, falha exatamente o teste dele. O teste da construção padrão da `Function` (a que a Lambda usa) falha sem a correção que ele protege.
- No cluster, `scripts/smoke.sh` cobre o que os testes não alcançam (broker real, gateway, probes) e `scripts/security-test.sh` roda os testes dinâmicos de segurança.

## Decisões

- [notes.md 113](../spec/notes.md): de 17,7% para 85,0%, infraestrutura real em vez de mocks e o que fica fora da contagem.
- [notes.md 115](../spec/notes.md): o pin do `SSH.NET` nos projetos de teste.
- [notes.md 103](../spec/notes.md) e [120](../spec/notes.md): o que o AppArmor empilhado faz nos pods, relevante para quem roda o `smoke.sh`.

## Limites

- O RabbitMQ real não entra nos testes: a topologia de exchanges e filas é verificada pelo `smoke.sh`.
- Kubernetes, AWS e provedores de pagamento reais não são testados em automação.
- O frontend não tem suíte automatizada; `npm run build` e `npm run lint` são os únicos scripts. O `smoke.sh` exercita a API por trás das telas.
- Cobertura de linhas mostra que o código rodou, não que a asserção certa existe. Não há testes de mutação automatizados.
