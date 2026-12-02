> **Instantâneo congelado — Fase 2.** Cópia fiel de `diagrams/registration-flow.md` no commit `e5e98fe` (fim da Fase 2), alterada só por este aviso e pelos links relativos. **Não é atualizada.** O estado atual (Fase 3) está em [`diagrams/registration-flow.md`](../../diagrams/registration-flow.md).

# Fluxo de cadastro

`UserCreatedEvent`, do cadastro até o e-mail de boas-vindas, com o dedupe do `notifications-api` cobrindo uma reentrega. Referenciado em `../architecture/ARCHITECTURE.en-US.md`/`.pt-BR.md` §5.1.

```mermaid
sequenceDiagram
    participant U as users-api
    participant R as RabbitMQ
    participant N as notifications-api

    U->>U: cria User (Postgres)
    U->>R: publica UserCreatedEvent
    R->>N: UserCreatedEvent
    N->>N: upsert de UserProjection
    N->>N: TryClaim da chave de dedupe ("user-created:{UserId}")
    alt primeira entrega
        N->>N: envia e-mail de boas-vindas (console ou Resend)
    else reentrega
        N-->>N: ignora — já enviado
    end
```
