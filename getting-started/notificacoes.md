# Notificações: escolher quem as processa

Depois de subir o sistema ([`GETTING_STARTED.md`](GETTING_STARTED.md)), este guia troca o modo de processamento das notificações e mostra como ver o resultado. Os exemplos com `$BASE` usam `BASE=http://localhost` (no k3s, `BASE=http://localhost:30080`).

Uma configuração, `global.notifications.processor`, decide quem trata as notificações de boas-vindas e de compra (a variável `Notifications__Processor` do `notifications-api`). O diagrama está em [`notification-modes.md`](../diagrams/notification-modes.md).

| Valor | Quem processa | Onde grava |
|---|---|---|
| `local` (padrão) | o `notifications-api` | Postgres |
| `lambda` | a função `notifications-function`, alimentada por SQS através do `sqs-bridge` | DynamoDB |
| `both` | os dois; cada evento gera duas notificações | os dois |

A função pode rodar de duas formas, com o mesmo código e o mesmo contrato:

| Forma | O que sobe | Configuração |
|---|---|---|
| **AWS local** | ElasticMQ (SQS), DynamoDB Local e o runner `notifications-function-local`, dentro do cluster ou do Compose | Helm: `global.aws.local.enabled=true`. Compose: `make local-aws` |
| **AWS** | Lambda, SQS e DynamoDB na conta AWS (us-east-2) | `global.aws.queueUrl`, `global.aws.notificationsTable`, `aws.bridge.*` e `aws.reader.*` (passo a passo em [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md)) |

Toda notificação tem um **`source`**: `local` (o `notifications-api` no cluster), `lambda` (a função na AWS) ou `lambda-local` (a mesma função no runner local). Na área de admin ele aparece como o selo **Processado por** (*Local (cluster)*, *AWS Lambda* ou *Lambda local*) e como uma aba própria em *Eventos do Sistema* → *Notificações*. O detalhe de cada pedido mostra o selo e a origem (`notifications-api` ou `notifications-function`).

O Helm define só **por onde passam as novas** notificações: `global.notifications.processor` e `global.notifications.lambdaTarget` (`aws`, `local` ou `auto`; `auto` usa `local` quando `global.aws.local.enabled=true` e não há `global.aws.queueUrl`). **Listar** é independente: cada fonte configurada tem a sua aba, e as duas pilhas (local e AWS) podem coexistir.

## AWS local no Kubernetes

Para trocar de modo, rode um `helm upgrade` a partir de `orchestration/`. Use `--reset-then-reuse-values`: o `--reuse-values` ignora valores novos do chart.

```bash
helm upgrade fiap-games . --reset-then-reuse-values \
  --set global.notifications.processor=lambda \
  --set global.aws.local.enabled=true
kubectl -n fiap-games wait --for=condition=ready pod --all --timeout=240s
EXPECT_NOTIFICATIONS=lambda-local scripts/smoke.sh http://localhost:30080     # 52 checagens
```

Entram quatro pods: `sqs-bridge`, `elasticmq`, `dynamodb-local` e `notifications-function-local` (18 no total). O runner cria sozinho a fila, a fila de mensagens mortas (DLQ) e as duas tabelas, e passa cada lote de até 10 mensagens para a função, como o Lambda faz. Uma mensagem que a função não consegue tratar volta para a fila e, depois de 5 tentativas, vai para a DLQ.

Os valores ficam em `values.yaml`, em `global.aws.local`:

| Chave | Padrão | Uso |
|---|---|---|
| `enabled` | `false` | liga a AWS local |
| `queueName` | `fiap-notifications` | fila de trabalho (a DLQ é `<nome>-dlq`) |
| `notificationsTable` | `fiap-notifications` | tabela de notificações |
| `userProjectionsTable` | `fiap-user-projections` | tabela de projeção de usuários |
| `sqsUrl` | `http://elasticmq:9324` | endpoint do SQS local |
| `dynamoUrl` | `http://dynamodb-local:8000` | endpoint do DynamoDB local |

As imagens estão em `awsLocal.*` (`elasticmqImage`, `dynamodbImage`, `runnerImage`). A pilha local sobe sempre que `global.aws.local.enabled=true`, qualquer que seja o processador, e pode conviver com `global.aws.queueUrl`, `global.aws.notificationsTable` e `aws.*` (AWS real). Com as duas configuradas, `global.notifications.lambdaTarget` escolhe para qual delas o `sqs-bridge` envia (`local` exige `global.aws.local.enabled=true`).

O runner é configurado por variáveis de ambiente, que o chart e o Compose já preenchem:

| Variável | Uso |
|---|---|
| `SQS_ENDPOINT`, `DYNAMODB_ENDPOINT` | endpoints dos emuladores (obrigatórias) |
| `NOTIFICATIONS_TABLE`, `USER_PROJECTIONS_TABLE` | nomes das tabelas (obrigatórias) |
| `SQS_QUEUE_NAME`, `SQS_DLQ_NAME` | nomes das filas (padrão `fiap-notifications` e `fiap-notifications-dlq`) |
| `SQS_VISIBILITY_TIMEOUT` | segundos até uma mensagem com falha voltar à fila (padrão 10) |
| `EMAIL_PROVIDER` | `console` (padrão, o e-mail só vai para o log) ou `resend` |
| `NOTIFICATION_SOURCE` | valor gravado em `source` (padrão `lambda-local` no runner) |

## AWS local no Docker Compose

```bash
cd orchestration/compose
make local-aws      # sobe o sistema e o perfil local-aws, com NOTIFICATIONS_PROCESSOR=lambda
```

