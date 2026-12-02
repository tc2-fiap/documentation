# Evolução da arquitetura: Fase 2 → Fase 3

O desenho parte da topologia da Fase 2 (nginx-ingress na frente de cinco serviços, Postgres e RabbitMQ) e marca o que a Fase 3 trouxe. A topologia completa da Fase 3, sem marcação, está em [`service-topology.md`](service-topology.md).

**Legenda:** 🟩 **verde = novo na Fase 3** · 🟨 **âmbar = existia e mudou** · 🟥 **vermelho tracejado = saiu** · ⬜ cinza = igual nas duas fases.

```mermaid
flowchart LR
    classDef novo fill:#d4f4dd,stroke:#2e7d32,color:#111111
    classDef mudou fill:#fff3cd,stroke:#b58900,color:#111111
    classDef saiu fill:#fde0e0,stroke:#c62828,stroke-dasharray:5 5,color:#111111
    classDef igual fill:#eeeeee,stroke:#888888,color:#111111

    Browser["Navegador"]:::igual
    IngressNginx["nginx-ingress"]:::saiu
    Kong["Kong (API Gateway)\nvalida o JWT na borda"]:::novo
    Browser --> Kong
    Browser -.->|"Fase 2"| IngressNginx
    IngressNginx -.->|"substituído por"| Kong

    Frontend["frontend\n+ avaliações, selo Processado por"]:::mudou
    Users["users-api\n+ /metrics"]:::mudou
    Catalog["catalog-api\n+ MongoDB, Redis, /metrics, avaliações"]:::mudou
    Orders["orders-api"]:::igual
    Payments["payments-api"]:::igual
    Platform["platform-api"]:::igual
    Notifications["notifications-api\nprocessador por configuração + source"]:::mudou

    Kong --> Frontend & Users & Catalog & Orders & Payments & Notifications & Platform

    RabbitMQ(("RabbitMQ")):::igual
    Postgres[("PostgreSQL\n1 schema+role por serviço")]:::igual
    K8sAPI[("Kubernetes API")]:::igual
    Frankfurter[("Frankfurter /\nExchangeRate-API")]:::igual

    Orders -.->|"preço, HTTP síncrono"| Catalog
    Catalog -.-> Frankfurter
    Orders -.-> RabbitMQ
    Payments -.-> RabbitMQ
    Users -.-> RabbitMQ
    RabbitMQ -.-> Orders
    RabbitMQ -.->|"local ou both"| Notifications
    Platform -.-> K8sAPI
    Users --> Postgres
    Catalog --> Postgres
    Orders --> Postgres
    Payments --> Postgres
    Notifications -->|"lê sempre; grava só em local ou both"| Postgres

    Mongo[("MongoDB\navaliações")]:::novo
    Redis[("Redis\ncache")]:::novo
    Catalog --> Mongo
    Catalog -.->|"comprou? / nome do autor"| Orders
    Catalog -.->|"GameReviewsChangedEvent"| RabbitMQ
    Orders -.->|"OrderPaidEvent (etiqueta comprou)"| RabbitMQ
    RabbitMQ -.-> Catalog
    Catalog --> Redis

    Prometheus["Prometheus"]:::novo
    Grafana["Grafana"]:::novo
    Prometheus -.->|"raspa /metrics"| Users
    Prometheus -.->|"raspa /metrics"| Catalog
    Grafana -.-> Prometheus
    Kong --> Grafana

    Bridge["sqs-bridge"]:::novo
    SQS[("SQS\nAWS ou ElasticMQ")]:::novo
    Lambda["notifications-function\nLambda na AWS ou runner local"]:::novo
    Dynamo[("DynamoDB\nAWS ou DynamoDB Local")]:::novo
    RabbitMQ -.->|"lambda ou both"| Bridge
    Bridge -.-> SQS
    SQS -.-> Lambda
    Lambda --> Dynamo
    Notifications -.->|"lê cada DynamoDB configurado"| Dynamo
```

## Tabela da diferença

| Item | Fase 2 | Fase 3 | Onde está |
|---|---|---|---|
| Ponto de entrada | nginx-ingress, só roteia | **Kong** em modo sem banco: roteia, valida o JWT (RS256, chave pública), limita a taxa e põe um id de correlação | `orchestration/templates/kong/` |
| Rotas públicas | o Ingress apenas roteava | sem JWT só login, cadastro, config, webhooks de pagamento, `/` e `/grafana`; as demais rotas `/api/*` exigem o token já no Kong (os serviços também validam) | `templates/kong/secret.yaml` |
| Persistência | PostgreSQL | PostgreSQL **e MongoDB** (avaliações do `catalog-api`) | `catalog-api`, `templates/mongo/` |
| Avaliações | não existiam | estrelas, comentário, nota recalculada por evento, ordenar e filtrar por nota, etiqueta *comprou*, nomes mascarados e moderação com critério e motivo | `catalog-api`, [`review-flow.md`](review-flow.md) |
| Cache | nenhum | **Redis** (`IDistributedCache`) com circuit breaker no `catalog-api` | `templates/redis/` |
| Observabilidade | logs | **Prometheus e Grafana**: `/metrics` em `users-api` e `catalog-api`, dashboard provisionado | `templates/monitoring/` |
| Notificações | `notifications-api` consome o evento, envia e grava no Postgres | **escolha por configuração** (`local`, `lambda` ou `both`); cada notificação traz o `source` (`local`, `lambda` ou `lambda-local`) | [`notification-modes.md`](notification-modes.md) |
| Serverless | não existia | **função** acionada por **SQS**, gravando no **DynamoDB**; o `sqs-bridge` leva os eventos do RabbitMQ à fila. Roda na AWS (Lambda, us-east-2) ou localmente (ElasticMQ, DynamoDB Local e o runner `notifications-function-local`) | `notifications-function/`, `sqs-bridge/` |
| Segredos e sessão | valores de exemplo no repositório, HS256, token no navegador | nenhum segredo no repositório (`scripts/gen-secrets.sh`), RS256, cookie `HttpOnly; SameSite=Strict` com proteção contra CSRF, TLS opcional no Kong | `orchestration/scripts/`, `values.yaml` |
| NetworkPolicies | 5, todas de entrada | 12 de entrada e 2 de saída (mais 2 no modo AWS local) | `orchestration/templates/network-policy.yaml` |
| Testes | unitários | + integração com Postgres, MongoDB, DynamoDB Local e ElasticMQ reais e `scripts/smoke.sh` de ponta a ponta | `scripts/test-all.sh`, `scripts/smoke.sh` |
| Onde roda | só kind | qualquer Kubernetes (k3s verificado) ou Docker Compose | `orchestration/compose/`, `values.yaml` |
| Pods | 9 | 14 no padrão (`local`); 15 com `lambda` ou `both` na AWS real; 18 com a AWS local | `orchestration/Chart.yaml` |

O fluxo de negócio (pedido, pagamento, pedido pago) e o RBAC não mudaram. Muda quem recebe o `PaymentProcessedEvent` para notificar. Os desenhos por fluxo estão em [`purchase-flow.md`](purchase-flow.md) e [`registration-flow.md`](registration-flow.md).
