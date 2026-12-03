# Primeiros passos

Este guia leva do clone dos repositórios a uma compra completa: subir o sistema, verificá-lo e percorrer o fluxo pelo navegador. O que não faz parte desse caminho (kind e minikube, os modos de notificação, a API pelo terminal, os testes e os problemas conhecidos) está em guias à parte, listados no fim. Para entender o que está rodando, veja [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md).

## Pré-requisitos

- **Docker**.
- **`jq` e `curl`**, usados nos exemplos de linha de comando.
- **Saída para a internet** até `ghcr.io` (as imagens dos serviços) e Docker Hub (`postgres`, `rabbitmq` e outras).
- Para Kubernetes: **`kubectl`** e **Helm 3.14 ou mais novo**, e um cluster (passo 3). Sem Kubernetes, o Docker Compose basta.
- Para rodar um serviço isolado: **.NET 10 SDK** e **Node 22+**.
- Para a AWS real: conta AWS, AWS CLI e SAM CLI (veja [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md)).

## 1. Clonar os repositórios

São dez repositórios de código em [`github.com/tc2-fiap`](https://github.com/tc2-fiap). Para rodar o sistema bastam nove: os seis serviços, `sqs-bridge`, `frontend` e `orchestration`. O `notifications-function` só é necessário para implantar a Lambda na AWS, e o `documentation` não faz parte da execução.

O chart do `orchestration` referencia os outros por caminhos relativos (`file://../users-api/k8s` e assim por diante). Clone todos como irmãos, com os nomes de pasta padrão:

```bash
mkdir fiap-games && cd fiap-games
for repo in users-api catalog-api orders-api payments-api notifications-api platform-api sqs-bridge frontend orchestration; do
  git clone https://github.com/tc2-fiap/$repo.git
done
```

Os comandos seguintes partem desse diretório.

## 2. Gerar os segredos

O repositório não traz nenhuma senha ou chave. Gere-as uma vez:

```bash
cd orchestration
scripts/gen-secrets.sh            # escreve secrets.local.yaml (modo 600, fora do git)
```

O script gera as senhas de Postgres, RabbitMQ, MongoDB, Redis, Grafana, do Admin e do Player semeados, e um par de chaves RSA para o JWT. Opções:

| Opção | Efeito |
|---|---|
| `--compose` | escreve `compose/.env` em vez de `secrets.local.yaml` |
| `--tls` | gera também um certificado autoassinado para o Kong (use com `kong.tls.enabled=true`) |
| `--force` | sobrescreve o arquivo existente; se o do outro método existe, copia os valores dele, senão troca todas as senhas (apague também os volumes dos bancos) |
| `--independent` | não reaproveita o arquivo do outro método: sorteia segredos novos só para este |

`secrets.local.yaml` (Helm) e `compose/.env` (Compose) formam **um conjunto só de segredos**: se o arquivo do outro método já existe, o script copia as senhas e o par de chaves JWT dele em vez de sortear valores novos. Assim, a mesma senha de admin vale no k3s (`http://localhost:30080`) e no Compose (`http://localhost`), independentemente de qual dos dois você gerou primeiro. O script avisa quando reaproveita (`Reused the secrets of ...`).

Cada instalação grava a senha no seu próprio banco na primeira subida. Por isso, se você já tinha os dois arquivos com valores diferentes e quer alinhá-los, regere um deles com `--force` (ele copia do outro) e apague os volumes da instalação que mudou: `make clean` no Compose, ou `helm uninstall` e `kubectl delete pvc` no k3s. Para manter segredos separados, use `--independent`.

Guarde o arquivo: é a única cópia. Sem ele, o `helm install` falha listando o que falta. No Compose, o `make up` gera o `compose/.env` na primeira vez. O `smoke.sh` e o `security-test.sh` leem as senhas do arquivo sozinhos.

## 3. Subir o sistema

O chart funciona em qualquer Kubernetes. Escolha um caminho:

| Caminho | Quando usar |
|---|---|
| **k3s** | um Kubernetes real, como serviço do host; é o caminho mais testado |
| **Docker Compose** | sem Kubernetes; o mais simples (não inclui o `platform-api`, que precisa da API do Kubernetes) |
| **kind** | cluster dentro do Docker; pode falhar em algumas máquinas ([relatório](../technical-assessment/KIND_STARTUP_FAILURE.md)) |
| **minikube** | outro cluster local; a receita está no README do `orchestration` |

### k3s

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--write-kubeconfig-mode 644" sh -     # precisa de sudo
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get nodes                                                                        # espere Ready
```

O k3s instala o Traefik, que ocupa a porta 80. Por isso o gateway é publicado como `nodePort`, em **`http://localhost:30080`**. O k3s aplica `NetworkPolicy` sozinho; não há passo de CNI. Dois cuidados:

- **AppArmor empilhado** (visto no Ubuntu 26.04, kernel 7.0): `postgres` e `mongo` entram em crash-loop com `could not signal for checkpoint: Permission denied`, e os serviços .NET caem de vez em quando com saída 139 (o AppArmor nega o sinal que o runtime envia entre as próprias threads; o `journalctl -k` mostra `apparmor="DENIED" operation="signal"` e `general protection fault` em `dotnet`). Instale com `--set global.appArmorUnconfined=true`, que roda sem o perfil o `postgres`, o `mongo`, os seis serviços .NET, o `sqs-bridge` e o runner da Lambda local (seccomp, root-fs somente leitura e usuário não-root continuam). Para testar o seu host: `kubectl run t --image=alpine --rm -it --restart=Never -- sh -c 'sleep 9 & kill $!'`.
- **Cloudflare WARP**: conectado, ele leva o tráfego da rede dos pods (`10.42.0.0/16`) para o túnel e os pods deixam de responder (`no route to host`). Desconecte com `warp-cli disconnect`.

### Docker Compose

```bash
cd orchestration/compose
make up        # gera a configuração e sobe tudo → http://localhost (e /grafana)
make smoke
make down      # para e mantém os dados   |   make clean   # para e apaga os dados
```

Para **kind** ou **minikube**, crie o cluster pelo guia [`clusters.md`](clusters.md) e volte aqui, ao passo seguinte.

### Instalar o chart (k3s, kind e minikube)

```bash
cd orchestration
helm dependency update      # resolve as dependências file://../*/k8s em charts/*.tgz; repita após mudar um subchart

# kind:
helm install fiap-games . -f secrets.local.yaml

# k3s:
helm install fiap-games . -f secrets.local.yaml --set kong.expose.mode=nodePort --set global.appArmorUnconfined=true
```

As imagens dos serviços são puxadas do GHCR (`ghcr.io/tc2-fiap/<serviço>:latest`, `imagePullPolicy: Always`). Um `ImagePullBackOff` breve logo depois do `helm install` é esperado: o GHCR limita uma rajada de pulls anônimos, e o kubelet tenta de novo sozinho. Cada serviço informa o commit de onde a imagem foi construída em `GET /version`, e a tela de saúde do sistema mostra o mesmo dado.

O resultado são **14 pods** no namespace `fiap-games`: Postgres, RabbitMQ, MongoDB, Redis, Prometheus, Grafana, Kong, os seis backends e o frontend, todos atrás do gateway em `http://localhost` (ou `http://localhost:30080` no k3s).

## 4. Verificar

```bash
kubectl get pods -n fiap-games
kubectl wait --namespace fiap-games --for=condition=ready pod --all --timeout=180s
```

Todos os pods devem ficar `Running` com `RESTARTS` em `0`. Um reinício costuma indicar que um serviço subiu antes do Postgres ou do RabbitMQ estarem prontos: os serviços com banco têm um init container `wait-for-postgres` justamente para isso, então vale investigar com `kubectl logs -p` antes de tentar de novo.

O isolamento de schema pode ser conferido direto no Postgres. A consulta abaixo deve ser **recusada**:

```bash
kubectl exec -n fiap-games deploy/postgres -- \
  psql -U orders_role -d fiap_games -c "SELECT * FROM users.\"Users\";"
# ERROR: permission denied for schema users
```

O teste de fumaça verifica o sistema de ponta a ponta: regras de JWT do gateway, login e sessão por cookie (incluindo a proteção contra CSRF), catálogo e cache, avaliações, Prometheus e Grafana, e uma compra que atravessa o RabbitMQ e termina `Paid`. Só precisa de `bash` e `curl`:

```bash
cd orchestration
scripts/smoke.sh http://localhost:30080     # k3s; no kind e no Compose: http://localhost
# esperado: RESULT: <N> passed, 0 failed (N depende do modo de notificações)
```

## 5. Percorrer o sistema

```bash
BASE=http://localhost        # no k3s: BASE=http://localhost:30080
```

Abra `$BASE`.

1. Entre com uma conta semeada (`admin@fiapgames.local` ou `player@fiapgames.local`; as senhas estão em `secrets.local.yaml`, chaves `admin` e `player`, para o Helm, ou em `compose/.env`, `ADMIN_PASSWORD` e `PLAYER_PASSWORD`, para o Compose; o e-mail inclui o `.local`) ou cadastre-se. O botão de login com Google só aparece quando `Google:ClientId` está configurado.
2. Adicione jogos ao carrinho e revise em `/cart`, ou use **Comprar agora**. Os dois caminhos passam por `/checkout`, que mostra cada item e o total em BRL e USD.
3. Acompanhe o pedido. O status vai de `Pending` a `Paid` ou `Failed` em tempo real (Server-Sent Events), e um QR code PIX aparece quando há um gateway PIX real.
4. Avalie um jogo em `/catalog/:id`: de 1 a 5 estrelas e um comentário. A avaliação mostra o autor e o selo *Comprou este jogo* ou *Não comprou este jogo*. O catálogo ordena por nota e filtra por nota mínima.
5. Como admin, explore a lista de pedidos (com detalhe por pedido), *Eventos do Sistema* (`/admin/events`, com as abas *Eventos gerais* e *Notificações*, filtros e o payload JSON de cada linha), *Gerenciar Jogos* (`/admin/games`), a moderação de avaliações (pede critério e motivo) e *Saúde do Sistema* (`/admin/system`).
6. Alterne o idioma no cabeçalho. Em português os preços aparecem em BRL; em inglês, em USD convertido pela cotação ao vivo (e em BRL se a cotação estiver fora do ar). Carrinho, checkout e pedido mostram as duas moedas.
7. Em *Eventos do Sistema* → *Notificações*, há uma sub-aba por fonte: *Processamento local*, *Lambda local* e *AWS Lambda* (`/admin/events?tab=notifications&source=local|lambda-local|lambda`). Cada uma lista só a sua fonte; uma que não pode ser lida explica o motivo e o que verificar (tabela em [Notificações](notificacoes.md#o-que-a-aba-de-uma-fonte-indisponível-diz)). A aba que recebe as novas notificações no modo atual abre primeiro, e uma fonte que só tem histórico avisa. Troque o modo (veja [Notificações](notificacoes.md)), faça uma nova compra e compare as abas.
8. Abra o Grafana em `$BASE/grafana` (usuário `admin`; a senha é a `monitoring.grafana.adminPassword` do `secrets.local.yaml`, ou o `GRAFANA_ADMIN_PASSWORD` do `compose/.env`). Quatro painéis já vêm prontos: *HTTP* (tráfego e latência de `users-api` e `catalog-api`), *Gateway (Kong)* (todas as rotas e o que o Kong recusa), *Runtime (.NET)* (CPU, memória, GC e threads) e *Business* (logins, pedidos, pagamentos, notificações, cache e avaliações). Eles ficam parados sem uso: faça uma compra pelo navegador ou rode `scripts/smoke.sh` e os números sobem em até 5 s. Veja [Observabilidade](../features/observabilidade.md).
9. O Prometheus não passa pelo gateway, então não há URL pública. No k3s, abra um túnel e acesse `http://localhost:9090` (a página `/targets` mostra os seis alvos, todos `UP`):

   ```bash
   kubectl --kubeconfig <arquivo do k3s> -n fiap-games port-forward svc/prometheus 9090:9090
   ```

   O túnel vale enquanto o comando estiver rodando. No Compose o Prometheus não publica porta: consulte as métricas pelo Grafana (*Explore*, fonte *Prometheus*) ou com `docker compose exec prometheus wget -q -O- http://localhost:9090/api/v1/targets`.


O mesmo fluxo, direto pela API, está em [`testes-e-terminal.md`](testes-e-terminal.md).

## 6. Encerrar

```bash
helm uninstall fiap-games
kubectl delete pvc -n fiap-games --all        # apaga também os dados do Postgres
kind delete cluster --name fiap-games         # se usou o kind
/usr/local/bin/k3s-uninstall.sh               # se usou o k3s
cd orchestration/compose && make down         # Compose (make clean apaga os dados)
sam delete --stack-name fiap-games-notifications   # só se implantou a Lambda; apague também as chaves de acesso no IAM
```

## Outros guias

| Guia | Quando ler |
|---|---|
| [`clusters.md`](clusters.md) | subir em **kind** ou **minikube** |
| [`notificacoes.md`](notificacoes.md) | trocar quem processa as notificações (local, AWS local, AWS) e ver o resultado |
| [`testes-e-terminal.md`](testes-e-terminal.md) | repetir o fluxo pela API com `curl` e rodar os testes automatizados |
| [`solucao-de-problemas.md`](solucao-de-problemas.md) | algo não subiu, reiniciou ou não respondeu |
