# Fluxo de compra

Do `POST /api/orders` (entrando pelo Kong, que valida o JWT) até `Paid` ou `Failed`: a leitura síncrona de preço no `catalog-api`, o outbox transacional publicando `OrderPlacedEvent`, a cobrança determinística no `payments-api` e o `PaymentProcessedEvent` fechando o ciclo no `orders-api` e nas notificações. Quem notifica depende de `global.notifications.processor` ([modos de notificação](notification-modes.md)). Contexto: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §5.2.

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
    participant L as notifications-function

    C->>K: POST /api/orders {GameIds} + JWT
    K->>K: valida o JWT (iss, RS256) e aplica o limite de taxa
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
        B->>L: via SQS, na AWS ou no ElasticMQ (entrega pelo menos uma vez)
        L->>L: consulta UserProjection (DynamoDB), put condicional por OrderId
        L->>L: envia confirmação ou aviso de falha e grava no DynamoDB (source = lambda, ou lambda-local no runner local)
    end
```
