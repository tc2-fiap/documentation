# Cache com Redis

O `catalog-api` guarda em um Redis as respostas caras ou muito lidas: jogos, listas do catálogo, resumos de avaliações, nomes de autores e a cotação USD/BRL. Um cache fora do ar vira só um *miss*: nunca derruba a requisição.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Cache | nenhum; cada leitura ia ao PostgreSQL | Redis 8 distribuído, usado só pelo `catalog-api` |
| Cotação USD/BRL | consultada ao provedor a cada pedido | guardada por 60 minutos |
| Invalidação | não se aplicava | por chave (jogo, resumo) e por versão (listas) |

## Como ver funcionando

Peça a mesma lista duas vezes: a segunda sai do Redis (o `smoke.sh` faz essa checagem). Para ver as chaves, sem imprimir a senha:

```bash
kubectl -n fiap-games exec deploy/redis -- sh -c 'redis-cli -a "$REDIS_PASSWORD" --no-auth-warning --scan'
```

Chaves reais de um cluster em uso:

```
fiap-games:catalog:game:<guid>
fiap-games:catalog:list:version
fiap-games:catalog:list:<versão>:<hash SHA-256 dos filtros>
fiap-games:catalog:user-name:<guid>
fiap-games:quotation:usd-brl
fiap-games:catalog:reviews:summary:<guid>
```

Para ver o cache falhar sem efeito, escale o Redis a zero (`kubectl -n fiap-games scale deploy/redis --replicas=0`): o catálogo continua respondendo, só sem cache. Escale de volta para `1`.

## Como é construído

- **Contrato.** `ICacheService` (`Get`, `Set`, `Remove`) e a extensão `GetOrSetAsync` (cache-aside), em `catalog-api/src/FiapGames.Catalog.Api/Application/Abstractions/ICacheService.cs`. A implementação é `Infrastructure/Caching/DistributedCacheService.cs`, sobre `IDistributedCache` (pacote StackExchange.Redis).
- **O que entra e por quanto tempo:**

| Chave | Conteúdo | Expira em |
|---|---|---|
| `catalog:game:{id}` | um jogo | 5 min |
| `catalog:list:{versão}:{hash}` | uma página do catálogo para um conjunto de filtros | 2 min |
| `catalog:reviews:summary:{id}` | contagem e média das avaliações | 5 min |
| `catalog:user-name:{id}` | nome mascarado de um autor | 10 min |
| `quotation:usd-brl` | cotação | `Quotation:CacheTtlMinutes` (60) |

- **Invalidação.** Criar, editar, apagar ou mudar a nota de um jogo remove `catalog:game:{id}` e grava um novo valor em `catalog:list:version`. As listas antigas ficam órfãs (a chave leva a versão) e expiram sozinhas, porque o `IDistributedCache` não apaga por padrão. O resumo de avaliações é removido a cada mudança nelas. O filtro vira um hash, então texto digitado pelo usuário nunca vira uma chave sem limite.
- **Falha.** O cliente usa `abortConnect=false,connectTimeout=2000,syncTimeout=1000`: um Redis fora do ar no boot não impede o serviço de subir. Qualquer exceção em `Get`, `Set` ou `Remove` é registrada e tratada como *miss*, e um disjuntor desliga o cache por 15 s. Sem ele, cada requisição esperava os timeouts do Redis (cerca de 6 s medidos), e uma queda do cache virava lentidão da API.
- **Sem Redis configurado.** Sem `Redis:Host`, o serviço usa um cache em memória do processo, e os testes e o `dotnet run` não precisam de Redis.
- **Rede.** Só o `catalog-api` alcança o Redis (política `allow-redis`).

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `redis.image` | `redis:8-alpine` | imagem |
| `redis.password` | gerada por `gen-secrets.sh` | senha (`--requirepass`) |
| `redis.maxMemory` | `128mb` | teto de memória; política `allkeys-lru` |
| `Redis__Host`, `Redis__Port` | `redis`, `6379` | endereço (variáveis do `catalog-api`) |
| `Quotation__CacheTtlMinutes` | `60` | validade da cotação |

O Redis não grava em disco (`--save ""`, `--appendonly no`): reiniciar só custa *misses*.

## Verificação

- `scripts/smoke.sh`, seção *Catalog (Postgres + Redis cache)*: a lista do catálogo traz os jogos semeados e a segunda leitura responde `200` pelo cache.
- Com o Redis escalado a zero no k3s, as seções *Catalog* e *Reviews* do `smoke.sh` continuam passando.
- Testes do `catalog-api`: `DistributedCacheServiceTests` (uma falha do backend degrada para *miss* e o backend é pulado até o disjuntor expirar) e `GameServiceTests` (leitura e invalidação).

## Decisões

[`notes.md`](../spec/notes.md) 100: Redis como cache distribuído, tolerante a falha, e MongoDB para as avaliações.

## Limites

- Só o `catalog-api` usa o cache. Os outros serviços leem direto dos seus bancos.
- A lista pode ficar até 2 minutos defasada para um leitor cuja requisição chegou antes da invalidação.
- Uma instância de Redis, sem réplica nem persistência.
