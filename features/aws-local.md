# AWS local

A parte da AWS das notificações (SQS, Lambda e DynamoDB) roda dentro do cluster ou do Compose, sem conta e sem chaves: ElasticMQ faz o SQS, DynamoDB Local faz o DynamoDB e um runner executa o mesmo código da função. É uma opção equivalente à AWS real, escolhida por configuração.

## Fase 2 → Fase 3

Na Fase 2 não havia parte serverless: o `notifications-api` tratava tudo. Na Fase 3 a função precisava de AWS; a pilha local roda o fluxo inteiro (`sqs-bridge` → fila → função → tabela) em qualquer máquina com Docker, e a mesma `Function` roda nos dois ambientes.

## Como ver funcionando

```bash
# Kubernetes (k3s: http://localhost:30080), a partir de orchestration/
helm upgrade fiap-games . --reset-then-reuse-values \
  --set global.notifications.processor=lambda --set global.aws.local.enabled=true
kubectl -n fiap-games rollout restart deploy/sqs-bridge deploy/notifications-api
kubectl -n fiap-games get pods                  # 18 pods
kubectl -n fiap-games logs deploy/notifications-function-local --tail=5

# Docker Compose, a partir de orchestration/compose/
make local-aws
```

No admin, *Eventos do Sistema → Notificações → Lambda local* lista o que a pilha processou, com o selo **Lambda local** e origem `notifications-function`.

## Como é construído

| Peça | O que é |
|---|---|
| `elasticmq` | `softwaremill/elasticmq-native`, porta 9324 |
| `dynamodb-local` | `amazon/dynamodb-local` com `-sharedDb -dbPath /home/dynamodblocal/data`, dados no volume `dynamodb-local-data` (`awsLocal.dynamodbStorage`); estratégia `Recreate`; no Compose, volume nomeado |
| `notifications-function-local` | o runner `notifications-function/src/FiapGames.Notifications.Function.LocalRunner`, imagem `ghcr.io/tc2-fiap/notifications-function-local` |
| `sqs-bridge` | o mesmo do caminho AWS, apontado para o ElasticMQ por `Sqs__ServiceUrl` |

O runner faz o papel do *event source mapping*: lê até 10 mensagens por vez (long poll de 5 s), monta um `SQSEvent`, chama `Function.HandleAsync`, apaga as mensagens tratadas e deixa na fila as que falharam. Ao subir, cria a fila `fiap-notifications` (visibilidade 10 s), a fila `fiap-notifications-dlq` (redrive após 5 recebimentos) e as tabelas `fiap-notifications` e `fiap-user-projections` (`DynamoSchema`), e só então grava `READY_FILE` (`/tmp/ready`). O pod fica pronto por essa sonda, então o bridge não envia antes de a fila existir.

Credenciais são fictícias (`local`); a região é `us-east-2`. A `Function` usa `DYNAMODB_ENDPOINT` para falar com o DynamoDB Local.

Manifests: `orchestration/templates/aws/local.yaml` (Deployments, Services, PVC e NetworkPolicies `allow-elasticmq` e `allow-dynamodb-local`) e `orchestration/templates/aws/secret.yaml`. Diagramas: [modos de notificação](../diagrams/notification-modes.md), [topologia](../diagrams/service-topology.md).

## Configuração

| Chave Helm | Padrão | Efeito |
|---|---|---|
| `global.aws.local.enabled` | `false` | sobe a pilha, qualquer que seja o `processor` |
| `global.aws.local.queueName` | `fiap-notifications` | nome da fila |
| `global.aws.local.notificationsTable` | `fiap-notifications` | tabela de notificações |
| `global.aws.local.userProjectionsTable` | `fiap-user-projections` | tabela de usuários |
| `global.aws.local.sqsUrl` | `http://elasticmq:9324` | endpoint do SQS |
| `global.aws.local.dynamoUrl` | `http://dynamodb-local:8000` | endpoint do DynamoDB |
| `global.notifications.lambdaTarget` | `auto` | `aws`, `local` ou `auto` (`local` se a pilha está ligada e não há `global.aws.queueUrl`) |
| `awsLocal.elasticmqImage`, `dynamodbImage`, `runnerImage` | `...:latest` | imagens |
| `awsLocal.dynamodbStorage` | `1Gi` | tamanho do volume |
| `global.appArmorUnconfined` | `false` | vale também para o runner (ver `notes.md` 120) |

Variáveis do runner: `SQS_ENDPOINT`, `DYNAMODB_ENDPOINT`, `NOTIFICATIONS_TABLE`, `USER_PROJECTIONS_TABLE` (obrigatórias); `SQS_QUEUE_NAME` (`fiap-notifications`), `SQS_DLQ_NAME` (`fiap-notifications-dlq`), `SQS_VISIBILITY_TIMEOUT` (10), `EMAIL_PROVIDER` (`console`), `NOTIFICATION_SOURCE` (`lambda-local`), `READY_FILE` (`/tmp/ready`).

No Compose, `make local-aws` exporta `NOTIFICATIONS_PROCESSOR` (padrão `lambda`), `SQS_SERVICE_URL`, `SQS_QUEUE_URL`, `DYNAMO_LOCAL_URL`, `DYNAMO_LOCAL_TABLE`, `NOTIFICATIONS_LAMBDA_TARGET=local` e `AWS_REGION` só para o comando; eles vencem o `compose/.env`.

## Coexistir com a AWS real

As duas pilhas podem estar configuradas juntas. A leitura é independente: a aba *Lambda local* lista o DynamoDB Local e a aba *AWS Lambda* lista a tabela real (`global.aws.notificationsTable` e `aws.reader.*`). `lambdaTarget` decide para qual fila o bridge envia; `lambdaTarget=local` exige `global.aws.local.enabled=true`. Chaves reais só são exigidas pelo que usa a AWS.

## Verificação

`EXPECT_NOTIFICATIONS=lambda-local scripts/smoke.sh http://localhost:30080` (ou `both-local` com `processor=both`). No Compose: `make smoke`. Com `both-local` o resultado é 60 verificações, 0 falhas. Testes: `LocalRunnerTests` (mensagem boa vira linha no DynamoDB Local e sai da fila; mensagem inválida termina na fila de mensagens mortas), `CompositionLocalTests` (a `Function` com `DYNAMODB_ENDPOINT` e sem credenciais AWS).

## Decisões

[`notes.md`](../spec/notes.md): 114 (a pilha local e o runner), 117 (`source = lambda-local`), 118 (leitura por fonte), 119 (DynamoDB Local em volume), 120 (AppArmor).

## Limites

- O runner é um consumidor sequencial: não há janela de agrupamento nem teto de concorrência como no SAM.
- O volume do DynamoDB Local some com `helm uninstall` (o PVC pertence à release).
- Depois de `helm upgrade` que muda ConfigMap ou Secret, reinicie `sqs-bridge` e `notifications-api`.
