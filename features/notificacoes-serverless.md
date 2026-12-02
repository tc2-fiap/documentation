# Notificações serverless

Quem trata as notificações de boas-vindas e de compra é uma configuração: o próprio `notifications-api` (`local`), uma função acionada por fila (`lambda`) ou os dois (`both`). Na função, a cadeia é RabbitMQ → `sqs-bridge` → SQS → função → DynamoDB. Cada notificação grava quem a tratou no campo `source`.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Quem trata | o `notifications-api`, sempre ligado, consome `UserCreatedEvent` e `PaymentProcessedEvent` do RabbitMQ | a função `notifications-function` (AWS Lambda), acionada por mensagens na fila SQS |
| Onde guarda | PostgreSQL, schema `notifications` | DynamoDB (função) ou PostgreSQL (`local`) |
| O `notifications-api` | processa e lista | processa só em `local`/`both`; nos demais casos apenas lê |
| Escolha | nenhuma | `processor` (`local`, `lambda`, `both`) |
| Rastro | nenhum | `source` em cada notificação |

## Como ver funcionando

```bash
# k3s, a partir de orchestration/ (a AWS local dispensa conta: ver aws-local.md)
helm upgrade fiap-games . --reset-then-reuse-values \
  --set global.notifications.processor=lambda --set global.aws.local.enabled=true
kubectl -n fiap-games rollout restart deploy/sqs-bridge deploy/notifications-api
EXPECT_NOTIFICATIONS=lambda-local scripts/smoke.sh http://localhost:30080
```

Na AWS real, o passo a passo está em [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md). Depois de cadastrar um usuário e comprar um jogo, *Eventos do Sistema → Notificações* lista um `Welcome` e um `PurchaseConfirmation` com o selo de quem os tratou.

## Como é construído

- **`sqs-bridge`**: consome `UserCreatedEvent` e `PaymentProcessedEvent` em dois endpoints próprios (`sqs-bridge-user-created`, `sqs-bridge-payment-processed`) e envia ao SQS um corpo `{ "type", "payload" }` (`Consumers/BridgeConsumers.cs`). Só sabe falar com a fila.
- **`notifications-function`**: `Function.HandleAsync` recebe até 10 mensagens, trata cada uma e devolve `BatchItemFailures` só com as que falharam. Só essas voltam à fila. Um `type` desconhecido falha de propósito e cai na fila de mensagens mortas.
- **Idempotência**: antes de enviar, a função reivindica a notificação com um `PutItem` condicional (`attribute_not_exists(DedupeKey)`). A chave é `user-created:{UserId}` ou `payment-processed:{OrderId}`; uma reentrega não envia o e-mail de novo.
- **Pagamento depende do usuário**: o evento de pagamento precisa da projeção criada pelo `UserCreatedEvent` (para saber o e-mail). Sem ela o registro falha e volta à fila, e a nova tentativa acontece depois do tempo de visibilidade. `Rejected` gera `PaymentFailed`; `Approved`, `PurchaseConfirmation`.
- **E-mail**: `EMAIL_PROVIDER=console` (padrão, o e-mail vai para o log; canal `Console`) ou `resend` (canal `Resend`, exige `RESEND_API_KEY`).
- **Infraestrutura como código**: `notifications-function/template.yaml` (AWS SAM; há um equivalente em `terraform/`). O CI faz o deploy a cada push na `main`.
- **Acessos mínimos**: o usuário IAM do bridge só envia à fila (`sqs:SendMessage`); o do leitor só faz `GetItem`/`Query` na tabela.

Diagramas: [modos de notificação](../diagrams/notification-modes.md), [cadastro](../diagrams/registration-flow.md), [compra](../diagrams/purchase-flow.md). Visão geral em [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md).

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `global.notifications.processor` (Compose: `NOTIFICATIONS_PROCESSOR`) | `local` | `local`, `lambda` ou `both` |
| `global.notifications.lambdaTarget` | `auto` | para qual fila o bridge envia: `aws`, `local` ou `auto` |
| `global.aws.region` | `us-east-2` | região da AWS real |
| `global.aws.queueUrl` | vazio | fila SQS da AWS (saída `QueueUrl` do stack) |
| `global.aws.notificationsTable` | vazio | tabela lida pelo `notifications-api` |
| `aws.bridge.accessKeyId`, `aws.bridge.secretAccessKey` | vazio | chaves do usuário do bridge |
| `aws.reader.accessKeyId`, `aws.reader.secretAccessKey` | vazio | chaves do usuário leitor |
| `EMAIL_PROVIDER` (função) | `console` | `console` ou `resend` |
| `RESEND_API_KEY`, `RESEND_FROM_ADDRESS` (função) | vazio / `onboarding@resend.dev` | só com `resend` |

No SAM: lote de 10, janela de 5 s, concorrência máxima 2, tempo de visibilidade 90 s, fila de mensagens mortas após 5 recebimentos, `Timeout` de 15 s.

## Verificação

`scripts/smoke.sh` aceita `EXPECT_NOTIFICATIONS=local|lambda|lambda-local|both|both-local`: para cada fonte esperada confere um `Welcome` e um `PurchaseConfirmation` com o `source` certo e legíveis pelo `notifications-api`. Em `both` e `both-local` o resultado é 60 verificações, 0 falhas. `lambda` é a AWS real; `lambda-local` é a pilha local.

Testes: `notifications-function` (37, com DynamoDB Local e ElasticMQ via Testcontainers: `FunctionTests`, `NotificationProcessorTests`, `DynamoStoreTests`, `LocalRunnerTests`) e `sqs-bridge` (`BridgeApiIntegrationTests`, `SqsQueueSenderTests`).

## Decisões

[`notes.md`](../spec/notes.md): 102 (Lambda acionada por SQS, bridge, `notifications-api` só leitura), 104 e 105 (conta AWS e deploy pelo CI), 106 (processar local de novo por configuração e o campo `source`), 114 (lado AWS local), 117 (os três valores de `source`).

## Limites

- Só dois eventos passam pelo bridge; os demais eventos do sistema continuam só no RabbitMQ.
- Em `both` não há deduplicação entre fontes: o mesmo evento vira duas notificações, uma por fonte.
- O bridge envia a **uma** fila por vez (`lambdaTarget`); mudar o alvo não move o que já foi gravado.
- Ao mudar ConfigMap ou Secret com `helm upgrade`, os pods não reiniciam sozinhos: `kubectl rollout restart deploy/sqs-bridge deploy/notifications-api`.
