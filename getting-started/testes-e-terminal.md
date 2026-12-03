# Pelo terminal e testes automatizados

```bash
BASE=http://localhost        # no k3s: BASE=http://localhost:30080
```

Os comandos abaixo repetem o fluxo direto pela API. Servem para ver o que cada tela dispara e para o que a interface não mostra, como a trilha de auditoria completa.

## Contas e login

`POST /api/users/register` sempre cria um `Player`. A única forma de ter um `Admin` é promover alguém com `PUT /api/users/{id}/role`, por isso o `users-api` semeia um Admin e um Player na primeira subida:

| Conta | E-mail | Senha | Papel |
|---|---|---|---|
| Admin | `admin@fiapgames.local` | `$ADMIN_PASSWORD` | `Admin` |
| Player | `player@fiapgames.local` | `$PLAYER_PASSWORD` | `Player` |

As senhas são geradas por `gen-secrets.sh`; defina `ADMIN_PASSWORD` e `PLAYER_PASSWORD` no shell com os valores de `secrets.local.yaml`. Uma senha nova no cadastro precisa de 12 caracteres ou mais, com maiúscula, minúscula, dígito e símbolo, e não pode estar numa lista de senhas fracas conhecidas.

No navegador, o login grava um cookie `HttpOnly` e o corpo da resposta não traz o token. Na linha de comando, o cabeçalho `X-Return-Token: true` pede o token no corpo:

```bash
TOKEN=$(curl -s -X POST $BASE/api/users/login -H "Content-Type: application/json" -H 'X-Return-Token: true' -d '{
  "email": "player@fiapgames.local",
  "password": "'$PLAYER_PASSWORD'"
}' | jq -r '.accessToken')
```

Para ver o fluxo de cadastro (o e-mail de boas-vindas), registre uma conta nova e acompanhe o processador escolhido (`kubectl logs -n fiap-games deploy/notifications-api -f` no modo `local`, o runner no modo `lambda`):

```bash
curl -s -X POST $BASE/api/users/register -H "Content-Type: application/json" -d '{
  "name": "Ada Lovelace", "email": "ada@example.com", "password": "CorrectHorse2026!Battery"
}' | jq
TOKEN=$(curl -s -X POST $BASE/api/users/login -H "Content-Type: application/json" -H 'X-Return-Token: true' -d '{
  "email": "ada@example.com", "password": "CorrectHorse2026!Battery"
}' | jq -r '.accessToken')
```

## Catálogo e compra

O `catalog-api` semeia 30 jogos na primeira subida, com capas e preços em BRL. Um deles, *Corrupted Save: QA Edition* (`49.13`), existe para sempre falhar no pagamento.

```bash
curl -s $BASE/api/catalog -H "Authorization: Bearer $TOKEN" | jq
GAME_ID=$(curl -s $BASE/api/catalog -H "Authorization: Bearer $TOKEN" | jq -r '.items[0].id')

ORDER=$(curl -s -X POST $BASE/api/orders -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d "{\"gameIds\": [\"$GAME_ID\"]}")
ORDER_ID=$(echo $ORDER | jq -r '.id')
```

O corpo leva só `gameIds`, nunca um preço: o `orders-api` lê o preço de cada item no `catalog-api` e o grava no pedido. Repetir a chamada com o mesmo jogo devolve `409`, porque um usuário não pode ter o mesmo jogo duas vezes. A aplicação checa e, para resistir a requisições simultâneas, um índice único parcial no Postgres garante.

Acompanhe o pedido e veja a biblioteca:

```bash
watch -n1 "curl -s $BASE/api/orders/$ORDER_ID -H \"Authorization: Bearer $TOKEN\" | jq '.status'"
curl -s $BASE/api/library -H "Authorization: Bearer $TOKEN" | jq
```

O gateway de pagamento simulado decide pelo preço, sem aleatoriedade: até `999.00` e sem terminar em `.13` é aprovado e o pedido vira `Paid` em poucos segundos; acima disso, ou terminando em `.13`, vira `Failed` e o jogo não entra na biblioteca.

Mais duas rotas do próprio dono do pedido:

```bash
curl -s $BASE/api/quotations/usd-brl -H "Authorization: Bearer $TOKEN" | jq          # cotação USD/BRL, cacheada por 1 hora
curl -s $BASE/api/payments/checkout/$ORDER_ID -H "Authorization: Bearer $TOKEN" | jq # status, gateway e, com gateway PIX real, o QR code
```

## Admin e trilha de auditoria

O Admin vê os pedidos de todos e o ciclo de vida completo de cada um:

```bash
ADMIN_TOKEN=$(curl -s -X POST $BASE/api/users/login -H "Content-Type: application/json" -H 'X-Return-Token: true' -d '{
  "email": "admin@fiapgames.local", "password": "'$ADMIN_PASSWORD'"
}' | jq -r '.accessToken')

curl -s $BASE/api/orders/admin -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s $BASE/api/orders/$ORDER_ID/events -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s $BASE/api/payments/$ORDER_ID -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/notifications?orderId=$ORDER_ID" -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s $BASE/api/platform/admin/pods -H "Authorization: Bearer $ADMIN_TOKEN" | jq     # pods do cluster, via RBAC do Kubernetes
```

As respostas de pagamentos e notificações trazem os payloads reais trocados com o gateway e com o provedor de e-mail. As mesmas chamadas com `$TOKEN` (um usuário comum) devolvem `403`.

Para listar tudo, de todos os pedidos (paginado com `page` e `pageSize`, máximo 100, e filtrável por intervalo de datas `from` e `to`):

```bash
curl -s "$BASE/api/users/admin/events"    -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/orders/admin/events"   -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/payments/admin"        -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/notifications/admin"   -H "Authorization: Bearer $ADMIN_TOKEN" | jq
```

## Testes automatizados

```bash
cd orchestration
scripts/test-all.sh        # os oito projetos .NET, com cobertura
```

Só precisa de Docker: o SDK do .NET roda num contêiner e o Testcontainers sobe Postgres, MongoDB, DynamoDB Local e ElasticMQ reais. Sem Docker, os testes de integração são pulados com uma mensagem. Números e escopo em [`TEST_COVERAGE.md`](../test-coverage/TEST_COVERAGE.md).

Cada repositório de backend e o frontend também rodam sozinhos pelo próprio `docker-compose.yml`; o `README` de cada um traz o comando.
