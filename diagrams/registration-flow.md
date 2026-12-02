# Fluxo de cadastro — Fase 3 (atual)

> Versão da **Fase 3**. A da Fase 2, em que só o `notifications-api` tratava o evento e não havia escolha nem `source`, está congelada em [`../phase-2/diagrams/registration-flow.md`](../phase-2/diagrams/registration-flow.md). A diferença entre as duas está em [`evolution-phase-2-to-3.md`](evolution-phase-2-to-3.md).

`UserCreatedEvent`, do cadastro até o e-mail de boas-vindas, com a deduplicação cobrindo uma reentrega. **Quem trata o evento depende de `global.notifications.processor`** ([`notification-modes.md`](notification-modes.md)): o `notifications-api` (`local`, o padrão), a AWS Lambda (`lambda`) ou os dois (`both`, cada um com a sua notificação). Referenciado em `../architecture/ARCHITECTURE.pt-BR.md` §5.1.

```mermaid
sequenceDiagram
    participant U as users-api
    participant R as RabbitMQ
    participant N as notifications-api
    participant B as sqs-bridge
    participant Q as SQS
    participant L as notifications-function (Lambda)
    participant D as DynamoDB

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
        Q->>L: aciona a função (entrega pelo menos uma vez)
        L->>D: upsert de UserProjection
        L->>D: put condicional da chave de dedupe ("user-created:{UserId}")
        alt primeira entrega
            L->>L: envia e-mail de boas-vindas (console ou Resend)
            L->>D: grava a notificação (source = lambda)
        else reentrega
            L-->>L: ignora — já enviado
        end
    end
```
