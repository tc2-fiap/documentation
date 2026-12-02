# Fluxo de avaliações — Fase 3

> Esta funcionalidade é **da Fase 3**: na Fase 2 o catálogo não tinha avaliações (`../phase-2/diagrams/` não tem equivalente). A diferença para a Fase 2 está em [`evolution-phase-2-to-3.md`](evolution-phase-2-to-3.md). Decisão em `spec/notes.md` 108.

Como uma avaliação é salva e como a nota do jogo é atualizada depois. **Salvar é síncrono**; o recálculo da média é um **evento assíncrono** que o próprio `catalog-api` consome. Duas consultas a outros serviços acontecem com o token do próprio usuário e **falham abertas**: se não responderem, a avaliação é salva sem etiqueta e o autor aparece como "Jogador". Referenciado em `../architecture/ARCHITECTURE.pt-BR.md` §5.5.

```mermaid
sequenceDiagram
    participant C as Navegador
    participant K as Kong
    participant Cat as catalog-api
    participant O as orders-api
    participant M as MongoDB
    participant R as RabbitMQ
    participant P as PostgreSQL (catalog)

    C->>K: PUT /api/catalog/{jogo}/reviews/mine {nota, comentário} + JWT
    K->>Cat: valida o JWT e encaminha
    Cat->>Cat: a avaliação existente foi removida pela moderação? então 409
    Cat->>O: GET /api/orders/purchased/{jogo} (token do usuário, 2 s)
    alt orders-api responde
        O-->>Cat: { purchased: true | false }
    else não responde
        Cat->>Cat: etiqueta "desconhecido" (a avaliação é salva do mesmo jeito)
    end
    Cat->>M: upsert atômico (um documento por jogo e usuário)
    Cat->>R: publica GameReviewsChangedEvent { GameId }
    Cat-->>C: 200 com a avaliação (aparece na hora, vinda do PUT)

    Note over R,P: depois, de forma assíncrona
    R->>Cat: GameReviewsChangedEvent (fila catalog-api-reviews-changed)
    Cat->>M: recalcula média e contagem das avaliações visíveis
    Cat->>P: grava RatingAverage e RatingCount no jogo
    Cat->>Cat: derruba o cache do jogo e das listas
```

## Listagem e moderação

```mermaid
sequenceDiagram
    participant C as Navegador
    participant Cat as catalog-api
    participant U as users-api
    participant M as MongoDB
    participant R as RabbitMQ

    C->>Cat: GET /api/catalog/{jogo}/reviews
    Cat->>M: a avaliação do próprio usuário primeiro (mesmo removida) e as demais visíveis (um admin também recebe as removidas)
    Cat->>U: GET /api/users/names?ids=... (token do usuário, 2 s, cache de 10 min)
    U-->>Cat: [{ id, displayName: "Ana S." }] (nunca e-mail)
    Cat-->>C: avaliações com o nome, a etiqueta comprou/não comprou e o status

    Note over C,R: moderação (só admin)
    C->>Cat: DELETE /api/catalog/{jogo}/reviews/{id} {critério, motivo}
    Cat->>Cat: critério da lista (Spam, Offensive, OffTopic, Spoiler, Other) e motivo obrigatório, senão 400
    Cat->>M: Status = Removed, com quem, quando e por quê
    Cat->>R: publica GameReviewsChangedEvent (a média deixa de contá-la)
    Note over C,Cat: o autor vê o critério e o motivo e não pode editar nem apagar, e o admin pode restaurar
```

## A etiqueta *comprou* acompanha a compra

```mermaid
sequenceDiagram
    participant C as Navegador
    participant O as orders-api
    participant R as RabbitMQ
    participant Cat as catalog-api
    participant M as MongoDB

    Note over C,M: antes: o usuário avaliou um jogo que ainda não comprou (etiqueta "não comprou")
    C->>O: compra o jogo
    O->>O: PaymentProcessedEvent aprovado: o pedido vira Paid (só se de fato mudou de estado)
    O->>R: publica OrderPaidEvent { OrderId, UserId, GameIds } (pelo outbox, junto com a mudança)
    R->>Cat: OrderPaidEvent (fila catalog-api-order-paid)
    Cat->>M: Purchased = true na avaliação desse usuário desse jogo, se existir e ainda não for true
    Note over Cat,M: só a etiqueta muda: a nota do jogo não depende dela, então nada é recalculado
```
