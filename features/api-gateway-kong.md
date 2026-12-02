# API Gateway (Kong)

Toda requisição externa entra pelo Kong. Ele valida o JWT antes de qualquer serviço, limita a taxa por IP, marca cada requisição com um id de correlação e roteia para o serviço dono do caminho, incluindo o frontend e o Grafana.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Ponto de entrada | nginx-ingress, só roteia | Kong 3.9 em modo DB-less |
| Autenticação na borda | nenhuma: cada serviço validava o token | `jwt` plugin em todas as rotas `/api/*` protegidas |
| Limites | nenhum no ingresso | 600 req/min por IP, 30 req/min nas rotas públicas de autenticação, corpo máximo de 1 MB |
| Rastreio | só logs dos serviços | `X-Request-ID` gerado e devolvido em toda resposta |
| Exposição | só `kind` (hostPort) | `kong.expose.mode`: `hostPort`, `loadBalancer`, `nodePort` ou `clusterIP` |

O gateway é a primeira barreira, não a única: audiência, papel e revogação do `jti` continuam sendo verificados em cada serviço.

## Como ver funcionando

Com o k3s do guia (`nodePort` 30080):

```bash
BASE=http://localhost:30080
curl -s $BASE/api/users/config                                   # público: {"googleSignInEnabled":...}
curl -si $BASE/api/users/config | grep -i '^x-request-id'        # id de correlação
curl -s -o /dev/null -w '%{http_code}\n' $BASE/api/users/me      # 401: sem token, o Kong barra
curl -s -o /dev/null -w '%{http_code}\n' -H 'Authorization: Bearer abc' $BASE/api/users/me   # 401: token inválido
curl -si $BASE/api/users/config | grep -iE '^(server|via):'      # vazio: cabeçalhos de identificação desligados
kubectl -n fiap-games logs deploy/kong --tail=5                  # log de acesso de cada requisição
```

## Como é construído

- **Chart:** `orchestration/templates/kong/` (`deployment.yaml`, `secret.yaml`, `tls-secret.yaml`). Um Deployment comum, sem controller e sem banco.
- **Configuração:** um arquivo declarativo (`kong.yml`) no Secret `kong-declarative-config`, montado só para leitura. O pod reinicia quando ele muda (anotação `checksum/config`).
- **Consumidor único:** `fiap-games-client`, com a chave **pública** RSA. O plugin escolhe a credencial pela claim `iss` e verifica a assinatura RS256 e `exp`. Detalhes da emissão em [sessão e RS256](sessao-cookie-rs256.md).
- **Rotas públicas** (sem JWT): `/api/users/config`, `/api/users/register`, `/api/users/login`, `/api/payments/webhooks` (HMAC verificado pelo `payments-api`), `/grafana` (o Grafana autentica por conta própria) e `/` (frontend). O Prometheus nunca é roteado.
- **Rotas protegidas:** `/api/users`, `/api/catalog` e `/api/quotations`, `/api/orders` e `/api/library`, `/api/payments`, `/api/notifications`, `/api/platform`. O Kong escolhe o caminho mais longo, então o `/` não captura `/api/*`.
- **Streaming:** `/api/orders` tem `response_buffering: false` e timeouts de 120 s para o fluxo SSE do pedido chegar ao navegador.
- **Cookie:** o plugin lê o token também do cookie `fiap_session` (`cookie_names`), além do cabeçalho `Authorization`.
- Mapa das conexões: [topologia dos serviços](../diagrams/service-topology.md). Visão geral: [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md).

## Configuração

| Chave (`values.yaml`) | Padrão | Efeito |
|---|---|---|
| `kong.image` | `kong:3.9` | imagem do gateway |
| `kong.rateLimitPerMinute` | `600` | limite global por IP |
| `kong.authRateLimitPerMinute` | `30` | limite das rotas públicas de autenticação (login, cadastro, config) |
| `kong.maxBodyMegabytes` | `1` | corpo máximo aceito; acima disso, 413 |
| `kong.expose.mode` | `hostPort` | como o gateway é alcançado: `hostPort` (kind, porta 80), `loadBalancer` (k3s com ServiceLB), `nodePort` (30080), `clusterIP` (`port-forward`) |
| `kong.expose.hostPort` / `nodePort` | `80` / `30080` | portas dos modos acima |
| `kong.tls.*` | desligado | listener HTTPS opcional, em [segredos e TLS](segredos-e-tls.md) |

Os cabeçalhos `Server` e `Via` ficam desligados (`KONG_HEADERS=off`).

## Verificação

- `orchestration/scripts/smoke.sh`: passo *Gateway JWT rules* (sem token, token inválido e rota de admin sem token respondem 401) e o login do admin pelo gateway.
- `orchestration/scripts/security-test.sh`: tokens forjados e adulterados, limite de taxa (429 nas rotas de autenticação), corpo grande (413), cabeçalhos de exposição.
- Resultado esperado no k3s local: smoke 50/50 e security-test sem achados.

## Decisões

- [Entrada 99](../spec/notes.md): Kong substitui o ingress-nginx como ponto único; DB-less em vez de Postgres; Kong Ingress Controller rejeitado.
- [Entrada 110](../spec/notes.md): limite de corpo, limite estrito nas rotas de autenticação e cabeçalhos de identificação desligados.
- [Entrada 111](../spec/notes.md): chave pública RS256 no consumidor e leitura do cookie.

## Limites

- Não consulta a lista de tokens revogados: um token revogado passa pelo Kong e é recusado pelo serviço.
- O limite de taxa é por pod do Kong (`policy: local`) e por IP; atrás de um proxy que esconda o IP do cliente, todos contam juntos.
- Não termina HTTPS por padrão e não redireciona HTTP para HTTPS.
