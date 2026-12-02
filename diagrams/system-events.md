# Eventos do sistema e notificações

A página `/admin/events` tem duas abas. **Eventos gerais** junta o que três serviços registram, a partir de endpoints de admin que listam tudo (diferentes dos usados na trilha por pedido). **Notificações** tem uma sub-aba por fonte (Processamento local, Lambda local e AWS Lambda); cada uma lista só a própria fonte e, quando ela não pode ser lida, explica o motivo e o que verificar. O `catalog-api` não aparece: não tem nenhum desses endpoints. Contexto: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) §6.

Aba e sub-aba ficam na URL: `/admin/events?tab=notifications&source=local|lambda-local|lambda`.

```mermaid
flowchart TB
    AdminEvents["Admin (frontend) — /admin/events"] --> General["Aba Eventos gerais"]
    AdminEvents --> Notif["Aba Notificações"]

    General --> UE["GET /api/users/admin/events\n(users-api, tabela UserEvent)"]
    General --> OAE["GET /api/orders/admin/events\n(orders-api, tabela OrderEvent)"]
    General --> PAA["GET /api/payments/admin\n(payments-api, tabela Payment)"]

    Notif --> SRC["GET /api/notifications/admin/sources\nestado de cada fonte"]
    Notif --> NAA["GET /api/notifications/admin?source=…\n(notifications-api)"]
    NAA -->|"source=local"| PG[("PostgreSQL")]
    NAA -->|"source=lambda-local"| DL[("DynamoDB Local")]
    NAA -->|"source=lambda"| DY[("DynamoDB na AWS")]
```

## Sub-abas de notificações

| Sub-aba | `source` | Origem exibida | Onde lê |
|---|---|---|---|
| Processamento local | `local` | `notifications-api` | PostgreSQL (schema `notifications`) |
| Lambda local | `lambda-local` | `notifications-function` | DynamoDB Local |
| AWS Lambda | `lambda` | `notifications-function` | DynamoDB na AWS |

A **leitura é independente de quem processa**: cada fonte configurada pode ser listada, mesmo que o modo atual não grave mais nada nela (a aba mostra o histórico e avisa). O Helm define só por onde passam as novas notificações (`global.notifications.processor` e `global.notifications.lambdaTarget`). Ver [modos de notificação](notification-modes.md).

## Estado de cada fonte

`GET /api/notifications/admin/sources` devolve, por fonte, `state` (`available`, `disabled` ou `unreachable`), `reason`, `detail` e `processing` (se ela recebe novas notificações no modo atual). Cada fonte é sondada com uma leitura de um item e timeout de 3 s.

| `reason` | Significa | A tela sugere |
|---|---|---|
| `not-configured` | a instalação não tem as configurações da fonte | o valor do Helm ou o alvo do Compose que a liga |
| `unreachable` | sem resposta | pods `postgres`, `dynamodb-local`, `elasticmq`, `notifications-function-local`; rede de saída e região da AWS |
| `access-denied` | credenciais recusadas | `aws.reader.*` e a permissão `dynamodb:Query`; secret `postgres-credentials`; reiniciar o `notifications-api` |
| `table-missing` | a tabela ou o schema não existe | o runner cria a tabela ao subir; deploy do stack na AWS; migrações do Postgres |
| `error` | outro erro | logs do `notifications-api` |

`GET /api/notifications/admin?source=` responde 409 quando a fonte não está configurada e 503 quando não pode ser lida (ambos com `reason` e `detail`), e 400 para um `source` inválido. Sem `source`, a rota devolve a união das fontes configuradas, pulando a que estiver fora do ar; é a que o detalhe do pedido usa.
