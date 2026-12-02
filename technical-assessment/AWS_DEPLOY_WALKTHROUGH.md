# Implantar as notificações na AWS

Este guia implanta a função de notificações (AWS Lambda, SQS, DynamoDB e dois usuários IAM) numa conta AWS e liga o cluster a ela. É o modo `lambda` com a AWS real. Sem conta AWS, o mesmo modo roda com SQS, Lambda e DynamoDB locais (`global.aws.local.enabled=true`, veja o [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md), passo 5).

O caminho é: `sqs-bridge` (no cluster) → fila SQS → Lambda → DynamoDB, lido de volta pelo `notifications-api`. A decisão está registrada no `notes.md` 102 e 104.

## Região

Use **us-east-2 (Ohio)**. A conta usada aqui é atribuída a essa região, e Lambda, SQS, DynamoDB e CloudFormation respondem `explicit deny in a service control policy` em qualquer outra. Os padrões do repositório (`samconfig.toml`, o chart e o Compose) já apontam para `us-east-2`.

## Pré-requisitos

- Uma conta AWS e um usuário IAM para implantar (não a conta raiz), com um [alerta de orçamento](https://console.aws.amazon.com/billing/home#/budgets) criado antes.
- A [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), a [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) e o Docker. Não precisa de .NET local.
- O sistema rodando num cluster (14 pods). Com Cloudflare WARP, desconecte-o antes: `warp-cli disconnect`.
- O nome do perfil da AWS CLI (`aws configure list-profiles`), conferido com `aws sts get-caller-identity`.

## Passo a passo

### Parte 1: implantar a stack

1. `cd repos/notifications-function`
2. `export AWS_PROFILE=<perfil>` e `export AWS_DEFAULT_REGION=us-east-2`.
3. `bash scripts/aws-probe.sh`: Lambda, SQS, DynamoDB e CloudFormation devem aparecer `LIBERADO`.
4. `make build`: publica a função em `build/function/` num contêiner com o SDK .NET.
5. `sam deploy --guided`: aceite os padrões do `samconfig.toml` (stack `fiap-games-notifications`, região `us-east-2`, `EmailProvider=console`, `ResendApiKey` em branco) e responda `y` à criação do papel IAM e a `Deploy this changeset?`.
6. `aws cloudformation describe-stacks --stack-name fiap-games-notifications --query "Stacks[0].Outputs" --output table`: anote `QueueUrl`, `NotificationsTableName`, `BridgeUserName` e `ReaderUserName`.

Parâmetros do template: `EmailProvider` (`console` só registra o e-mail no CloudWatch; `resend` envia de verdade), `ResendApiKey` e `ResendFromAddress` (padrão `onboarding@resend.dev`).

### Parte 2: duas chaves de acesso

São segredos: não vão para o chat nem para o git. Cada usuário IAM faz uma coisa só.

7. `aws iam create-access-key --user-name <BridgeUserName>`: para o `sqs-bridge` (só `sqs:SendMessage`).
8. `aws iam create-access-key --user-name <ReaderUserName>`: para o `notifications-api` (só leitura no DynamoDB). O segredo aparece uma única vez.

### Parte 3: ligar o cluster

9. Em `orchestration/`, numa instalação nova rode antes `scripts/gen-secrets.sh` e some `-f secrets.local.yaml`. Num `helm upgrade` de uma release que já tem os segredos, o `--reset-then-reuse-values` os mantém.

   ```bash
   helm upgrade fiap-games . --kubeconfig <kubeconfig> --reset-then-reuse-values \
     --set global.notifications.processor=lambda --set global.aws.region=us-east-2 \
     --set global.aws.queueUrl=<QueueUrl> \
     --set global.aws.notificationsTable=<NotificationsTableName> \
     --set aws.bridge.accessKeyId=<id> --set aws.bridge.secretAccessKey=<segredo> \
     --set aws.reader.accessKeyId=<id> --set aws.reader.secretAccessKey=<segredo>
   ```

   No Docker Compose, as mesmas informações vão no `compose/.env` (`AWS_REGION`, `SQS_QUEUE_URL`, `NOTIFICATIONS_TABLE`, `BRIDGE_AWS_*`, `READER_AWS_*`, `NOTIFICATIONS_PROCESSOR=lambda`) e o comando é `docker compose --profile aws up -d`.
10. `kubectl wait -n fiap-games --for=condition=ready pod --all --timeout=240s`: 15 pods, agora com o `sqs-bridge`.
11. `EXPECT_NOTIFICATIONS=lambda scripts/smoke.sh <url do gateway>`: confere que uma compra e um cadastro passaram por `sqs-bridge` → SQS → Lambda → DynamoDB e voltaram pelo `notifications-api` com `source = lambda`.

Para voltar ao processamento no cluster, use `--set global.notifications.processor=local`; para comparar os dois, `both`.

## Problemas conhecidos

| Sintoma | Causa | Correção |
|---|---|---|
| `explicit deny in a service control policy` | a conta é atribuída a uma região e o comando rodou em outra | usar `us-east-2` |
| `sam build` → `No dotnet cli executable found!` | o `sam build` procura um SDK .NET local | usar `make build` (Docker) e depois `sam deploy`; o `CodeUri` do template é `build/function` |
| `scripts/aws-probe.sh: Set AWS_PROFILE first` | o script não escolhe a conta por conta própria | `export AWS_PROFILE=<perfil>` |
| probes com `no route to host` ao ligar a AWS (k3s) | o Cloudflare WARP conectado leva a rede dos pods para o túnel dele | `warp-cli disconnect` |

## Onde ver a Lambda executando

Na região **us-east-2**:

- **Console do Lambda → a função → Monitor:** invocações, duração e erros (os gráficos atrasam um ou dois minutos), e *View CloudWatch logs*.
- **CloudWatch → Log groups → `/aws/lambda/<FunctionName>`:** um stream por execução. Com `EmailProvider=console`, os e-mails de boas-vindas e de compra aparecem impressos ali.
- **DynamoDB → Explore items → a tabela de notificações:** as linhas que a função gravou.
- Pelo terminal: `make logs`, em `repos/notifications-function`.

Mensagens que a função não consegue tratar voltam para a fila e, depois de 5 tentativas, vão para a fila de mensagens mortas (`DeadLetterQueueUrl`, nas saídas da stack).

## Desfazer

`sam delete --stack-name fiap-games-notifications` e, em seguida, apague as duas chaves de acesso no IAM. Nada mais é criado.

## Terraform

O diretório `terraform/` de `notifications-function` descreve a mesma stack. Ele existe como alternativa ao SAM (`make tf-init`, `make tf-plan`, `make tf-apply`, `make tf-destroy`); o caminho usado e verificado é o SAM.
