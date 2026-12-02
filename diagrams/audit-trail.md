# Trilha de auditoria por pedido — Fase 3 (atual)

> Versão da **Fase 3**. A da Fase 2 está congelada em [`../phase-2/diagrams/audit-trail.md`](../phase-2/diagrams/audit-trail.md). O que mudou: a notificação passa a trazer o **`source`**, e o `notifications-api` lê a notificação do Postgres, do DynamoDB ou das duas fontes juntas, conforme o `global.notifications.processor` ([`notification-modes.md`](notification-modes.md)).

Como a tela de admin compõe o histórico completo de um pedido a partir de quatro endpoints admin-only independentes — cada serviço devolvendo só o próprio dado, nunca uma junção entre schemas. Referenciado em `../architecture/ARCHITECTURE.pt-BR.md` §6.

```mermaid
flowchart TB
    Admin["Admin (frontend)"] --> OA["GET /api/orders/admin\n(pedidos de todos os usuários)"]
    Admin --> OE["GET /api/orders/{id}/events\n(orders-api)"]
    Admin --> PA["GET /api/payments/{orderId}\n(payments-api)"]
    Admin --> NA["GET /api/notifications?orderId=\n(notifications-api)\ncada item traz source: local ou lambda"]
    NA -.->|"processador local ou both"| PG[("PostgreSQL")]
    NA -.->|"processador lambda ou both"| DY[("DynamoDB")]
```
