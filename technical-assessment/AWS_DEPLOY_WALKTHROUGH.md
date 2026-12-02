# Passo a passo — implantando as notificações serverless na AWS, depois que a conta funcionou

**Status: feito e verificado em 01/12/2026.** A stack do `notifications-function` (AWS Lambda, SQS, DynamoDB e dois usuários IAM) foi implantada numa conta AWS pessoal nova em **us-east-2 (Ohio)**, ligada ao cluster k3s, e o `EXPECT_NOTIFICATIONS=1 scripts/smoke.sh` passou **23/23**, incluindo uma compra e um cadastro que percorreram `sqs-bridge` → SQS → Lambda → DynamoDB e foram lidos de volta pelo `notifications-api`. Esta página registra o que foi feito, em ordem, e o que deu errado no caminho. O registro da decisão é o `notes.md` 104.

## 1. Por que houve um desvio

O primeiro `sam deploy` falhou com `explicit deny in a service control policy`, e uma sonda somente de leitura mostrou Lambda, SQS, DynamoDB e CloudFormation negados. Suspeitamos do plano gratuito, depois de uma verificação de conta pendente. **Era a região:** uma conta do plano gratuito é atribuída a uma região (aqui *us-east-2 (Ohio)*; o console diz "Return to United States (Ohio) us-east-2… para acessar outras regiões, faça upgrade do plano"), e todas as tentativas anteriores rodaram em `us-east-1`. A mesma sonda em `us-east-2` liberou tudo, sem upgrade. A mensagem do CloudShell "account verification is in progress" **não** foi explicada por isso e pode ser outro assunto.

## 2. Pré-requisitos

- Uma conta AWS e um usuário IAM para implantar (aqui `fiap-deployer`, não a conta raiz), com um [alerta de orçamento](https://console.aws.amazon.com/billing/home#/budgets) criado antes.
- A [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), a [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) e o Docker (não precisa de .NET local).
- Um cluster rodando com o sistema de pé (14 pods). Em máquina com Cloudflare WARP, **desconecte-o antes** (`warp-cli disconnect`) — veja `KIND_STARTUP_FAILURE.md` §6.
- O nome do seu perfil da AWS CLI: `aws configure list-profiles`; confira com `aws sts get-caller-identity`.

## 3. Passo a passo

Parte 1 — implantar na AWS (cria recursos reais):

1. `cd repos/notifications-function`
2. `export AWS_PROFILE=<perfil>` e `export AWS_DEFAULT_REGION=us-east-2`.
3. `bash scripts/aws-probe.sh` — Lambda, SQS, DynamoDB e CloudFormation devem aparecer `LIBERADO`. Se não, veja o §4.
4. `make build` — publica a função em `build/function/` dentro de um contêiner com o SDK .NET. Termina com `Built build/function (...)`.
5. `sam deploy --guided` — aceite os padrões (vêm do `samconfig.toml`: stack `fiap-games-notifications`, região `us-east-2`, `EmailProvider=console`, deixe `ResendApiKey` em branco); responda `y` à criação do papel IAM e a `Deploy this changeset?`. Termina com `Successfully created/updated stack`.
6. `aws cloudformation describe-stacks --stack-name fiap-games-notifications --query "Stacks[0].Outputs" --output table` — anote `QueueUrl`, `NotificationsTableName`, `BridgeUserName` e `ReaderUserName`.

Parte 2 — duas chaves de acesso (são segredos: nunca cole no chat, nunca commite):

7. `aws iam create-access-key --user-name <BridgeUserName>` → para o `sqs-bridge`.
8. `aws iam create-access-key --user-name <ReaderUserName>` → para o `notifications-api`. O segredo aparece uma única vez.

Parte 3 — ligar o cluster:

9. `cd ../orchestration` (o chart exige os segredos gerados: se for uma instalação nova, rode antes `scripts/gen-secrets.sh` e some `-f secrets.local.yaml`; num `helm upgrade` de uma release que já os tem, o `--reset-then-reuse-values` os mantém), depois:
   ```bash
   helm upgrade fiap-games . --kubeconfig <kubeconfig> --reset-then-reuse-values \
     --set global.notifications.processor=lambda --set global.aws.region=us-east-2 \
     --set global.aws.queueUrl=<QueueUrl> \
     --set global.aws.notificationsTable=<NotificationsTableName> \
     --set aws.bridge.accessKeyId=<id> --set aws.bridge.secretAccessKey=<segredo> \
     --set aws.reader.accessKeyId=<id> --set aws.reader.secretAccessKey=<segredo>
   ```
10. `kubectl wait -n fiap-games --for=condition=ready pod --all --timeout=240s` — 15 pods, agora com `sqs-bridge` e `notifications-api`.
11. `EXPECT_NOTIFICATIONS=lambda scripts/smoke.sh <url do gateway>` — esperado `23 passed, 0 failed`. Para voltar ao cluster processando as notificações sozinho, `--set global.notifications.processor=local` (ou `both` para comparar); veja o `notes.md` 106.

## 4. O que deu errado, e por quê

| Sintoma | Causa | Correção |
|---|---|---|
| `explicit deny in a service control policy` em Lambda, SQS, DynamoDB, CloudFormation | a conta é atribuída a uma região e os comandos rodaram em outra | usar a região atribuída (`us-east-2`); os padrões do repositório já dizem isso |
| `sam build` → `No dotnet cli executable found!` | o `sam build` procura um SDK .NET local, que esta máquina não tem | usar `make build` (Docker) e depois `sam deploy`; o `CodeUri` do template é `build/function` |
| `scripts/aws-probe.sh: Set AWS_PROFILE first` | o script se recusa a adivinhar qual conta ler | `export AWS_PROFILE=<perfil>` |
| Probes falhando com `no route to host` logo após ligar a AWS (só no k3s) | o Cloudflare WARP conectado joga a rede dos pods no túnel dele | `warp-cli disconnect` |

## 5. Onde ver a Lambda executando

Tudo na região **us-east-2**:

- **Console do Lambda → a função → Monitor:** invocações, duração, erros (os gráficos atrasam um ou dois minutos) e *View CloudWatch logs*.
- **CloudWatch → Log groups → `/aws/lambda/<FunctionName>`:** um stream por execução. Com `EmailProvider=console` os e-mails de boas-vindas e de compra aparecem impressos aqui em vez de serem enviados.
- **DynamoDB → Explore items → a tabela de notificações:** as linhas que a função registrou.
- Pelo terminal: `make logs` em `repos/notifications-function`.

## 6. Desfazer e custo

`sam delete --stack-name fiap-games-notifications`, depois apague as duas chaves de acesso no IAM. Nada mais foi criado. O custo real **não foi medido**.

## 7. Não verificado

O custo mensal real; uma mensagem caindo na dead-letter queue; um provedor de e-mail real (`EmailProvider=resend`); e que o `terraform/` opcional cria o mesmo que o template SAM (nunca foi aplicado).
