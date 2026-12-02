# Evolução da arquitetura: Fase 2 → Fase 3

Este é o desenho da **diferença exata** entre as duas fases. Ele parte da topologia da Fase 2 ([congelada](../phase-2/diagrams/service-topology.md)) e marca o que a Fase 3 trouxe. A topologia completa da Fase 3, sem marcação, está em [`service-topology.md`](service-topology.md).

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
    Notifications -->|"só local ou both"| Postgres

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
    SQS[("SQS (AWS)")]:::novo
    Lambda["notifications-function\n(AWS Lambda)"]:::novo
    Dynamo[("DynamoDB (AWS)")]:::novo
    RabbitMQ -.->|"lambda ou both"| Bridge
    Bridge -.-> SQS
    SQS -.-> Lambda
    Lambda --> Dynamo
    Notifications -.->|"lê, em lambda ou both"| Dynamo
```

## Tabela da diferença

| Item | Fase 2 | Fase 3 | Decisão (`spec/notes.md`) | Onde está no código |
|---|---|---|---|---|
| Ponto de entrada | nginx-ingress, só roteia | **Kong** em modo DB-less: roteia, **valida o JWT** (RS256, chave pública, pelo `iss`), limita a taxa e põe um id de correlação | 99 | `orchestration/templates/kong/` |
| Rotas públicas | o Ingress apenas roteava | sem JWT só login, cadastro, config, webhooks de pagamento, `/` e `/grafana`; todas as outras rotas `/api/*` exigem o token já no Kong (os serviços continuam validando também) | 99 | `templates/kong/secret.yaml` |
| Persistência | PostgreSQL só | PostgreSQL **+ MongoDB** (avaliações do `catalog-api`) | 100 | `catalog-api`, `templates/mongo/` |
| Avaliações de jogos | não existiam | **telas no frontend** (estrelas, comentário, editar, página do jogo), nota derivada no jogo recalculada por **evento assíncrono**, **ordenar e filtrar o catálogo por nota**, etiqueta *comprou* (consulta ao `orders-api` e atualizada por `OrderPaidEvent` quando o jogo é comprado depois), nomes conferidos no `users-api` e **moderação** com critério e motivo | 100, 108, 109 | `catalog-api/`, `diagrams/review-flow.md` |
| Cache | nenhum | **Redis** (`IDistributedCache`) com circuit breaker, em `catalog-api` | 100 | `templates/redis/` |
| Observabilidade | só logs | **Prometheus + Grafana** (opção A): `/metrics` em `users-api` e `catalog-api`, dashboard provisionado | 101 | `templates/monitoring/` |
| Notificações | `notifications-api` consome o evento, envia e grava no Postgres | **escolha por configuração** (`local` \| `lambda` \| `both`); cada notificação traz `source` | 102, 106 | `notifications-api/src/.../Program.cs`, `global.notifications.processor` |
| Serverless | não existia | **AWS Lambda** (`notifications-function`) acionada por **SQS**, gravando no **DynamoDB**; o `sqs-bridge` leva os eventos do RabbitMQ à SQS | 102, 104 | `notifications-function/`, `sqs-bridge/` |
| Deploy da Lambda | n/a | CI redeploya a cada push na `main` | 105 | `notifications-function/.github/workflows/ci.yml` |
| NetworkPolicies | 4 | **12** (inclui Kong, MongoDB, Redis, Prometheus, Grafana e o `catalog-api` falando com `orders-api` e `users-api`) | 99, 108 | `orchestration/templates/network-policy.yaml` |
| Onde roda | só `kind` | qualquer Kubernetes (**k3s verificado**, minikube não testado) ou **Docker Compose**; o `kind` é instável na máquina de desenvolvimento | 103 | `orchestration/compose/`, `values.yaml` |
| Verificação | testes por serviço | + **`scripts/smoke.sh`** de ponta a ponta (42 checagens, 21 do sistema base e 21 das avaliações; mais 2, ou 4 em `both`, com `EXPECT_NOTIFICATIONS`) | 103, 106 | `orchestration/scripts/smoke.sh` |
| Pods | 9 | **14** no padrão (`local`); **15** com `lambda` ou `both` | 102, 106 | `orchestration/Chart.yaml` |

O fluxo de eventos de negócio (pedido → pagamento → pedido pago) e o RBAC **não mudaram**: o que muda é quem recebe o `PaymentProcessedEvent` para notificar. Os desenhos por fluxo estão em [`purchase-flow.md`](purchase-flow.md) e [`registration-flow.md`](registration-flow.md), e a escolha do processador em [`notification-modes.md`](notification-modes.md).
