# Ambientes de execução

O sistema roda em qualquer Kubernetes ou em Docker Compose, sem Kubernetes. O chart Helm não depende do `kind`, e o `smoke.sh` verifica todos do mesmo jeito.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Onde roda | só `kind`, com nginx-ingress | k3s (o mais testado), minikube, `kind` ou Docker Compose, com Kong |
| Como o gateway é alcançado | `hostPort` do `kind` | `kong.expose.mode`: `hostPort`, `loadBalancer`, `nodePort` ou `clusterIP` |
| Sem cluster | não rodava | `orchestration/compose` |
| Cuidados do host | nenhum registrado | AppArmor empilhado e Cloudflare WARP |

## Como ver funcionando

k3s (gateway em `http://localhost:30080`):

```bash
cd orchestration
scripts/gen-secrets.sh
helm dependency update
helm install fiap-games . -f secrets.local.yaml --set kong.expose.mode=nodePort --set global.appArmorUnconfined=true
scripts/smoke.sh http://localhost:30080
```

Docker Compose (gateway em `http://localhost`):

```bash
cd orchestration/compose
make up        # gera o .env na primeira vez, renderiza a configuração e sobe tudo
make smoke     # as mesmas checagens, contra o gateway do Compose
make local-aws # acrescenta SQS, Lambda e DynamoDB locais
```

As receitas completas, com os pré-requisitos de cada caminho, estão em [GETTING_STARTED.md](../getting-started/GETTING_STARTED.md).

## Como é construído

- **Chart guarda-chuva** em `orchestration/` com um subchart por repositório. Nenhum template assume o `kind`; `kong.expose.mode` em `values.yaml` escolhe como o gateway é publicado:

| Modo | Para quê |
|---|---|
| `hostPort` (padrão) | `kind`, `http://localhost` |
| `loadBalancer` | k3s com ServiceLB, Docker Desktop, nuvem |
| `nodePort` | k3s (porta 30080), minikube |
| `clusterIP` | nada exposto; `kubectl port-forward` |

- **Compose**: `orchestration/compose/docker-compose.yml` usa as mesmas imagens e nomes de serviço. A configuração do Kong, do Prometheus e do Grafana é gerada por `compose/render.sh` a partir dos templates do chart, então as duas formas não divergem. O `Makefile` expõe `up`, `aws`, `local-aws`, `down`, `clean`, `logs`, `ps` e `smoke`.
- **k3s**: aplica `NetworkPolicy` sozinho e instala o Traefik na porta 80, por isso o gateway usa `nodePort`.
- **`kind`**: `orchestration/kind/cluster-config.yaml` (um nó, sem o CNI padrão, para as `NetworkPolicy` valerem). Intermitente em algumas máquinas; o relatório está em [KIND_STARTUP_FAILURE.md](../technical-assessment/KIND_STARTUP_FAILURE.md).
- **minikube**: `minikube start --cni=calico` e `--set kong.expose.mode=nodePort`.
- **`scripts/smoke.sh`** recebe a URL do gateway e lê as credenciais geradas em `secrets.local.yaml` (Helm) ou `compose/.env` (`CREDENTIALS_FROM=compose` força o `.env`).

## Configuração

| Chave | Efeito |
|---|---|
| `kong.expose.mode` e `kong.expose.nodePort` | como o gateway é alcançado (padrão `hostPort`; `nodePort` 30080) |
| `global.appArmorUnconfined` | roda sem o perfil AppArmor o `postgres`, o `mongo`, os seis serviços .NET, o `sqs-bridge` e o runner local |
| `compose/.env` | senhas, chaves JWT, `GATEWAY_PORT` (gerado por `gen-secrets.sh --compose`) |
| `global.aws.local.enabled` / `make local-aws` | pilha local da AWS no cluster / no Compose |

Cuidados do host:

- **AppArmor empilhado** (Ubuntu 26.04, kernel 7.0, com k3s): o perfil do runtime nega sinais dentro do contêiner. O `postgres` e o `mongo` entram em crash-loop, e os serviços .NET caem com saída 139. Teste o host com `kubectl run t --image=alpine --rm -it --restart=Never -- sh -c 'sleep 9 & kill $!'`; `Permission denied` indica o problema. A chave `global.appArmorUnconfined=true` resolve e vem desligada por padrão.
- **Cloudflare WARP**: conectado, leva o tráfego da rede dos pods para o túnel e os pods ficam sem resposta (`no route to host`). Rode `warp-cli disconnect`.

## Verificação

- k3s: `smoke.sh` passa as 50 checagens base, e 52 com `EXPECT_NOTIFICATIONS` apontando para a Lambda local ou a AWS real; `security-test.sh` sem achados.
- Compose: as mesmas checagens passam (52/52 com `make local-aws`).
- `kubectl wait --namespace fiap-games --for=condition=ready pod --all` confirma os 14 pods do modo padrão (18 com a AWS local).

## Decisões

- [notes.md 103](../spec/notes.md): o chart deixa de depender do `kind`; Compose; a causa do AppArmor.
- [notes.md 120](../spec/notes.md): o AppArmor também derruba os serviços .NET, e a chave passa a cobri-los.

## Limites

- O Compose não cobre probes, `securityContext`, `NetworkPolicy` nem o `platform-api` (a tela de saúde do admin precisa da API do Kubernetes).
- O `kind` não é confiável na máquina de desenvolvimento; a causa do `SIGKILL` do nó segue sem identificação.
- O minikube tem receita, mas não foi testado.
