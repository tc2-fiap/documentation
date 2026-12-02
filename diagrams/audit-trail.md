# Trilha de auditoria por pedido

Como a tela de admin compõe o histórico completo de um pedido a partir de quatro endpoints exclusivos de admin, cada serviço devolvendo só o próprio dado, nunca uma junção entre schemas. Cada notificação traz o `source` (`local`, `lambda` ou `lambda-local`) e a `origin` (`notifications-api` ou `notifications-function`). Esta rota junta todas as fontes configuradas e pula a que estiver fora do ar ([modos de notificação](notification-modes.md)). Contexto: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §6.

```mermaid
flowchart TB
    Admin["Admin (frontend)"] --> OA["GET /api/orders/admin\n(pedidos de todos os usuários)"]
    Admin --> OE["GET /api/orders/{id}/events\n(orders-api)"]
    Admin --> PA["GET /api/payments/{orderId}\n(payments-api)"]
    Admin --> NA["GET /api/notifications?orderId=\n(notifications-api)\ncada item traz source e origin"]
    NA -.->|"fonte local"| PG[("PostgreSQL")]
    NA -.->|"fontes lambda e lambda-local, se configuradas"| DY[("DynamoDB na AWS\nou DynamoDB Local")]
```
