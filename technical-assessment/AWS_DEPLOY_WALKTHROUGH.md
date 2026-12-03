# Implantar as notificações na AWS

Este guia implanta a função de notificações (AWS Lambda, SQS, DynamoDB e dois usuários IAM) numa conta AWS e liga o cluster a ela. É o modo `lambda` com a AWS real. Sem conta AWS, o mesmo modo roda com SQS, Lambda e DynamoDB locais (`global.aws.local.enabled=true`, veja o [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md), passo 5).

O caminho é: `sqs-bridge` (no cluster) → fila SQS → Lambda → DynamoDB, lido de volta pelo `notifications-api`. A decisão está registrada no `notes.md` 102 e 104.

## Região

Os padrões do repositório (`samconfig.toml`, `terraform/`, o chart e o Compose) apontam para `us-east-2`. Qualquer região serve, desde que a conta tenha Lambda, SQS, DynamoDB e CloudFormation liberados nela e que ela ofereça o runtime `dotnet10`. A seção "Perfil e região da AWS", abaixo, mostra como verificar e o que trocar se a região for outra.

## Pré-requisitos

- Uma conta AWS e um usuário IAM para implantar (não a conta raiz), com um [alerta de orçamento](https://console.aws.amazon.com/billing/home#/budgets) criado antes.
- A [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), a [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) e o Docker. Não precisa de .NET local.
- O sistema rodando num cluster (14 pods). Com Cloudflare WARP, desconecte-o antes: `warp-cli disconnect`.
- Um perfil da AWS CLI e a região da conta (a próxima seção mostra como obter os dois).

## Perfil e região da AWS

**Perfil.** É o nome de uma credencial guardada pela AWS CLI. O nome é livre; aqui o exemplo é `fiap`.

- Ver os perfis que já existem: `aws configure list-profiles`.
- Criar um perfil com as chaves de um usuário IAM: `aws configure --profile fiap`. Ele pede o *Access Key ID*, o *Secret Access Key*, a região padrão (`us-east-2`) e o formato (`json`). As chaves vêm do console da AWS, em IAM → Usuários → seu usuário → Credenciais de segurança → Criar chave de acesso.
- Com IAM Identity Center (login único, sem chaves): `aws configure sso --profile fiap`.
- Conferir que funciona e qual identidade é: `AWS_PROFILE=fiap aws sts get-caller-identity`. O `Arn` deve ser de um usuário (`…:user/…`) ou de um papel, nunca `…:root`.
- Usar: `export AWS_PROFILE=fiap`. Os scripts deste projeto recusam rodar sem essa variável, para não escolher uma conta por você.

**Região.** Nem toda conta pode usar todos os serviços em todas as regiões: o plano da conta ou uma política da organização (SCP) podem negá-los em algumas, com o erro `explicit deny in a service control policy`. O que vale é a região em que a **sua** conta tem os serviços liberados.

- A região padrão do perfil (`aws configure get region --profile fiap`) não é necessariamente a que você vai usar. Para este projeto vale o `AWS_DEFAULT_REGION` do passo 2; sem ele, os comandos usam a padrão do perfil.
- Para descobrir quais regiões a conta aceita, rode a sonda em cada candidata. Ela só faz perguntas de leitura e não cria nada:

  ```bash
  cd repos/notifications-function
  for r in us-east-1 us-east-2 us-west-2 sa-east-1; do
    echo "$r: $(AWS_DEFAULT_REGION=$r bash scripts/aws-probe.sh | grep -c '^BLOQUEADO') bloqueado(s)"
  done
  ```

  Troque a lista pelas regiões que lhe interessam. `0 bloqueado(s)` significa que a região serve.
- Se a escolhida não for `us-east-2`, troque em todos os lugares, porque as peças se procuram pela região: `AWS_DEFAULT_REGION` (passo 2), `region` no `samconfig.toml` (e em `terraform/`), `--set global.aws.region=…` no `helm upgrade` (passo 8) e `AWS_REGION` no `.env` do Compose. Se uma delas ficar para trás, a fila e a tabela não são encontradas.

## Passo a passo

### Parte 1: implantar a stack

1. `cd repos/notifications-function`
2. `export AWS_PROFILE=<perfil>` e `export AWS_DEFAULT_REGION=us-east-2` (ou a região que a sua conta aceitar).
3. `bash scripts/aws-probe.sh`: Lambda, SQS, DynamoDB e CloudFormation devem aparecer `LIBERADO`.
4. `make build`: publica a função em `build/function/` num contêiner com o SDK .NET.
5. `sam deploy --guided`: aceite os padrões do `samconfig.toml` (stack `fiap-games-notifications`, região `us-east-2`, `EmailProvider=console`, `ResendApiKey` em branco) e responda `y` à criação do papel IAM e a `Deploy this changeset?`.
6. Guarde as saídas da stack em variáveis (a stack e as saídas têm nomes fixos, definidos no `template.yaml`):

   ```bash
   S=fiap-games-notifications
   out() { aws cloudformation describe-stacks --stack-name $S --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text; }
   QUEUE_URL=$(out QueueUrl); TABLE=$(out NotificationsTableName)
   BRIDGE_USER=$(out BridgeUserName); READER_USER=$(out ReaderUserName)
   ```

Parâmetros do template: `EmailProvider` (`console` só registra o e-mail no CloudWatch; `resend` envia de verdade), `ResendApiKey` e `ResendFromAddress` (padrão `onboarding@resend.dev`).

### Parte 2: duas chaves de acesso

São segredos: não vão para o chat, para o git nem para o histórico do shell. Cada usuário IAM faz uma coisa só (o do `sqs-bridge` só envia à fila; o do `notifications-api` só lê a tabela). Os comandos abaixo criam as duas chaves e as gravam direto num arquivo só seu, com modo 600, sem imprimi-las (precisa do `jq`). O segredo aparece uma única vez, e ele só existe nesse arquivo.

7. ```bash
   b=$(aws iam create-access-key --user-name "$BRIDGE_USER" --query AccessKey --output json)
   r=$(aws iam create-access-key --user-name "$READER_USER" --query AccessKey --output json)
   ( umask 077; cat > ~/aws-real.values.yaml <<EOF
   aws:
     bridge:
       accessKeyId: "$(jq -r .AccessKeyId <<<"$b")"
       secretAccessKey: "$(jq -r .SecretAccessKey <<<"$b")"
     reader:
       accessKeyId: "$(jq -r .AccessKeyId <<<"$r")"
       secretAccessKey: "$(jq -r .SecretAccessKey <<<"$r")"
   EOF
   ); unset b r
   ```

### Parte 3: ligar o cluster

8. Em `orchestration/`, no k3s (numa instalação nova, rode antes `scripts/gen-secrets.sh` e some `-f secrets.local.yaml`; num `helm upgrade` de uma release que já tem os segredos, o `--reset-then-reuse-values` os mantém):

   ```bash
   export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
   helm upgrade fiap-games . --reset-then-reuse-values -f ~/aws-real.values.yaml \
     --set global.notifications.processor=lambda --set global.aws.region=us-east-2 \
     --set global.aws.queueUrl=$QUEUE_URL --set global.aws.notificationsTable=$TABLE
   kubectl -n fiap-games rollout restart deploy/sqs-bridge deploy/notifications-api
   ```

   Sem o arquivo de chaves, tudo pode ir na própria linha de comando (as chaves ficam no histórico do shell; use só numa máquina sua, e limpe o histórico depois). Os valores `<...>` vêm das saídas da stack (`$QUEUE_URL` e `$TABLE`, passo 6) e das chaves do passo 7:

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

   O `rollout restart` é necessário porque mudar ConfigMap ou Secret não reinicia os pods sozinho. No Docker Compose, as mesmas informações vão no `compose/.env` (`AWS_REGION`, `SQS_QUEUE_URL`, `NOTIFICATIONS_TABLE`, `BRIDGE_AWS_*`, `READER_AWS_*`, `NOTIFICATIONS_PROCESSOR=lambda`) e o comando é `docker compose --profile aws up -d`.
9. `kubectl wait -n fiap-games --for=condition=ready pod --all --timeout=240s`: 15 pods, agora com o `sqs-bridge`.
10. `EXPECT_NOTIFICATIONS=lambda scripts/smoke.sh http://localhost:30080`: confere que uma compra e um cadastro passaram por `sqs-bridge` → SQS → Lambda → DynamoDB e voltaram pelo `notifications-api` com `source = lambda`. (`http://localhost:30080` é o gateway do k3s; no Compose é `http://localhost`.)
11. Quando não precisar mais do arquivo de chaves, apague-o: `rm ~/aws-real.values.yaml`. O Helm guarda os valores no Secret da release.

Para voltar ao processamento no cluster, use `--set global.notifications.processor=local`; para comparar os dois, `both`.

## Problemas conhecidos

| Sintoma | Causa | Correção |
|---|---|---|
| `explicit deny in a service control policy` | o serviço não está liberado para a conta nessa região | rodar a sonda em outras regiões (seção "Perfil e região da AWS") e usar uma com `0 bloqueado(s)` |
| `sam build` → `No dotnet cli executable found!` | o `sam build` procura um SDK .NET local | usar `make build` (Docker) e depois `sam deploy`; o `CodeUri` do template é `build/function` |
| `scripts/aws-probe.sh: Set AWS_PROFILE first` | o script não escolhe a conta por conta própria | `export AWS_PROFILE=<perfil>` |
| probes com `no route to host` ao ligar a AWS (k3s) | o Cloudflare WARP conectado leva a rede dos pods para o túnel dele | `warp-cli disconnect` |

## Onde ver a Lambda executando

Na região em que a stack foi implantada (`us-east-2` por padrão):

- **Console do Lambda → a função → Monitor:** invocações, duração e erros (os gráficos atrasam um ou dois minutos), e *View CloudWatch logs*.
- **CloudWatch → Log groups → `/aws/lambda/…` (o nome completo da função sai de `out FunctionName`):** um stream por execução. Com `EmailProvider=console`, os e-mails de boas-vindas e de compra aparecem impressos ali.
- **DynamoDB → Explore items → a tabela de notificações:** as linhas que a função gravou.
- Pelo terminal: `make logs`, em `repos/notifications-function`.

Mensagens que a função não consegue tratar voltam para a fila e, depois de 5 tentativas, vão para a fila de mensagens mortas (`DeadLetterQueueUrl`, nas saídas da stack).

## Desfazer

`sam delete --stack-name fiap-games-notifications` e, em seguida, apague as duas chaves de acesso no IAM. Nada mais é criado.

## Terraform

O diretório `terraform/` de `notifications-function` descreve a mesma stack. Ele existe como alternativa ao SAM (`make tf-init`, `make tf-plan`, `make tf-apply`, `make tf-destroy`); o caminho usado e verificado é o SAM.
