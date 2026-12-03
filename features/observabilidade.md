# Observabilidade

O Prometheus coleta, a cada 5 s, as métricas do gateway (Kong) e de cinco serviços (`users-api`, `catalog-api`, `orders-api`, `payments-api` e `notifications-api`), e o Grafana mostra quatro painéis já provisionados: tráfego HTTP, o gateway, o runtime .NET e os números de negócio (logins, pedidos, pagamentos, notificações, cache e avaliações). É a opção A do requisito (stack de código aberto).

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Visibilidade | logs estruturados em JSON | logs, mais métricas em tempo real |
| Métricas | nenhuma | `/metrics` (formato Prometheus) em cinco serviços e no Kong; contadores de negócio em todos os serviços instrumentados |
| Coleta e painéis | nenhum | Prometheus e Grafana no chart, com datasource e quatro dashboards provisionados por arquivo |

## Como ver funcionando

**Grafana**, pelo gateway: `http://localhost:30080/grafana` no k3s, ou `http://localhost/grafana` no Compose. O usuário é `admin` e a senha é a `monitoring.grafana.adminPassword` do `secrets.local.yaml` (Helm) ou o `GRAFANA_ADMIN_PASSWORD` do `compose/.env` (Compose), gerados por `gen-secrets.sh`. Em *Dashboards*, a pasta traz os quatro painéis; o HTTP é a página inicial.

Sem tráfego os gráficos ficam parados em zero. Gere movimento com o teste de fumaça, que registra usuários, compra um jogo e avalia, e os números sobem em até 5 s:

```bash
cd repos/orchestration
scripts/smoke.sh http://localhost:30080     # k3s; no Compose: make -C compose smoke
```

**Prometheus** não passa pelo gateway. Acesse por `port-forward`:

```bash
kubectl -n fiap-games port-forward svc/prometheus 9090:9090   # http://localhost:9090/targets
```

No k3s, acrescente `--kubeconfig <arquivo do k3s>`. No Compose o Prometheus não publica porta; consulte pelo Grafana (*Explore*) ou com `docker compose exec prometheus wget -q -O- http://localhost:9090/api/v1/targets`. Os seis alvos (`kong`, `users-api`, `catalog-api`, `orders-api`, `payments-api` e `notifications-api`) devem estar `UP`. As métricas brutas de um serviço, também por `port-forward` (a imagem não traz `curl`):

```bash
kubectl -n fiap-games port-forward svc/orders-api 8080:8080 &
curl -s localhost:8080/metrics | grep ^fiapgames_
```

## Como é construído

- **Instrumentação HTTP.** Os cinco serviços usam `prometheus-net.AspNetCore`: `app.UseHttpMetrics()` e `app.MapMetrics()` em `Program.cs`. O `UseHttpMetrics` é o primeiro middleware, fora do `UseExceptionHandler`: uma exceção só vira `500` depois do tratador, e se a métrica ficasse dentro dele nenhum 5xx seria contado (medido: doze `500` reais ausentes do painel, `notes.md` 101). Roda antes da autenticação, então 401 e 403 também contam.
- **Métricas de negócio.** Cada serviço tem uma interface `IBusinessMetrics` em `Application/Abstractions` e a implementação `PrometheusBusinessMetrics` em `Infrastructure/Telemetry`; os serviços de aplicação só enxergam a interface, e os testes a substituem. Os rótulos são conjuntos fechados (resultado do login, status do pedido, gateway de pagamento) e nunca levam e-mail, id de usuário ou id de pedido, o que mantém fixo o número de séries e não expõe dado pessoal. Todas as séries são publicadas em zero na subida, para o `rate()` e o "ainda nada aconteceu" funcionarem. Contar só acontece depois que o fato ocorreu (pedido gravado, transição de estado aplicada), então uma entrega repetida de evento não infla o número.
- **`/metrics` não é público.** O Kong não tem rota para ele, e a política de rede `allow-prometheus-scrape` deixa só o pod do Prometheus alcançar a porta 8080 dos cinco serviços. O `smoke.sh` confere que `/metrics` não responde pelo gateway, nem na raiz nem em `/api/<serviço>/metrics`.
- **Métricas do gateway.** O plugin `prometheus` do Kong (com as métricas por status, latência e banda ligadas) publica em `:8100/metrics`, a porta de status que o Kong já tinha para as sondas. Um Service próprio, `kong-metrics`, só de ClusterIP, expõe essa porta ao Prometheus: assim ela não aparece junto com o Service público do gateway, e a política `allow-prometheus-to-kong` libera só o Prometheus. No Compose o mesmo nome é um alias do contêiner do Kong.
- **Coleta.** `orchestration/templates/monitoring/prometheus-config.yaml` define alvos estáticos. Descoberta de serviços exigiria acesso de leitura ao cluster inteiro; o único RBAC do sistema é o do `platform-api` (veja `notes.md` 75). O `platform-api` e o `sqs-bridge` não são coletados: um tem o RBAC, o outro não tem endpoint HTTP.
- **Grafana atrás do Kong.** A rota `/grafana` vai para o Grafana, que autentica os próprios usuários (sem JWT no gateway) e serve a partir do subcaminho (`GF_SERVER_SERVE_FROM_SUB_PATH`). A rota repassa o `Host` do navegador (`preserve_host`), senão o Grafana 13 recusa as requisições com cookie (`notes.md` 122).
- **Provisionamento por arquivo.** `templates/monitoring/grafana.yaml` monta o datasource (`uid: prometheus`) e todos os `files/dashboards/*.json` em um ConfigMap; o Compose copia os mesmos arquivos. Sem cliques para repetir a cada instalação.

