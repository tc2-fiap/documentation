# Eventos de todo o sistema

Como a página `/admin/events` compõe a lista de tudo o que já aconteceu a partir de quatro endpoints de admin que listam tudo, diferentes dos usados na trilha por pedido. As linhas de notificação trazem o `source`, e a página filtra por "Processado por" ([modos de notificação](notification-modes.md)). O `catalog-api` não aparece: não tem nenhum desses endpoints. Contexto: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §6.

```mermaid
flowchart TB
    AdminEvents["Admin (frontend) — /admin/events"] --> UE["GET /api/users/admin/events\n(users-api, tabela UserEvent)"]
    AdminEvents --> OAE["GET /api/orders/admin/events\n(orders-api, tabela OrderEvent)"]
    AdminEvents --> PAA["GET /api/payments/admin\n(payments-api, tabela Payment)"]
    AdminEvents --> NAA["GET /api/notifications/admin\n(notifications-api)\ncada item traz source (local, lambda ou lambda-local); filtro Processado por"]
    NAA -.->|"processador local ou both"| PG[("PostgreSQL")]
    NAA -.->|"processador lambda ou both"| DY[("DynamoDB")]
```
