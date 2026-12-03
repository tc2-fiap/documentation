# Cobertura de testes

Cobertura de linhas dos oito projetos .NET (os seis serviços, `notifications-function` e `sqs-bridge`). Cada projeto é medido sozinho e o agregado soma as linhas dos relatórios.

## Resultado

**85,6% das linhas (6.345 de 7.414), 519 testes, 0 falhas, 0 ignorados.**

| Projeto | Linhas cobertas / total | Cobertura | Testes |
|---|---|---|---|
| `users-api` | 1.004 / 1.152 | 87,2% | 90 |
| `catalog-api` | 1.475 / 1.659 | 88,9% | 133 |
| `orders-api` | 1.055 / 1.294 | 81,5% | 67 |
| `payments-api` | 1.043 / 1.220 | 85,5% | 76 |
| `notifications-api` | 900 / 1.072 | 84,0% | 68 |
| `platform-api` | 420 / 489 | 85,9% | 37 |
| `notifications-function` (com o runner local) | 352 / 401 | 87,8% | 37 |
| `sqs-bridge` | 96 / 127 | 75,6% | 11 |
| **Total** | **6.345 / 7.414** | **85,6%** | **519** |

Os oito projetos foram medidos em 03/12/2026 com `scripts/test-all.sh`, depois de os cinco serviços ganharem os contadores de negócio do Prometheus (cada um com testes próprios da implementação das métricas e de `/metrics`). O `payments-api` varia cerca de 0,3 ponto entre execuções por causa do serviço de polling. Para atualizar o agregado, rode `scripts/test-all.sh`.

## Como medir

```bash
cd orchestration
scripts/test-all.sh                  # os oito projetos; imprime a tabela e o agregado
scripts/test-all.sh orders catalog   # só alguns
MIN_SERVICE=40 MIN_TOTAL=50 scripts/test-all.sh   # pisos (valores padrão); sai com erro abaixo deles
```

Só precisa de Docker. O SDK do .NET roda num contêiner (`mcr.microsoft.com/dotnet/sdk:10.0`) com o socket do Docker montado e a rede do host, e o Testcontainers sobe ao lado um Postgres, um MongoDB, um DynamoDB Local e um ElasticMQ. As imagens são puxadas na primeira execução. Sem Docker, os testes de integração são pulados com uma mensagem; nunca passam em silêncio.

Para um projeto só, com SDK local e Docker acessível:

```bash
cd users-api/tests/FiapGames.Users.Tests
dotnet test --collect:"XPlat Code Coverage" --settings coverlet.runsettings
```

## O que entra na contagem

O `coverlet.runsettings` de cada projeto exclui apenas código gerado: `**/obj/**` (inclui os 377 linhas de comentários do OpenAPI gerados em cada serviço), `*.Designer.cs`, `*ModelSnapshot.cs` e o que tem `GeneratedCodeAttribute`.

`CompilerGeneratedAttribute` **não** é excluído. Ele esconde o corpo de todo método `async` (o compilador o transforma numa máquina de estados) e inflaria o número sem testar nada. As migrations escritas à mão contam: os testes de integração as aplicam a um Postgres vazio.

## Tipos de teste

- **Unitários**, na camada de serviço: regras de negócio, validadores, a regra de preço determinística no limite de `999.00`, o mapeamento dos gateways de pagamento com `HttpMessageHandler` falso e o fallback/cache da cotação.
- **Integração, com infraestrutura real** (`[Trait("Category","Integration")]`):
  - **Postgres**: todas as migrations aplicadas a um banco vazio, o índice único parcial de `order_items` (compra duplicada rejeitada com `23505`; pedido `Failed` ou jogo removido da biblioteca liberam a recompra), e-mail único, um pagamento por pedido.
  - **MongoDB**: `ux_game_user` e o upsert atômico das avaliações sob 8 escritas concorrentes.
  - **DynamoDB Local**: a reivindicação condicional que garante a idempotência das notificações (20 reivindicações concorrentes, um vencedor).
  - **ElasticMQ**: a ponte para o SQS e o runner local do `notifications-function`: uma mensagem válida vira um item no DynamoDB e sai da fila; uma mensagem que a função não entende volta à fila e, depois de 5 entregas, chega à fila de mensagens mortas; a construção padrão da `Function` (a que a Lambda usa) escreve no DynamoDB Local sem credenciais AWS.
- **API de ponta a ponta**, com o `Program.cs` real (`WebApplicationFactory`): login com cookie `HttpOnly`, CSRF, `/me`, logout e revogação, 401 e 403 por serviço, RBAC de admin, validação, `/health`, `/version`, consumers e serviços de fundo. Só o RabbitMQ (trocado pelo harness em memória do MassTransit) e as chamadas a outros serviços e provedores externos (trocadas por falsos) ficam de fora.

## O que os testes automatizados não cobrem

- O broker RabbitMQ real. A topologia de exchanges e filas é verificada pelo `scripts/smoke.sh` no cluster.
- Kubernetes, AWS e provedores de pagamento reais.
- O frontend: não há suíte automatizada (`npm run build` e `npm run lint` são os únicos scripts). `smoke.sh` e `security-test.sh` exercitam a API por trás das telas.
- Testes de mutação. A cobertura de linhas mostra que o código rodou, não que a asserção certa existe; uma invariante foi conferida quebrando-a de propósito (o índice único parcial de `order_items`: exatamente o teste dele falhou), e o teste da construção padrão da `Function` foi conferido removendo a correção que ele protege.

## Piso no CI

O passo de teste de cada repositório coleta a cobertura e falha abaixo de 40% das linhas (`ubuntu-latest` já traz Docker). O piso de 50% no agregado é conferido por `scripts/test-all.sh`. O job de auditoria de dependências falha se algum pacote NuGet, direto ou transitivo, tiver vulnerabilidade publicada; por isso os projetos de teste fixam `SSH.NET` na 2026.0.1, versão corrigida da dependência que o Testcontainers traz.
