# Topologia dos serviços — Fase 3 (atual)

> Esta é a topologia **da Fase 3**. A da Fase 2 (nginx-ingress, nove pods) está congelada em [`../phase-2/diagrams/service-topology.md`](../phase-2/diagrams/service-topology.md), e [`evolution-phase-2-to-3.md`](evolution-phase-2-to-3.md) mostra a diferença entre as duas num único desenho.

Como uma requisição do navegador chega a cada serviço através do **Kong** (o API Gateway, que valida o JWT), e como os serviços se conectam entre si: leitura síncrona de preço, eventos via RabbitMQ, cada serviço transacional com seu próprio schema no Postgres, e os dados que não são transacionais (avaliações, cache) em MongoDB e Redis. Referenciado em `../architecture/ARCHITECTURE.pt-BR.md` §1.

Estas setas são também, literalmente, a lista de permissões das **12 `NetworkPolicy`** de `orchestration/templates/network-policy.yaml`, aplicadas pelo Calico no `kind` e verificadas no k3s com um teste de controle negativo: uma conexão que não está desenhada aqui é bloqueada.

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
    Notifications -->|"só no processador local ou both"| Postgres

    RabbitMQ -.->|"processador lambda ou both"| Bridge["sqs-bridge"]
    Bridge -.-> SQS[("SQS (AWS)")]
    SQS -.-> Lambda["notifications-function\n(AWS Lambda)"]
    Lambda --> Dynamo[("DynamoDB (AWS)")]
    Notifications -.->|"leitura, só em lambda ou both"| Dynamo

    Prometheus["Prometheus"] -.->|"raspa /metrics"| Users
    Prometheus -.->|"raspa /metrics"| Catalog
    Grafana -.-> Prometheus
```

As avaliações do catálogo (a nota recalculada por evento, a etiqueta de compra e os nomes dos autores) estão detalhadas em [`review-flow.md`](review-flow.md). O desenho mostra **todos** os caminhos ao mesmo tempo; quais deles existem em um dado cluster depende de uma única configuração, `global.notifications.processor`: veja [`notification-modes.md`](notification-modes.md). Sem a parte AWS (`sqs-bridge`, SQS, Lambda, DynamoDB), o sistema sobe com **14 pods**; com ela, **15**.