Para usar `both`, defina `NOTIFICATIONS_PROCESSOR=both` antes do comando e confira com `EXPECT_NOTIFICATIONS=both-local`.

No Compose, o destino do `sqs-bridge` é dado por `SQS_QUEUE_URL` (e `SQS_SERVICE_URL`, para o emulador). O `make local-aws` exporta esses valores para o ElasticMQ, mais `DYNAMO_LOCAL_URL`, `DYNAMO_LOCAL_TABLE` e `NOTIFICATIONS_LAMBDA_TARGET=local`; as duas últimas fazem a aba *Lambda local* ler o DynamoDB Local e ficar marcada como a que recebe. Para listar também a AWS real, preencha no `compose/.env` `NOTIFICATIONS_TABLE`, `AWS_REGION` e as chaves `READER_AWS_*`: a aba *AWS Lambda* passa a ler a tabela real, como história, enquanto as novas continuam indo para o ElasticMQ.

## Lambda na AWS

Implante a função, crie as duas chaves de acesso e passe os valores ao chart: o passo a passo está em [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md). Depois, `EXPECT_NOTIFICATIONS=lambda scripts/smoke.sh http://localhost:30080` confere a cadeia (esse é o gateway do k3s; no Compose, `http://localhost`). No Compose, as mesmas informações vão no `compose/.env` (`SQS_QUEUE_URL`, `NOTIFICATIONS_TABLE`, `AWS_REGION` e as chaves `BRIDGE_AWS_*` e `READER_AWS_*`; veja o `.env.example`) e o comando é `docker compose --profile aws up -d`.

O comando que liga o cluster (a partir de `orchestration/`), com os valores das saídas da stack e das duas chaves:

```bash
helm upgrade fiap-games . --kubeconfig <arquivo do k3s> --reset-then-reuse-values \
  --set global.notifications.processor=lambda \
  --set global.aws.region=<região da stack> \
  --set global.aws.queueUrl=<QueueUrl da stack> \
  --set global.aws.notificationsTable=<NotificationsTable da stack> \
  --set aws.bridge.accessKeyId=<chave do usuário do bridge> --set aws.bridge.secretAccessKey=<segredo do usuário do bridge> \
  --set aws.reader.accessKeyId=<chave do usuário reader> --set aws.reader.secretAccessKey=<segredo do usuário reader>
kubectl --kubeconfig <arquivo do k3s> -n fiap-games rollout restart deploy/sqs-bridge deploy/notifications-api
```

O `--reset-then-reuse-values` mantém os segredos e valores já instalados; o `rollout restart` é necessário porque mudar ConfigMap ou Secret não reinicia os pods. As chaves ficam no histórico do shell; o walkthrough mostra como passá-las por um arquivo com modo 600.

## Voltar ao modo padrão

```bash
helm upgrade fiap-games . --reset-then-reuse-values --set global.notifications.processor=local
```

O `EXPECT_NOTIFICATIONS` do `smoke.sh` confere o modo escolhido: `local`, `lambda` (AWS real), `lambda-local` (AWS local), `both` (`local` + `lambda`) ou `both-local` (`local` + `lambda-local`).

## O que a aba de uma fonte indisponível diz

Cada sub-aba mostra o estado da fonte (um ponto verde, cinza ou vermelho) e, se ela não pode ser lida, o motivo (`reason`) e o que verificar:

| Motivo | Quando acontece | O que verificar |
|---|---|---|
| `not-configured` | a instalação não tem os valores da fonte | Lambda local: `global.aws.local.enabled=true` (Compose: `make local-aws`). AWS Lambda: `global.aws.notificationsTable` e `aws.reader.*`. Processamento local: valores `postgres.*` e o secret `postgres-credentials` |
| `unreachable` | sem resposta em 3 s | pods `postgres`, `dynamodb-local`, `elasticmq`, `notifications-function-local` (`kubectl -n fiap-games get pods`); na AWS, rede de saída do cluster e região `us-east-2` |
| `access-denied` | credenciais recusadas | `aws.reader.*` e a permissão `dynamodb:Query` do usuário reader; senha do role de notificações; depois, `rollout restart` do `notifications-api` |
| `table-missing` | a tabela ou o schema não existe | o runner cria a tabela ao subir (o pod só fica pronto depois); o deploy do stack na AWS; os logs do `notifications-api` para as migrações |
| `error` | outro erro | logs do `notifications-api` |

A mesma informação está em `GET /api/notifications/admin/sources` (campos `state`, `reason`, `detail` e `processing`), e `scripts/smoke.sh` confere as três fontes no passo *Notification sources*.

## Ver as notificações processadas pela função

Com `processor=lambda` na AWS local, três pontos mostram o que aconteceu:

```bash
# logs do runner: cada mensagem tratada e o e-mail simulado
kubectl -n fiap-games logs deploy/notifications-function-local -f      # Compose: docker compose logs -f notifications-function-local

# as linhas gravadas, pela API (como admin; o login está em [`testes-e-terminal.md`](testes-e-terminal.md))
curl -s "$BASE/api/notifications/admin" -H "Authorization: Bearer $ADMIN_TOKEN" | jq '.items[] | {type, source, recipient}'

# o DynamoDB local, direto (qualquer credencial serve)
kubectl -n fiap-games port-forward svc/dynamodb-local 8000:8000 &
AWS_ACCESS_KEY_ID=local AWS_SECRET_ACCESS_KEY=local aws dynamodb scan \
  --endpoint-url http://localhost:8000 --region us-east-2 --table-name fiap-notifications
```

Na AWS real, os mesmos dados estão nos CloudWatch Logs da função e no DynamoDB.
