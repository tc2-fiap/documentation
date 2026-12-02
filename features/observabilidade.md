# Observabilidade

O `users-api` e o `catalog-api` expõem métricas HTTP em `/metrics`. O Prometheus as coleta a cada 5 s e o Grafana mostra, em um painel já provisionado, latência, volume de requisições, códigos de status e taxa de erro. É a opção A do requisito (stack de código aberto).

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Visibilidade | logs estruturados em JSON | logs, mais métricas em tempo real |
| Métricas | nenhuma | `/metrics` (formato Prometheus) em `users-api` e `catalog-api` |
| Coleta e painel | nenhum | Prometheus e Grafana no chart, com datasource e dashboard provisionados por arquivo |

## Como ver funcionando

**Grafana**, pelo gateway: `http://localhost:30080/grafana` (no k3s com `nodePort`). O usuário é `admin` e a senha é a `monitoring.grafana.adminPassword` do `secrets.local.yaml`, gerada por `gen-secrets.sh`. O painel *FIAP Games — HTTP (Users & Catalog)* é a página inicial. Gere tráfego com `scripts/smoke.sh` e os números sobem em até 5 s.

**Prometheus** não passa pelo gateway. Acesse por `port-forward`:

```bash
kubectl -n fiap-games port-forward svc/prometheus 9090:9090   # http://localhost:9090/targets
```

Os dois alvos (`users-api` e `catalog-api`) devem estar `UP`. As métricas brutas de um serviço, também por `port-forward` (a imagem não traz `curl`):

```bash
kubectl -n fiap-games port-forward svc/users-api 8080:8080 &
curl -s localhost:8080/metrics | grep ^http_request_duration_seconds_count
```

## Como é construído

- **Instrumentação.** Os dois serviços usam `prometheus-net.AspNetCore`: `app.UseHttpMetrics()` e `app.MapMetrics()` em `Program.cs`. O `UseHttpMetrics` é o primeiro middleware, fora do `UseExceptionHandler`: uma exceção só vira `500` depois do tratador, e se as métricas ficassem dentro dele nenhum `5xx` seria contado (descoberto ao medir: seis `500` reais não apareciam no painel de erros). Também roda antes da autenticação, então `401` e `403` entram na conta.
- **`/metrics` não é público.** O Kong não tem rota para ele, e a política de rede `allow-prometheus-scrape` deixa só o pod do Prometheus alcançar a porta 8080 desses dois serviços. O `smoke.sh` confere que `/metrics` não responde pelo gateway.
- **Coleta.** `orchestration/templates/monitoring/prometheus-config.yaml` define alvos estáticos (`users-api:8080` e `catalog-api:8080`). Descoberta de serviços exigiria acesso de leitura ao cluster inteiro; o único RBAC do sistema é o do `platform-api` (veja a seção de serviços em [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md)).
- **Grafana atrás do Kong.** A rota `/grafana` vai para o Grafana, que autentica os próprios usuários (sem JWT no gateway) e serve a partir do subcaminho (`GF_SERVER_SERVE_FROM_SUB_PATH`).
- **Provisionamento por arquivo.** `templates/monitoring/grafana.yaml` monta o datasource (`uid: prometheus`) e o dashboard (`files/dashboards/fiap-games-http.json`, `uid: fiap-games-http`, atualização de 5 s). Sem cliques para repetir a cada instalação.
- **O que o painel mostra** (variável `$service` filtra por serviço). Métrica usada: `http_request_duration_seconds`.

| Painel | Tipo |
|---|---|
| Requests / s | número |
| Error rate (5xx) | número, em % |
| p95 latency | número |
| Total requests | número |
| Request rate by service | série temporal |
| Request rate by HTTP status code | série temporal |
| Latency (p50 / p95 / p99) | série temporal |
| Error rate by service (5xx %) | série temporal |

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `monitoring.prometheus.scrapeInterval` | `5s` | intervalo de coleta |
| `monitoring.prometheus.retention` | `6h` | retenção (visão ao vivo, não arquivo) |
| `monitoring.prometheus.image` | `prom/prometheus:v3.16.0` | imagem |
| `monitoring.grafana.image` | `grafana/grafana:12.4.16` | imagem |
| `monitoring.grafana.rootUrl` | `http://localhost/grafana/` | URL pela qual o navegador alcança o Grafana; precisa casar com o gateway (no k3s, `http://localhost:30080/grafana/`) |
| `monitoring.grafana.adminUser` | `admin` | usuário |
| `monitoring.grafana.adminPassword` | gerada | senha |

## Verificação

`scripts/smoke.sh`, seção *Observability*: `/metrics` não sai pelo gateway, o Grafana responde em `/grafana`, o dashboard *FIAP Games — HTTP* está provisionado e o Prometheus tem 2 alvos `up`. O script inteiro dá 52/52 no k3s.

## Decisões

[`notes.md`](../spec/notes.md) 101: Prometheus e Grafana, instrumentando só `users-api` e `catalog-api`. A escolha da opção A fica registrada no README do `orchestration`.

## Limites

- Só `users-api` e `catalog-api` têm `/metrics`; os outros serviços só têm logs.
- A retenção é de 6 h e o Prometheus usa um `emptyDir`: reiniciar o pod apaga o histórico.
- Não há alertas, só o painel.
