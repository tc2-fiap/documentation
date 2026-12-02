# FIAP Games — Cobertura de Testes

Baseado em [`base-project/docs/DOCUMENTATION.md` §7.1](https://github.com/KainanGuerra/fiap-games/blob/main/docs/DOCUMENTATION.md), adaptado para oito projetos .NET independentes (os seis serviços de backend, o `notifications-function` e o `sqs-bridge`) em vez de uma única solução monolítica: não existe uma única execução agregada de `dotnet test --collect`, então cada projeto é medido sozinho e o agregado abaixo soma as linhas dos oito relatórios.

## Como medir

```bash
cd repos/orchestration
scripts/test-all.sh                  # os oito projetos; imprime a tabela e o agregado
scripts/test-all.sh orders catalog   # só alguns
MIN_SERVICE=40 MIN_TOTAL=50 scripts/test-all.sh   # pisos (os valores padrão); sai com erro abaixo deles
```

Só precisa de **Docker**: o SDK do .NET roda num contêiner (`mcr.microsoft.com/dotnet/sdk:10.0`), com o socket do Docker montado e a rede do host, para que o **Testcontainers** suba, ao lado, um Postgres, um MongoDB, um DynamoDB Local e um ElasticMQ de verdade. As imagens são puxadas na primeira vez (desligue o Cloudflare WARP antes). Sem Docker os testes de integração são **pulados com uma mensagem**, nunca aprovados em silêncio. Em um projeto só: `cd <repo>/tests/<projeto> && dotnet test --collect:"XPlat Code Coverage" --settings coverlet.runsettings` (com o SDK local e o Docker acessível).

Cada execução gera um relatório Cobertura. A **única** coisa excluída da contagem é código gerado, em `coverlet.runsettings` de cada projeto de teste: `**/obj/**` (inclui a saída do gerador de comentários do OpenAPI, 377 linhas por serviço), `**/*.Designer.cs` e `**/*ModelSnapshot.cs` das migrations do EF, e o que tem `GeneratedCodeAttribute`. **Não** se exclui `CompilerGeneratedAttribute`: ele esconde o corpo de todo método `async` (que o compilador transforma numa máquina de estados), o que inflaria o número sem testar nada (isso aconteceu numa primeira medição desta rodada e foi corrigido). As migrations escritas à mão (`Up`/`Down`) **contam**: os testes de integração as aplicam a um Postgres vazio.

## Cobertura de linhas agregada: 85,0%

5.871 de 6.908 linhas, medidas em **02/12/2026** com `scripts/test-all.sh`: **437 testes passam, 0 falham, 0 ignorados.** Antes desta rodada o agregado era 17,7% (1.845 de 10.442 linhas, 303 testes, 6 ignorados); o denominador caiu porque o código gerado deixou de ser contado, e o numerador subiu porque `Program.cs`, os endpoints, a autenticação e a persistência passaram a ser exercitados de verdade.

| Projeto | Linhas cobertas / total | Cobertura | Testes (todos passam) |
|---|---|---|---|
| `users-api` | 962 / 1.108 | 86,8% | 82 |
| `catalog-api` | 1.436 / 1.618 | 88,8% | 125 |
| `orders-api` | 976 / 1.253 | 77,9% | 56 |
| `payments-api` | 982 / 1.168 | 84,1% | 65 |
| `notifications-api` | 747 / 892 | 83,7% | 32 |
| `platform-api` | 420 / 489 | 85,9% | 37 |
| `notifications-function` | 252 / 253 | 99,6% | 29 |
| `sqs-bridge` | 96 / 127 | 75,6% | 11 |
| **Total** | **5.871 / 6.908** | **85,0%** | **437** |

Os 6 testes do leitor DynamoDB (`DynamoNotificationReaderTests`) e os do store do `notifications-function` já rodavam no CI contra um DynamoDB Local de um service container; **localmente** ficavam ignorados. Agora um fixture sobe o DynamoDB Local (e o ElasticMQ, no `sqs-bridge`) por Testcontainers, e os mesmos testes rodam em qualquer máquina com Docker. O `payments-api` varia ±0,3 ponto entre execuções pelo tempo do serviço de polling.

## Como os testes se dividem

- **Unitários**, na camada de serviço, com repositório mockado (os que já existiam): regras de negócio, validadores, a regra determinística de preço no limite de `999.00`, o mapeamento dos gateways de pagamento com `HttpMessageHandler` falso (`notes.md` 38), o fallback/cache da cotação.
- **De integração, com infraestrutura real** (`[Trait("Category","Integration")]`): um **Postgres** real aplica todas as migrations a um banco vazio e valida o que um mock não reproduz, como o índice único parcial de `order_items` (compra duplicada rejeitada com `23505`; pedido `Failed` ou jogo removido da biblioteca liberam a recompra), e-mail único, a unicidade de um pagamento por pedido; um **MongoDB** real valida o `ux_game_user` e o upsert atômico das avaliações sob 8 escritas concorrentes; o **DynamoDB Local** valida a reivindicação condicional que garante a idempotência das notificações (20 reivindicações concorrentes, um vencedor); o **ElasticMQ** valida a ponte para o SQS.
- **A API de ponta a ponta**, com o `Program.cs` de verdade (`WebApplicationFactory`): login com cookie `HttpOnly`, CSRF, `/me`, logout e revogação, 401 e 403 por serviço, RBAC de admin, validação, `/health` e `/version`, os consumers e os serviços de fundo. Aí só duas coisas são trocadas: o **RabbitMQ pelo harness em memória do MassTransit**, e as chamadas HTTP a outros serviços ou a provedores externos por um falso. O cliente do Kubernetes do `platform-api` roda sobre um `DelegatingHandler` falso que serve a lista de pods e registra os PATCH.

## O que **não** é coberto por teste automatizado

- O **broker RabbitMQ real**: o harness em memória não reproduz a topologia de exchanges e filas (os nomes saem do namespace dos contratos); isso é verificado pelo `scripts/smoke.sh` no cluster (50/50).
- O **Kubernetes real**, a **AWS real** (Lambda, SQS e DynamoDB reais: só o DynamoDB Local e o ElasticMQ) e os **provedores de pagamento reais** (sandbox).
- O **frontend**: `repos/frontend` não tem suíte automatizada (`npm run build` e `npm run lint` são seus únicos scripts, sem `vitest`/`jest`); as telas são verificadas à mão num navegador, e `scripts/smoke.sh` e `security-test.sh` exercitam a API por trás delas.
- Mutação: não há testes de mutação. A cobertura de linhas diz que o código **rodou**, não que a asserção certa existe; só uma invariante foi conferida quebrando-a de propósito (o índice único parcial de `order_items`, numa cópia: exatamente o teste dele falhou).

## O piso no CI

O passo de teste de cada repositório coleta a cobertura e **falha se ficar abaixo de 40%** das linhas (`ubuntu-latest` já traz Docker, então os testes de integração rodam lá). O agregado de 50% é conferido por `scripts/test-all.sh`, que também falha abaixo dele.
