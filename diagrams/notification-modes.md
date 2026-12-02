# Quem processa as notificações

Uma configuração decide quem trata as notificações de boas-vindas e de compra: `global.notifications.processor` no Helm (variável `Notifications__Processor` no `notifications-api`) e `NOTIFICATIONS_PROCESSOR` no Compose. Cada notificação guarda um `source` com quem a tratou (`local`, `lambda` ou `lambda-local`), e as telas de admin o mostram como selo e filtro.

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

    PG -->|"source = local"| List["Listagem do admin\n(selo + filtro Processado por)"]
    D -->|"source = lambda (AWS)\nsource = lambda-local (runner local)"| List
```

## Valores

| Valor | Quem processa | Onde guarda | `source` |
|---|---|---|---|
| `local` (padrão) | `notifications-api` | PostgreSQL (schema `notifications`) | `local` |
| `lambda` | `notifications-function`, via `sqs-bridge` e SQS | DynamoDB | `lambda` (AWS real) ou `lambda-local` (AWS local) |
| `both` | os dois; cada evento é tratado duas vezes | os dois | `local` e `lambda` (ou `lambda-local`) |

O admin mostra o selo como **Local (cluster)**, **AWS Lambda** ou **Lambda local**. Em `both` não há deduplicação entre as origens: o mesmo evento aparece como duas notificações, uma com cada `source`. A listagem junta as duas fontes, da mais nova para a mais antiga.

## Onde a função roda no modo `lambda`

| Opção | Como ligar | Componentes |
|---|---|---|
| AWS local | Helm: `--set global.notifications.processor=lambda --set global.aws.local.enabled=true`<br>Compose: `make local-aws` | `sqs-bridge`, ElasticMQ, DynamoDB Local e `notifications-function-local` (grava `source = lambda-local`) |
| AWS real (us-east-2) | Helm: `global.aws.queueUrl`, `global.aws.notificationsTable`, `global.aws.region`, `aws.bridge.*`, `aws.reader.*`<br>Compose: `docker compose --profile aws up` com as variáveis do `.env` | `sqs-bridge` no cluster; SQS, Lambda e DynamoDB na AWS (grava `source = lambda`) |

O runner cria a fila `fiap-notifications`, a fila de mensagens mortas `fiap-notifications-dlq` e as tabelas `fiap-notifications` e `fiap-user-projections` quando sobe. Uma mensagem que a função não consegue tratar volta à fila depois do tempo de visibilidade e, no quinto recebimento, vai para a fila de mensagens mortas. As variáveis do runner estão em [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §8.
