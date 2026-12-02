# Fluxo de compra — Fase 3 (atual)

> Versão da **Fase 3**. A da Fase 2, em que só o `notifications-api` tratava o `PaymentProcessedEvent`, está congelada em [`../phase-2/diagrams/purchase-flow.md`](../phase-2/diagrams/purchase-flow.md). A diferença entre as duas está em [`evolution-phase-2-to-3.md`](evolution-phase-2-to-3.md). A parte de pedido e pagamento **não mudou** da Fase 2 para a Fase 3.

Do `POST /api/orders` (agora entrando pelo Kong, que valida o JWT) até `Paid`/`Failed`: a leitura síncrona de preço no `catalog-api`, o outbox transacional publicando `OrderPlacedEvent`, a cobrança determinística no `payments-api`, e o `PaymentProcessedEvent` fechando o ciclo em `orders-api` e nas notificações, que **dependem de `global.notifications.processor`** ([`notification-modes.md`](notification-modes.md)). Referenciado em `../architecture/ARCHITECTURE.pt-BR.md` §5.2.

```mermaid
sequenceDiagram
    participant C as Navegador
    participant K as Kong
    participant O as orders-api
    participant Cat as catalog-api
    participant R as RabbitMQ
    participant P as payments-api
    participant N as notifications-api
    participant B as sqs-bridge
    participant L as notifications-function (Lambda)

    C->>K: POST /api/orders {GameIds} + JWT
    K->>K: valida o JWT (iss, HS256) e aplica o limite de taxa
    K->>O: POST /api/orders
    O->>Cat: GET /api/catalog/{id}  (síncrono, uma vez por jogo pedido)
    Cat-->>O: preço
    O->>O: cria Order (Pending) com um OrderItem por jogo, adiciona OrderEvent
    O->>R: publica OrderPlacedEvent {GameIds, TotalPrice} (mesma transação — outbox)
    R->>P: OrderPlacedEvent
    P->>P: verifica se já existe Payment para o OrderId (idempotente)
    P->>P: IPaymentGateway.ChargeAsync (regra de preço determinística)
    P->>P: persiste Payment (payload de request/response)
    P->>R: publica PaymentProcessedEvent
    R->>O: PaymentProcessedEvent
    O->>O: MarkPaid/MarkFailed (unidirecional, no-op se já resolvido)
    O->>O: adiciona OrderEvent

    alt processador local (padrão) ou both
        R->>N: PaymentProcessedEvent
        N->>N: consulta UserProjection (Postgres), TryClaim por OrderId
        N->>N: envia confirmação ou aviso de falha e grava (source = local)
    end

    alt processador lambda ou both
        R->>B: PaymentProcessedEvent
        B->>L: via SQS (entrega pelo menos uma vez)
        L->>L: consulta UserProjection (DynamoDB), put condicional por OrderId
        L->>L: envia confirmação ou aviso de falha e grava no DynamoDB (source = lambda)
    end
```
