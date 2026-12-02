# Quem processa as notificações — `local`, `lambda` ou `both`

Uma única configuração, `global.notifications.processor` no chart (a variável `Notifications__Processor` do `notifications-api`), decide **quem trata** as notificações de boas-vindas e de compra. Cada notificação guarda um **`source`** (`local` ou `lambda`) dizendo quem a tratou, e as telas de admin mostram isso como um selo e um filtro. Decisão em `spec/notes.md` 102 (a Lambda) e 106 (a escolha por configuração).

**Na Fase 2** só existia o caminho `local`, sem escolha e sem `source`: veja [`../phase-2/diagrams/registration-flow.md`](../phase-2/diagrams/registration-flow.md).

```mermaid
flowchart TB
    Users["users-api"] -.->|"UserCreatedEvent"| RabbitMQ(("RabbitMQ"))
    Payments["payments-api"] -.->|"PaymentProcessedEvent"| RabbitMQ

    subgraph LOCAL["processador = local (padrão)  ·  14 pods"]
        direction TB
        N1["notifications-api\nconsome, envia (console) e grava"] --> PG[("PostgreSQL\nschema notifications")]
    end

    subgraph LAMBDA["processador = lambda  ·  15 pods"]
        direction TB
        B["sqs-bridge"] --> Q[("SQS")] --> L["notifications-function\n(AWS Lambda)"] --> D[("DynamoDB")]
        N2["notifications-api\nsó lê"] -.-> D
    end

    RabbitMQ -.->|"local e both"| N1
    RabbitMQ -.->|"lambda e both"| B

    PG -->|"source = local"| List["Listagem do admin\n(selo + filtro Processado por)"]
    D -->|"source = lambda"| List
```

| Valor | Quem processa | Onde guarda | `source` | Pods | Precisa de AWS |
|---|---|---|---|---|---|
| `local` (padrão) | `notifications-api` | PostgreSQL (schema `notifications`) | `local` | 14 | não |
| `lambda` | AWS Lambda (via `sqs-bridge` e SQS) | DynamoDB | `lambda` | 15 | sim |
| `both` | os dois, cada evento é tratado duas vezes | os dois | uma de cada | 15 | sim |

Em `both` não há deduplicação entre as origens: o mesmo evento aparece como duas notificações, uma com cada `source`. A listagem junta as duas fontes, da mais nova para a mais antiga.
