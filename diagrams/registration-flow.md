# Fluxo de cadastro

`UserCreatedEvent`, do cadastro até o e-mail de boas-vindas, com a deduplicação cobrindo uma reentrega. Quem trata o evento depende de `global.notifications.processor` ([modos de notificação](notification-modes.md)): o `notifications-api` (`local`, o padrão), a função serverless (`lambda`) ou os dois (`both`, cada um com a sua notificação). Na função, a fila e o DynamoDB podem ser os da AWS ou os locais (ElasticMQ e DynamoDB Local). Contexto: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §5.1.

```mermaid
sequenceDiagram
    participant U as users-api
    participant R as RabbitMQ
    participant N as notifications-api
    participant B as sqs-bridge
    participant Q as SQS (AWS ou ElasticMQ)
    participant L as notifications-function
    participant D as DynamoDB (AWS ou local)

    U->>U: cria User (Postgres)
    U->>R: publica UserCreatedEvent

    alt processador local (padrão) ou both
        R->>N: UserCreatedEvent
        N->>N: upsert de UserProjection (Postgres)
        N->>N: TryClaim da chave de dedupe ("user-created:{UserId}")
        alt primeira entrega
            N->>N: envia e-mail de boas-vindas (console ou Resend)
            N->>N: grava a notificação (source = local)
        else reentrega
            N-->>N: ignora — já enviado
        end
    end

    alt processador lambda ou both
        R->>B: UserCreatedEvent
        B->>Q: SendMessage
        Q->>L: entrega a mensagem (pelo menos uma vez): gatilho da Lambda ou runner local
        L->>D: upsert de UserProjection
        L->>D: put condicional da chave de dedupe ("user-created:{UserId}")
        alt primeira entrega
            L->>L: envia e-mail de boas-vindas (console ou Resend)
            L->>D: grava a notificação (source = lambda, ou lambda-local no runner local)
        else reentrega
            L-->>L: ignora — já enviado
        end
    end
```
