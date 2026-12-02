# Topologia dos serviços

Como uma requisição do navegador chega a cada serviço pelo **Kong** (o API Gateway, que valida o JWT) e como os serviços se conectam: leitura síncrona de preço, eventos pelo RabbitMQ, um schema do Postgres por serviço, MongoDB e Redis para o que não é transacional, e o caminho das notificações serverless. Contexto: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §1.

As setas de entrada para os dados e entre os serviços são, literalmente, a lista de permissões das `NetworkPolicy` de `orchestration/templates/network-policy.yaml`: uma conexão que não está desenhada aqui é bloqueada.

```mermaid
flowchart LR
    Browser["Navegador"] -->|"uma única URL base"| Kong["Kong (API Gateway)\nvalida o JWT, limita a taxa"]

    Kong -->|"/"| Frontend["frontend"]
    Kong -->|"/api/users (login, register: públicos)"| Users["users-api"]
    Kong -->|"/api/catalog, /api/quotations"| Catalog["catalog-api"]
    Kong -->|"/api/orders, /api/library"| Orders["orders-api"]
    Kong -->|"/api/payments (webhooks: público)"| Payments["payments-api"]
    Kong -->|"/api/notifications"| Notifications["notifications-api"]
    Kong -->|"/api/platform"| Platform["platform-api"]
    Kong -->|"/grafana"| Grafana["Grafana"]

    Orders -.->|"consulta de preço, HTTP síncrono"| Catalog
    Catalog -.->|"avaliações: comprou o jogo? (HTTP, token do usuário)"| Orders
    Catalog -.->|"avaliações: nome do autor (HTTP, token do usuário)"| Users
    Catalog -.->|"cotação USD/BRL, cacheada"| Frankfurter[("Frankfurter /\nExchangeRate-API")]
    Catalog --> Mongo[("MongoDB\n(avaliações)")]
    Catalog --> Redis[("Redis\n(cache)")]

    Orders -.->|"OrderPlacedEvent"| RabbitMQ(("RabbitMQ"))
    Payments -.->|"PaymentProcessedEvent"| RabbitMQ
    Users -.->|"UserCreatedEvent"| RabbitMQ
    RabbitMQ -.-> Orders
    RabbitMQ -.->|"processador local ou both"| Notifications
    RabbitMQ -.->|"TokenRevokedEvent (logout, transversal)"| Users & Catalog & Orders & Payments & Notifications & Platform
    Catalog -.->|"GameReviewsChangedEvent (publica e consome: recalcula a nota)"| RabbitMQ
    Orders -.->|"OrderPaidEvent"| RabbitMQ
    RabbitMQ -.->|"OrderPaidEvent (só vira a etiqueta comprou)"| Catalog
    Platform -.->|"lista pods (RBAC)"| K8sAPI[("Kubernetes API")]

    Users --> Postgres[("PostgreSQL\n(1 instância, 1 schema+role por serviço)")]
    Catalog --> Postgres
    Orders --> Postgres
    Payments --> Postgres
    Notifications -->|"lê sempre (fonte local); grava só no processador local ou both"| Postgres

    RabbitMQ -.->|"processador lambda ou both"| Bridge["sqs-bridge\nenvia ao alvo (lambdaTarget)"]
    Bridge -.->|"alvo aws"| SQSAws[("SQS na AWS")]
    Bridge -.->|"alvo local"| SQSLocal[("ElasticMQ")]
    SQSAws -.-> LambdaAws["notifications-function\n(AWS Lambda)"]
    SQSLocal -.-> Runner["notifications-function-local\n(runner)"]
    LambdaAws --> DynamoAws[("DynamoDB na AWS")]
    Runner --> DynamoLocal[("DynamoDB Local\n(em volume)")]
    Notifications -.->|"lê, se configurado (fonte lambda)"| DynamoAws
    Notifications -.->|"lê, se configurado (fonte lambda-local)"| DynamoLocal

    Prometheus["Prometheus"] -.->|"raspa /metrics"| Users
    Prometheus -.->|"raspa /metrics"| Catalog
    Grafana -.-> Prometheus
```

As avaliações do catálogo (nota recalculada por evento, etiqueta de compra, nomes dos autores) estão em [`review-flow.md`](review-flow.md). O desenho mostra todos os caminhos ao mesmo tempo; quais existem em um cluster depende de `global.notifications.processor`, de `global.notifications.lambdaTarget` e de `global.aws.local.enabled` ([modos de notificação](notification-modes.md)). Sem a parte serverless o sistema tem 14 pods; com a AWS real, 15; com a AWS local, 18 (o ElasticMQ, o DynamoDB Local e o runner sobem sempre que `global.aws.local.enabled=true`; o `sqs-bridge`, só quando o processador é `lambda` ou `both`).