### Os quatro painéis

| Painel (`uid`) | Pergunta que responde | Métricas |
|---|---|---|
| **HTTP** (`fiap-games-http`) | Quanto tráfego, com que latência e quantos erros em `users-api` e `catalog-api`? | `http_request_duration_seconds` |
| **Gateway (Kong)** (`fiap-games-gateway`) | O que passa pelo gateway, por serviço e rota? Quanto o próprio Kong recusa (401, 429, 404)? A lentidão está no Kong ou no serviço? | `kong_http_requests_total`, `kong_request_latency_ms`, `kong_kong_latency_ms`, `kong_upstream_latency_ms`, `kong_bandwidth_bytes` |
| **Runtime (.NET)** (`fiap-games-runtime`) | Algum serviço está pressionando CPU, memória, GC ou o pool de threads? | `process_*`, `dotnet_*`, `system_runtime_dotnet_*`, `npgsql_*` |
| **Business** (`fiap-games-business`) | O que o sistema está fazendo para os usuários: logins, cadastros, pedidos, pagamentos, notificações, cache, avaliações | `fiapgames_*` |

O painel do gateway esconde a rota do Grafana por padrão. Os painéis HTTP e de runtime têm a variável `$service`.

### Métricas de negócio

| Serviço | Métrica | Rótulos |
|---|---|---|
| `users-api` | `fiapgames_users_logins_total` | `result`: `success`, `invalid_credentials`, `locked`, `google_account_without_password`, `google_success`, `google_rejected` |
| `users-api` | `fiapgames_users_registrations_total` | `result`: `success`, `email_already_registered` |
| `orders-api` | `fiapgames_orders_created_total` | nenhum |
| `orders-api` | `fiapgames_orders_settled_total` | `status`: `paid`, `failed` |
| `orders-api` | `fiapgames_orders_revenue_brl_total` | nenhum (soma dos pedidos pagos) |
| `payments-api` | `fiapgames_payments_finalized_total` | `gateway` (`simulated`, `abacatepay`, `mercadopago`, `unknown`) e `status` (`approved`, `rejected`) |
| `payments-api` | `fiapgames_payment_gateway_attempts_total` | `gateway` e `result` (`success`, `error`) |
| `notifications-api` | `fiapgames_notifications_total` | `type` (`welcome`, `purchase_confirmation`, `payment_failed`) e `status` (`pending`, `sent`, `failed`) |
| `catalog-api` | `fiapgames_catalog_cache_requests_total` | `result`: `hit`, `miss`, `error` |
| `catalog-api` | `fiapgames_catalog_reviews_total` | `action`: `created`, `updated`, `deleted` |

No cache, um lookup feito durante a pausa de 15 s depois de uma falha do Redis conta como `error`: a taxa de acerto reflete o que o cache não conseguiu servir.

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `monitoring.prometheus.scrapeInterval` | `5s` | intervalo de coleta |
| `monitoring.prometheus.retention` | `6h` | retenção (visão ao vivo, não arquivo) |
| `monitoring.prometheus.image` | `prom/prometheus:v3.16.0` | imagem |
| `monitoring.grafana.image` | `grafana/grafana:13.3.2` | imagem |
| `monitoring.grafana.rootUrl` | `http://localhost/grafana/` | URL pela qual o navegador alcança o Grafana; precisa casar com o gateway (no k3s, `http://localhost:30080/grafana/`) |
| `monitoring.grafana.adminUser` | `admin` | usuário |
| `monitoring.grafana.adminPassword` | gerada | senha |

## Verificação

`scripts/smoke.sh`, seção *Observability*: `/metrics` não sai pelo gateway (na raiz nem em `/api/<serviço>/metrics`), o Grafana responde em `/grafana`, os quatro dashboards estão provisionados e o Prometheus tem os seis alvos `up`, nenhum `down`. Depois da compra que o script faz, a seção *Business metrics* consulta o Prometheus pelo datasource do Grafana e exige que os contadores tenham andado: cadastro, login, pedido criado, pedido pago, receita, pagamento finalizado, consultas ao cache e, quando o processamento local está ligado, notificações.

Cada expressão dos painéis do gateway e de runtime foi executada contra o Prometheus com tráfego real e devolveu série, no k3s e no Compose.

## Decisões

[`notes.md`](../spec/notes.md) 101: Prometheus e Grafana, a escolha da opção A. 122: o Kong repassa o `Host` do navegador na rota do Grafana. 124: gateway, runtime e métricas de negócio, e quais serviços são coletados. A escolha da opção A fica registrada também no README do `orchestration`.

## Limites

- O `platform-api` e o `sqs-bridge` não têm `/metrics`.
- Notificações processadas pela Lambda (AWS ou local) não aparecem em `fiapgames_notifications_total`: ela roda no próprio ambiente e não é coletada. O painel *Business* só conta o que o `notifications-api` processou localmente.
- Os contadores de negócio zeram quando o pod reinicia; os totais do painel usam `increase`, que absorve o reinício, mas o histórico anterior ao reinício some junto com a retenção.
- A retenção é de 6 h e o Prometheus usa um `emptyDir`: reiniciar o pod apaga o histórico.
- Não há alertas, só os painéis.
