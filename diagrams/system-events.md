# Eventos de todo o sistema — Fase 3 (atual)

> Versão da **Fase 3**. A da Fase 2 está congelada em [`../phase-2/diagrams/system-events.md`](../phase-2/diagrams/system-events.md). O que mudou: as linhas de notificação trazem o **`source`**, e a página ganhou o filtro **"Processado por"** ([`notification-modes.md`](notification-modes.md)).

Como a página `/admin/events` compõe a lista de "tudo o que já aconteceu" a partir de quatro endpoints admin "listar tudo" diferentes dos usados na trilha de auditoria por pedido. `catalog-api` está ausente aqui — não tem nenhum dos quatro endpoints "listar tudo" que essa página usa (consome o `TokenRevokedEvent`, transversal e sem relação com isso).

```mermaid
flowchart TB
    AdminEvents["Admin (frontend) — /admin/events"] --> UE["GET /api/users/admin/events\n(users-api, tabela UserEvent)"]
    AdminEvents --> OAE["GET /api/orders/admin/events\n(orders-api, tabela OrderEvent)"]
    AdminEvents --> PAA["GET /api/payments/admin\n(payments-api, tabela Payment)"]
    AdminEvents --> NAA["GET /api/notifications/admin\n(notifications-api)\ncada item traz source; filtro Processado por"]
    NAA -.->|"processador local ou both"| PG[("PostgreSQL")]
    NAA -.->|"processador lambda ou both"| DY[("DynamoDB")]
```
