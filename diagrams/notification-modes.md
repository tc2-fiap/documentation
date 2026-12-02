# Quem processa as notificações

O Helm define por onde passam as notificações de boas-vindas e de compra: `global.notifications.processor` (variável `Notifications__Processor` no `notifications-api`; `NOTIFICATIONS_PROCESSOR` no Compose) escolhe quem processa, e `global.notifications.lambdaTarget` (`aws`, `local` ou `auto`) escolhe qual Lambda recebe quando o processador é `lambda` ou `both`. Cada notificação guarda um `source` com quem a tratou (`local`, `lambda` ou `lambda-local`) e uma `origin` (`notifications-api` para `local`, `notifications-function` para as duas Lambdas), e a tela de admin lista cada fonte na sua aba.

No modo `lambda` a fila e o DynamoDB podem ser os da AWS ou os locais. No caminho local, um runner (`notifications-function-local`) faz o papel do gatilho da Lambda: lê a fila ElasticMQ e entrega as mensagens à mesma `Function`.

```mermaid
flowchart TB
    Users["users-api"] -.->|"UserCreatedEvent"| RabbitMQ(("RabbitMQ"))
    Payments["payments-api"] -.->|"PaymentProcessedEvent"| RabbitMQ

    subgraph LOCAL["processador = local (padrão)"]
        direction TB
        N1["notifications-api\nconsome, envia (console) e grava"] --> PG[("PostgreSQL\nschema notifications")]
    end

    subgraph LAMBDA["processador = lambda"]
        direction TB
        B["sqs-bridge"] --> Q[("SQS\nAWS ou ElasticMQ")]
        Q --> L["notifications-function\nLambda na AWS\nou runner local"]
        L --> D[("DynamoDB\nAWS ou DynamoDB Local")]
        Q -.->|"5 recebimentos sem sucesso"| DLQ[("fila de mensagens mortas")]
        N2["notifications-api\nsó lê"] -.-> D
    end

    RabbitMQ -.->|"local e both"| N1
    RabbitMQ -.->|"lambda e both"| B

    PG -->|"source = local"| List["Admin: uma aba por fonte"]
    D -->|"source = lambda (AWS)\nsource = lambda-local (runner local)"| List
```

## Valores

| Valor | Quem processa | Onde guarda | `source` |
|---|---|---|---|
| `local` (padrão) | `notifications-api` | PostgreSQL (schema `notifications`) | `local` |
| `lambda` | `notifications-function`, via `sqs-bridge` e SQS | DynamoDB | `lambda` (AWS real) ou `lambda-local` (AWS local) |
| `both` | os dois; cada evento é tratado duas vezes | os dois | `local` e `lambda` (ou `lambda-local`) |

O admin mostra o selo como **Local (cluster)**, **AWS Lambda** ou **Lambda local**. Em `both` não há deduplicação entre as fontes: o mesmo evento vira duas notificações, uma em cada aba.

## Onde a função roda no modo `lambda`

| Opção | Como ligar | Componentes |
|---|---|---|
| AWS local | Helm: `--set global.notifications.processor=lambda --set global.aws.local.enabled=true` (alvo `local`)<br>Compose: `make local-aws` | `sqs-bridge`, ElasticMQ, DynamoDB Local e `notifications-function-local` (grava `source = lambda-local`) |
| AWS real (us-east-2) | Helm: `global.aws.queueUrl`, `global.aws.notificationsTable`, `global.aws.region`, `aws.bridge.*`, `aws.reader.*`<br>Compose: `docker compose --profile aws up` com as variáveis do `.env` | `sqs-bridge` no cluster; SQS, Lambda e DynamoDB na AWS (grava `source = lambda`) |

O DynamoDB Local grava em disco (volume `dynamodb-local-data`), por isso o histórico da aba *Lambda local* sobrevive a reiniciar o pod; o runner só cria as tabelas que faltam. O runner cria a fila `fiap-notifications`, a fila de mensagens mortas `fiap-notifications-dlq` e as tabelas `fiap-notifications` e `fiap-user-projections` quando sobe. Uma mensagem que a função não consegue tratar volta à fila depois do tempo de visibilidade e, no quinto recebimento, vai para a fila de mensagens mortas. As variáveis do runner estão em [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §8.

## Processar e listar são coisas separadas

O processador e o alvo da Lambda decidem onde as **novas** notificações são gravadas. O que a tela consegue **listar** depende só do que está configurado:

| Fonte | Fica legível quando |
|---|---|
| `local` | o `notifications-api` tem o Postgres configurado (sempre no chart) |
| `lambda-local` | `global.aws.local.enabled=true` (sobe ElasticMQ, DynamoDB Local e o runner, qualquer que seja o processador) |
| `lambda` | `global.aws.notificationsTable` e `aws.reader.*` estão definidos |

As duas pilhas, local e AWS, podem existir juntas: o alvo (`lambdaTarget`) diz para qual delas o `sqs-bridge` envia, e cada uma tem a sua aba. `auto` escolhe `local` quando `global.aws.local.enabled=true` e não há `global.aws.queueUrl`; caso contrário, `aws`. `lambdaTarget=local` exige `global.aws.local.enabled=true`. Uma fonte que não recebe novas notificações no modo atual continua listável e a aba avisa que mostra só o histórico. O DynamoDB Local guarda os dados em memória: reiniciar o pod esvazia a aba **Lambda local**.

O estado de cada fonte e os motivos de indisponibilidade estão em [eventos do sistema](system-events.md).
