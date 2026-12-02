# Notificações por fonte

A página `/admin/events` tem duas abas: **Eventos gerais** (users, orders e payments) e **Notificações**. Esta tem uma sub-aba por fonte: *Processamento local*, *Lambda local* e *AWS Lambda*. Cada uma lista só o que a sua fonte guarda e, se não puder ser lida, diz o motivo e o que verificar.

## Fase 2 → Fase 3

Na Fase 2 havia uma única tabela com todos os eventos e mensagens, e as notificações vinham só do Postgres. Na Fase 3 as notificações podem estar no Postgres, no DynamoDB Local ou no DynamoDB da AWS. A tela separa as três fontes, lê cada uma independentemente do `processor` e mostra a origem certa de cada linha.

## Como ver funcionando

`http://localhost:30080/admin/events?tab=notifications&source=local|lambda-local|lambda` (k3s; faça login como admin). A aba e a sub-aba ficam na URL.

- Cada sub-aba tem um ponto de estado: verde (disponível), cinza (não configurada), vermelho (sem resposta).
- Fonte disponível: tabela paginada (20 por página) com origem, tipo, destinatário, status e data, filtros por tipo, status e datas, e o corpo da mensagem ao clicar na linha.
- Fonte que não recebe novas no modo atual: aviso de que a aba mostra só o histórico.
- Fonte indisponível: painel com o motivo, o detalhe técnico, o que verificar e o botão *Tentar de novo*.

```bash
kubectl -n fiap-games scale deploy/dynamodb-local --replicas=0    # a aba Lambda local fica vermelha
kubectl -n fiap-games scale deploy/dynamodb-local --replicas=1    # volta; sem tabela, vira "table-missing" até o runner reiniciar
```

## Como é construído

- **API** (`notifications-api`): `Application/Abstractions/NotificationSourceCatalog.cs` guarda um leitor por fonte, quando configurada. `Program.cs` monta o catálogo. `Endpoints/NotificationsEndpoints.cs` expõe a API.
- **`GET /api/notifications/admin/sources`** (Admin): para cada fonte devolve `{ source, origin, state, reason, detail, processing }`. `state` é `available`, `disabled` ou `unreachable`. A sonda é uma leitura de um item com tempo limite de 3 s.
- **`GET /api/notifications/admin?source=`**: lista uma fonte (leitura com limite de 15 s). Responde 409 se a fonte não está configurada, 503 se não pôde ser lida (ambos ProblemDetails com `reason` e `detail`) e 400 para um `source` inválido. Sem `source`, devolve a união das fontes configuradas, pulando a que falhar (usada no detalhe do pedido).
- **`origin`**: cada notificação traz `notifications-api` (`local`) ou `notifications-function` (`lambda` e `lambda-local`), calculado na API.
- **`processing`**: `local` é `true` se o `processor` é `local` ou `both`; `lambda-local` e `lambda` são `true` se o `processor` é `lambda` ou `both` e o `lambdaTarget` aponta para eles.
- **Frontend**: `pages/AdminEventsPage.tsx` (abas e URL), `components/NotificationSourcesPanel.tsx` (sub-abas, estados e textos), `components/Tabs.tsx`, `api/processedBy.ts` (selos).

Diagramas: [eventos do sistema](../diagrams/system-events.md), [modos de notificação](../diagrams/notification-modes.md).

## Motivos de indisponibilidade

| `reason` | Quando | O que a tela sugere |
|---|---|---|
| `not-configured` | a instalação não tem as configurações da fonte (o `detail` nomeia a chave) | Lambda local: `global.aws.local.enabled=true` (Compose: `make local-aws`). AWS Lambda: `global.aws.notificationsTable` e `aws.reader.*`. Local: valores `postgres.*` |
| `unreachable` | sem resposta ou tempo esgotado | pods `postgres`, `dynamodb-local`, `elasticmq`, `notifications-function-local`; rede, região e status da AWS |
| `access-denied` | credenciais recusadas | `aws.reader.*` e a permissão `dynamodb:Query`; secret `postgres-credentials`; reiniciar o `notifications-api` |
| `table-missing` | a tabela ou o schema não existe | o runner cria a tabela ao subir; deploy do stack na AWS; migrações do Postgres |
| `error` | outro erro | logs do `notifications-api` |

O `detail` é só o tipo da falha (por exemplo `HttpRequestException`); a mensagem da exceção não sai da API.

## Configuração

| Variável do `notifications-api` | Origem no Helm | Efeito |
|---|---|---|
| `Notifications__Processor` | `global.notifications.processor` | quem processa as novas |
| `Notifications__LambdaTarget` | `global.notifications.lambdaTarget` | qual Lambda recebe as novas (`aws` ou `local`); vazio escolhe a configurada |
| `Postgres__*` | `postgres.*` | fonte `local` (legível sempre que há `Postgres__Password`) |
| `Dynamo__NotificationsTable`, `Dynamo__Region` | `global.aws.notificationsTable`, `global.aws.region` | fonte `lambda` |
| `DynamoLocal__ServiceUrl`, `DynamoLocal__NotificationsTable`, `DynamoLocal__Region` | `global.aws.local.*` | fonte `lambda-local` |

Ler não depende de processar: o histórico de uma fonte que o modo atual não alimenta continua listável.

## Verificação

`scripts/smoke.sh` tem o passo *Notification sources*: o endpoint lista as três fontes e toda fonte indisponível traz um `reason`. Com `EXPECT_NOTIFICATIONS`, confere ainda que a fonte esperada está `available` com `processing: true` e que as linhas trazem a origem certa. Em `both` o resultado é 60 verificações, 0 falhas.

Testes de `notifications-api`: `NotificationSourceCatalogTests` (estados, tempo limite, classificação das falhas, origem) e, em `NotificationsApiIntegrationTests`, os cenários contra Postgres e DynamoDB Local reais: fonte disponível, histórico legível fora do modo, 409 e 503, tabela inexistente e endpoint que recusa conexão, e acesso negado a quem não é admin.

## Decisões

[`notes.md`](../spec/notes.md): 117 (os três valores de `source`), 118 (leitura por fonte, independente do processador), 119 (DynamoDB Local em volume, para o histórico da aba local sobreviver a reinícios).

## Limites

- O `notifications-api` lê um DynamoDB local e um da AWS, no máximo, e as duas leituras são independentes.
- Uma leitura no DynamoDB percorre até 2000 linhas por consulta; acima disso as mais antigas não são listadas.
- A união (sem `source`) pagina cada leitor com janela de até 100 linhas e serve ao detalhe do pedido; a tela de eventos usa sempre uma fonte.
- O DynamoDB Local pertence ao volume da release: apagar o PVC apaga o histórico da aba *Lambda local*.
