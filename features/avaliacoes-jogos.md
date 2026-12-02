# Avaliações de jogos

Cada jogador avalia um jogo com uma nota de 1 a 5 e um comentário. A média e a contagem aparecem no jogo, o catálogo ordena e filtra por nota, a avaliação traz a etiqueta *comprou* e o admin pode removê-la com critério e motivo. As avaliações ficam no MongoDB; a nota derivada fica no `Game`, no PostgreSQL.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Avaliações | não existiam | nota, comentário, editar, apagar |
| Armazenamento | só PostgreSQL | MongoDB (`game_reviews`) para as avaliações; PostgreSQL guarda só a média e a contagem do jogo |
| Nota do jogo | não existia | `RatingAverage` e `RatingCount`, recalculados por evento |
| Catálogo | ordem e filtros por título, gênero, plataforma e preço | também `sortBy=rating` e `minRating` |
| Moderação | não existia | remoção pelo admin com critério e motivo, e restauração |

## Como ver funcionando

Na interface: abra um jogo no catálogo, escolha as estrelas, escreva e salve. A sua avaliação abre a lista. Como admin, o botão de remover abre um modal com o critério (`Spam`, `Offensive`, `OffTopic`, `Spoiler`, `Other`) e o motivo. No catálogo, ordene por nota e use o filtro de nota mínima.

Pela linha de comando, contra o k3s (`ADMIN_PASSWORD` é o `admin.password` do `secrets.local.yaml`):

```bash
BASE=http://localhost:30080
TOKEN=$(curl -s -X POST $BASE/api/users/login -H 'Content-Type: application/json' -H 'X-Return-Token: true' \
  -d "{\"email\":\"admin@fiapgames.local\",\"password\":\"$ADMIN_PASSWORD\"}" | jq -r .accessToken)
GAME=$(curl -s "$BASE/api/catalog?pageSize=1" -H "Authorization: Bearer $TOKEN" | jq -r '.items[0].id')

curl -s -X PUT $BASE/api/catalog/$GAME/reviews/mine -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"rating":5,"comment":"Ótimo"}'
curl -s $BASE/api/catalog/$GAME/reviews/summary -H "Authorization: Bearer $TOKEN"   # reviewCount e averageRating
curl -s "$BASE/api/catalog?sortBy=rating&sortDir=desc&minRating=4" -H "Authorization: Bearer $TOKEN"
```

## Como é construído

O fluxo completo, com a ordem das chamadas, está em [`review-flow.md`](../diagrams/review-flow.md). O resumo:

- **Rotas** (`catalog-api/src/FiapGames.Catalog.Api/Endpoints/ReviewEndpoints.cs`), todas sob `/api/catalog/{gameId}/reviews` e todas exigem login:
  `GET /` (lista), `GET /summary`, `GET|PUT|DELETE /mine`, `DELETE /{reviewId}` e `POST /{reviewId}/restore` (admin).
- **Uma avaliação por jogador e jogo.** O `ReviewRepository` cria o índice único `ux_game_user` (jogo, usuário) e salva com um `FindOneAndUpdate` com upsert: `$set` nos campos editáveis e `$setOnInsert` no id e na data de criação. O `PUT /mine` é idempotente e o autor vem do token, nunca do corpo.
- **Validação.** Nota de 1 a 5 e comentário de até 1000 caracteres (`UpsertReviewRequestValidator`).
- **Lista.** A avaliação do próprio leitor abre a página 1, mesmo removida, para o autor ler o motivo. As removidas dos outros só o admin vê. O nome do autor vem do `users-api` (`GET /api/users/names`, nome mascarado como "Ana S."), e na falta dele a tela mostra "Jogador".
- **Etiqueta *comprou*.** Ao salvar, o `catalog-api` pergunta ao `orders-api` (`GET /api/orders/purchased/{gameId}`, com o token do próprio usuário) e grava `true`, `false` ou `null`. Se o `orders-api` não responde, a avaliação é salva com `null`: a checagem nunca bloqueia a escrita. Quando um pedido fica `Paid`, o `orders-api` publica `OrderPaidEvent` e o `OrderPaidConsumer` marca `true` nas avaliações que o comprador já tinha desses jogos.
- **Nota do jogo.** Salvar, apagar, moderar ou restaurar publica `GameReviewsChangedEvent` (só o id do jogo). O `GameReviewsChangedConsumer` recalcula contagem e média a partir do MongoDB, grava no `Game` e invalida o cache. Como relê a fonte, uma entrega repetida ou fora de ordem só reescreve o valor correto. O `RatingReconciliationService` roda uma vez ao subir (5 s depois) e corrige os jogos cuja nota diverge do MongoDB.
- **Moderação.** `DELETE /{reviewId}` exige `reasonCode` de uma lista fechada e `note` obrigatória de até 500 caracteres. A avaliação removida sai da lista pública e da média, mas continua registrada com quem removeu e quando. O autor não consegue editar nem apagar uma avaliação removida (`409`), o que desfaria a moderação.
- **Frontend.** `frontend/src/components/ReviewsSection.tsx` (lista, edição, modal de moderação) dentro de `GamePage.tsx`; ordenação e filtro de nota em `CatalogPage.tsx`.

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `mongo.storage` | `1Gi` | volume do MongoDB |
| `mongo.catalog.database` | `catalog_reviews` | banco das avaliações |
| `mongo.catalog.username` | `catalog_role` | usuário só desse banco (`readWrite`) |
| `mongo.catalog.password` | gerada por `gen-secrets.sh` | senha desse usuário |
| `Mongo__Host`, `Mongo__Port` | `mongo`, `27017` | endereço (variáveis do `catalog-api`, preenchidas pelo chart) |

O resumo de avaliações fica em cache por 5 minutos e o cache é invalidado a cada mudança (veja [`cache-redis.md`](cache-redis.md)).

## Verificação

- `scripts/smoke.sh`, seção *Reviews (MongoDB)*: salvar (`200`), nota 9 recusada (`400`), resumo com contagem e média, ordenar por nota, `minRating=1` e `minRating=6`, jogador não modera (`403`), admin sem motivo (`400`), remoção, autor vê a sua removida e não edita nem apaga (`409`), restauração e a etiqueta que muda de *não comprou* para *comprou* depois do pagamento. O script inteiro dá 52/52 no k3s.
- Testes do `catalog-api`: `ReviewServiceTests`, `ReviewRepositoryIntegrationTests` (MongoDB real, índice único e upsert), `GameReviewsChangedConsumerTests`, `OrderPaidConsumerTests` e os dois validadores.

## Decisões

[`notes.md`](../spec/notes.md) 100 (MongoDB e Redis no `catalog-api`), 108 (avaliações no frontend, média assíncrona, etiqueta e moderação) e 109 (a etiqueta segue a compra e a lista é a única leitura do web app).

## Limites

- A avaliação fica fora do outbox do EF: se o evento de recálculo não for publicado, a nota se corrige na próxima mudança do jogo ou ao reiniciar o `catalog-api`.
- A média é eventualmente consistente: aparece no jogo depois do consumo do evento.
- Um MongoDB, sem réplica.
- Listar avaliações exige login.
