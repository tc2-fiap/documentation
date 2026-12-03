# Primeiros passos

Este guia leva do clone dos repositórios a uma compra completa: subir o sistema, verificá-lo, escolher quem processa as notificações e percorrer o fluxo pelo navegador e pela linha de comando. Para entender o que está rodando, veja [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md).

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

### kind

```bash
kind create cluster --config orchestration/kind/cluster-config.yaml
```

O cluster tem um nó chamado `fiap-games`, com as portas 80 e 443 do host mapeadas e **sem o CNI padrão** (o `kindnet` ignora `NetworkPolicy`). O nó fica `NotReady` até instalar o Calico:

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/v1_crd_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/custom-resources.yaml
kubectl wait --for=condition=ready pod -l k8s-app=calico-node -n calico-system --timeout=180s
kubectl get nodes        # espere Ready
```

O CIDR de pods do `custom-resources.yaml` (`192.168.0.0/16`) precisa bater com o `networking.podSubnet` do `cluster-config.yaml`; já batem.

### minikube

`minikube start --cni=calico` e `--set kong.expose.mode=nodePort` no `helm install`. A receita completa está no README do `orchestration`.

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
# esperado: RESULT: 50 passed, 0 failed
```

## 5. Escolher quem processa as notificações

Uma configuração, `global.notifications.processor`, decide quem trata as notificações de boas-vindas e de compra (a variável `Notifications__Processor` do `notifications-api`). O diagrama está em [`notification-modes.md`](../diagrams/notification-modes.md).

| Valor | Quem processa | Onde grava |
|---|---|---|
| `local` (padrão) | o `notifications-api` | Postgres |
| `lambda` | a função `notifications-function`, alimentada por SQS através do `sqs-bridge` | DynamoDB |
| `both` | os dois; cada evento gera duas notificações | os dois |

A função pode rodar de duas formas, com o mesmo código e o mesmo contrato:

| Forma | O que sobe | Configuração |
|---|---|---|
| **AWS local** | ElasticMQ (SQS), DynamoDB Local e o runner `notifications-function-local`, dentro do cluster ou do Compose | Helm: `global.aws.local.enabled=true`. Compose: `make local-aws` |
| **AWS** | Lambda, SQS e DynamoDB na conta AWS (us-east-2) | `global.aws.queueUrl`, `global.aws.notificationsTable`, `aws.bridge.*` e `aws.reader.*` (passo a passo em [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md)) |

Toda notificação tem um **`source`**: `local` (o `notifications-api` no cluster), `lambda` (a função na AWS) ou `lambda-local` (a mesma função no runner local). Na área de admin ele aparece como o selo **Processado por** (*Local (cluster)*, *AWS Lambda* ou *Lambda local*) e como uma aba própria em *Eventos do Sistema* → *Notificações*. O detalhe de cada pedido mostra o selo e a origem (`notifications-api` ou `notifications-function`).

O Helm define só **por onde passam as novas** notificações: `global.notifications.processor` e `global.notifications.lambdaTarget` (`aws`, `local` ou `auto`; `auto` usa `local` quando `global.aws.local.enabled=true` e não há `global.aws.queueUrl`). **Listar** é independente: cada fonte configurada tem a sua aba, e as duas pilhas (local e AWS) podem coexistir.

### AWS local no Kubernetes

Para trocar de modo, rode um `helm upgrade`. Use `--reset-then-reuse-values`: o `--reuse-values` ignora valores novos do chart.

```bash
helm upgrade fiap-games . --reset-then-reuse-values \
  --set global.notifications.processor=lambda \
  --set global.aws.local.enabled=true
kubectl -n fiap-games wait --for=condition=ready pod --all --timeout=240s
EXPECT_NOTIFICATIONS=lambda-local scripts/smoke.sh http://localhost:30080     # 52 checagens
```

Entram quatro pods: `sqs-bridge`, `elasticmq`, `dynamodb-local` e `notifications-function-local` (18 no total). O runner cria sozinho a fila, a fila de mensagens mortas (DLQ) e as duas tabelas, e passa cada lote de até 10 mensagens para a função, como o Lambda faz. Uma mensagem que a função não consegue tratar volta para a fila e, depois de 5 tentativas, vai para a DLQ.

Os valores ficam em `values.yaml`, em `global.aws.local`:

| Chave | Padrão | Uso |
|---|---|---|
| `enabled` | `false` | liga a AWS local |
| `queueName` | `fiap-notifications` | fila de trabalho (a DLQ é `<nome>-dlq`) |
| `notificationsTable` | `fiap-notifications` | tabela de notificações |
| `userProjectionsTable` | `fiap-user-projections` | tabela de projeção de usuários |
| `sqsUrl` | `http://elasticmq:9324` | endpoint do SQS local |
| `dynamoUrl` | `http://dynamodb-local:8000` | endpoint do DynamoDB local |

As imagens estão em `awsLocal.*` (`elasticmqImage`, `dynamodbImage`, `runnerImage`). A pilha local sobe sempre que `global.aws.local.enabled=true`, qualquer que seja o processador, e pode conviver com `global.aws.queueUrl`, `global.aws.notificationsTable` e `aws.*` (AWS real). Com as duas configuradas, `global.notifications.lambdaTarget` escolhe para qual delas o `sqs-bridge` envia (`local` exige `global.aws.local.enabled=true`).

O runner é configurado por variáveis de ambiente, que o chart e o Compose já preenchem:

| Variável | Uso |
|---|---|
| `SQS_ENDPOINT`, `DYNAMODB_ENDPOINT` | endpoints dos emuladores (obrigatórias) |
| `NOTIFICATIONS_TABLE`, `USER_PROJECTIONS_TABLE` | nomes das tabelas (obrigatórias) |
| `SQS_QUEUE_NAME`, `SQS_DLQ_NAME` | nomes das filas (padrão `fiap-notifications` e `fiap-notifications-dlq`) |
| `SQS_VISIBILITY_TIMEOUT` | segundos até uma mensagem com falha voltar à fila (padrão 10) |
| `EMAIL_PROVIDER` | `console` (padrão, o e-mail só vai para o log) ou `resend` |
| `NOTIFICATION_SOURCE` | valor gravado em `source` (padrão `lambda-local` no runner) |

### AWS local no Docker Compose

```bash
cd orchestration/compose
make local-aws      # sobe o sistema e o perfil local-aws, com NOTIFICATIONS_PROCESSOR=lambda
```

Para usar `both`, defina `NOTIFICATIONS_PROCESSOR=both` antes do comando e confira com `EXPECT_NOTIFICATIONS=both-local`.

No Compose, o destino do `sqs-bridge` é dado por `SQS_QUEUE_URL` (e `SQS_SERVICE_URL`, para o emulador). O `make local-aws` exporta esses valores para o ElasticMQ, mais `DYNAMO_LOCAL_URL`, `DYNAMO_LOCAL_TABLE` e `NOTIFICATIONS_LAMBDA_TARGET=local`; as duas últimas fazem a aba *Lambda local* ler o DynamoDB Local e ficar marcada como a que recebe. Para listar também a AWS real, preencha no `compose/.env` `NOTIFICATIONS_TABLE`, `AWS_REGION` e as chaves `READER_AWS_*`: a aba *AWS Lambda* passa a ler a tabela real, como história, enquanto as novas continuam indo para o ElasticMQ.

### Lambda na AWS

Implante a função, crie as duas chaves de acesso e passe os valores ao chart: o passo a passo está em [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md). Depois, `EXPECT_NOTIFICATIONS=lambda scripts/smoke.sh http://localhost:30080` confere a cadeia (esse é o gateway do k3s; no Compose, `http://localhost`). No Compose, as mesmas informações vão no `compose/.env` (`SQS_QUEUE_URL`, `NOTIFICATIONS_TABLE`, `AWS_REGION` e as chaves `BRIDGE_AWS_*` e `READER_AWS_*`; veja o `.env.example`) e o comando é `docker compose --profile aws up -d`.

### Voltar ao modo padrão

```bash
helm upgrade fiap-games . --reset-then-reuse-values --set global.notifications.processor=local
```

O `EXPECT_NOTIFICATIONS` do `smoke.sh` confere o modo escolhido: `local`, `lambda` (AWS real), `lambda-local` (AWS local), `both` (`local` + `lambda`) ou `both-local` (`local` + `lambda-local`).

## 6. Percorrer o sistema

```bash
BASE=http://localhost        # no k3s: BASE=http://localhost:30080
```

### Pelo navegador

Abra `$BASE`.

1. Entre com uma conta semeada (`admin@fiapgames.local` ou `player@fiapgames.local`; as senhas estão em `secrets.local.yaml`, chaves `admin` e `player`, para o Helm, ou em `compose/.env`, `ADMIN_PASSWORD` e `PLAYER_PASSWORD`, para o Compose; o e-mail inclui o `.local`) ou cadastre-se. O botão de login com Google só aparece quando `Google:ClientId` está configurado.
2. Adicione jogos ao carrinho e revise em `/cart`, ou use **Comprar agora**. Os dois caminhos passam por `/checkout`, que mostra cada item e o total em BRL e USD.
3. Acompanhe o pedido. O status vai de `Pending` a `Paid` ou `Failed` em tempo real (Server-Sent Events), e um QR code PIX aparece quando há um gateway PIX real.
4. Avalie um jogo em `/catalog/:id`: de 1 a 5 estrelas e um comentário. A avaliação mostra o autor e o selo *Comprou este jogo* ou *Não comprou este jogo*. O catálogo ordena por nota e filtra por nota mínima.
5. Como admin, explore a lista de pedidos (com detalhe por pedido), *Eventos do Sistema* (`/admin/events`, com as abas *Eventos gerais* e *Notificações*, filtros e o payload JSON de cada linha), *Gerenciar Jogos* (`/admin/games`), a moderação de avaliações (pede critério e motivo) e *Saúde do Sistema* (`/admin/system`).
6. Alterne o idioma no cabeçalho. Em português os preços aparecem em BRL; em inglês, em USD convertido pela cotação ao vivo (e em BRL se a cotação estiver fora do ar). Carrinho, checkout e pedido mostram as duas moedas.
7. Em *Eventos do Sistema* → *Notificações*, há uma sub-aba por fonte: *Processamento local*, *Lambda local* e *AWS Lambda* (`/admin/events?tab=notifications&source=local|lambda-local|lambda`). Cada uma lista só a sua fonte; uma que não pode ser lida explica o motivo e o que verificar (tabela abaixo). A aba que recebe as novas notificações no modo atual abre primeiro, e uma fonte que só tem histórico avisa. Troque o modo (passo 5), faça uma nova compra e compare as abas.
8. Abra o Grafana em `$BASE/grafana` (usuário `admin`; a senha é a `monitoring.grafana.adminPassword` do `secrets.local.yaml`, ou o `GRAFANA_ADMIN_PASSWORD` do `compose/.env`). Quatro painéis já vêm prontos: *HTTP* (tráfego e latência de `users-api` e `catalog-api`), *Gateway (Kong)* (todas as rotas e o que o Kong recusa), *Runtime (.NET)* (CPU, memória, GC e threads) e *Business* (logins, pedidos, pagamentos, notificações, cache e avaliações). Eles ficam parados sem uso: faça uma compra pelo navegador ou rode `scripts/smoke.sh` e os números sobem em até 5 s. Veja [Observabilidade](../features/observabilidade.md).
9. O Prometheus não passa pelo gateway, então não há URL pública. No k3s, abra um túnel e acesse `http://localhost:9090` (a página `/targets` mostra os seis alvos, todos `UP`):

   ```bash
   kubectl --kubeconfig <arquivo do k3s> -n fiap-games port-forward svc/prometheus 9090:9090
   ```

   O túnel vale enquanto o comando estiver rodando. No Compose o Prometheus não publica porta: consulte as métricas pelo Grafana (*Explore*, fonte *Prometheus*) ou com `docker compose exec prometheus wget -q -O- http://localhost:9090/api/v1/targets`.

### O que a aba de uma fonte indisponível diz

Cada sub-aba mostra o estado da fonte (um ponto verde, cinza ou vermelho) e, se ela não pode ser lida, o motivo (`reason`) e o que verificar:

| Motivo | Quando acontece | O que verificar |
|---|---|---|
| `not-configured` | a instalação não tem os valores da fonte | Lambda local: `global.aws.local.enabled=true` (Compose: `make local-aws`). AWS Lambda: `global.aws.notificationsTable` e `aws.reader.*`. Processamento local: valores `postgres.*` e o secret `postgres-credentials` |
| `unreachable` | sem resposta em 3 s | pods `postgres`, `dynamodb-local`, `elasticmq`, `notifications-function-local` (`kubectl -n fiap-games get pods`); na AWS, rede de saída do cluster e região `us-east-2` |
| `access-denied` | credenciais recusadas | `aws.reader.*` e a permissão `dynamodb:Query` do usuário reader; senha do role de notificações; depois, `rollout restart` do `notifications-api` |
| `table-missing` | a tabela ou o schema não existe | o runner cria a tabela ao subir (o pod só fica pronto depois); o deploy do stack na AWS; os logs do `notifications-api` para as migrações |
| `error` | outro erro | logs do `notifications-api` |

A mesma informação está em `GET /api/notifications/admin/sources` (campos `state`, `reason`, `detail` e `processing`), e `scripts/smoke.sh` confere as três fontes no passo *Notification sources*.

### Ver as notificações processadas pela função

Com `processor=lambda` na AWS local, três pontos mostram o que aconteceu:

```bash
# logs do runner: cada mensagem tratada e o e-mail simulado
kubectl -n fiap-games logs deploy/notifications-function-local -f      # Compose: docker compose logs -f notifications-function-local

# as linhas gravadas, pela API (como admin; veja o login abaixo)
curl -s "$BASE/api/notifications/admin" -H "Authorization: Bearer $ADMIN_TOKEN" | jq '.items[] | {type, source, recipient}'

# o DynamoDB local, direto (qualquer credencial serve)
kubectl -n fiap-games port-forward svc/dynamodb-local 8000:8000 &
AWS_ACCESS_KEY_ID=local AWS_SECRET_ACCESS_KEY=local aws dynamodb scan \
  --endpoint-url http://localhost:8000 --region us-east-2 --table-name fiap-notifications
```

Na AWS real, os mesmos dados estão nos CloudWatch Logs da função e no DynamoDB.

### Pelo terminal

Os comandos abaixo repetem o fluxo direto pela API. Servem para ver o que cada tela dispara e para o que a interface não mostra, como a trilha de auditoria completa.

#### Contas e login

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

#### Catálogo e compra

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

#### Admin e trilha de auditoria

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

## 7. Testes automatizados

```bash
cd orchestration
scripts/test-all.sh        # os oito projetos .NET, com cobertura
```

Só precisa de Docker: o SDK do .NET roda num contêiner e o Testcontainers sobe Postgres, MongoDB, DynamoDB Local e ElasticMQ reais. Sem Docker, os testes de integração são pulados com uma mensagem. Números e escopo em [`TEST_COVERAGE.md`](../test-coverage/TEST_COVERAGE.md).

Cada repositório de backend e o frontend também rodam sozinhos pelo próprio `docker-compose.yml`; o `README` de cada um traz o comando.

## 8. Encerrar

```bash
helm uninstall fiap-games
kubectl delete pvc -n fiap-games --all        # apaga também os dados do Postgres
kind delete cluster --name fiap-games         # se usou o kind
/usr/local/bin/k3s-uninstall.sh               # se usou o k3s
cd orchestration/compose && make down         # Compose (make clean apaga os dados)
sam delete --stack-name fiap-games-notifications   # só se implantou a Lambda; apague também as chaves de acesso no IAM
```

## Solução de problemas

| Sintoma | Causa e saída |
|---|---|
| Um pod reinicia uma vez na instalação | Quase sempre é o RabbitMQ ainda subindo (o MassTransit reconecta sozinho). Confirme com `kubectl logs -p` |
| `helm install` reclama de chart archive faltando, ou `helm dependency update` não acha `../users-api/k8s` | Rode `helm dependency update` em `orchestration/` e confirme que os repositórios estão clonados ao lado dele (passo 1) |
| `helm install` falha listando segredos ausentes | Rode `scripts/gen-secrets.sh` e passe `-f secrets.local.yaml` |
| `curl $BASE/...` dá connection refused | O Kong ainda não está pronto (`kubectl get pods -n fiap-games -l app=kong`). No k3s a URL é `http://localhost:30080`; no kind, o cluster precisa ter sido criado com `kind/cluster-config.yaml` |
| No k3s, os pods ficam sem resposta (`no route to host`) | O Cloudflare WARP está conectado: `warp-cli disconnect` |
| O Grafana abre com "Unable to find application file" (`?chunkNotFound=true` na URL) logo depois do login, e o Kong registra `403` nos arquivos de `/grafana/public/build/` | O Grafana 13 recusa (`403 origin not allowed`) toda requisição com cookie de sessão cujo `Origin` não bata com o `Host` que ele recebe. A rota do Grafana no Kong usa `preserve_host: true` para repassar o `Host` do navegador. Numa instalação anterior a essa regra: `helm upgrade fiap-games . --reuse-values` e `kubectl -n fiap-games rollout restart deploy/kong` (o Kong só relê a configuração ao reiniciar). Detalhes em [`DEPLOY_VERIFICATION.md`](../technical-assessment/DEPLOY_VERIFICATION.md) |
| `postgres` ou `mongo` em crash-loop com `could not signal for checkpoint: Permission denied`, ou um serviço .NET que reinicia sozinho com `Exit Code: 139` (`kubectl -n fiap-games describe pod`) | Instale com `--set global.appArmorUnconfined=true` (passo 3); num cluster já instalado, `helm upgrade fiap-games . --reset-then-reuse-values --set global.appArmorUnconfined=true`. Confirme no kernel: `journalctl -k | grep -E 'apparmor="DENIED"|general protection'` |
| `notifications-api` em `CreateContainerConfigError` depois de um `helm upgrade` | O `--reuse-values` ignora valores novos. Use `--reset-then-reuse-values` |
| `notifications-api` não conecta no Postgres (`password authentication failed` para `notifications_role`) | O role só é criado na primeira subida do banco. Recrie o volume do Postgres |
| `helm upgrade` falha com `lambdaTarget=local` | O alvo `local` exige `global.aws.local.enabled=true` |
| Troquei o modo ou os valores da AWS e as notificações continuam indo para o lugar antigo | ConfigMap e Secret mudados não reiniciam os pods: `kubectl -n fiap-games rollout restart deploy/sqs-bridge deploy/notifications-api` |
| A aba *Lambda local* ficou vazia | Ela lista o que a Lambda local processou. Os dados ficam no volume `dynamodb-local-data` e sobrevivem a reiniciar o pod; só se perdem se o volume for apagado (`helm uninstall`, `kubectl delete pvc`). Com o `lambdaTarget=aws` nada novo entra nela: troque para `local` para gerar registros |
| No modo `lambda`, nenhuma notificação aparece | Veja o runner (`kubectl logs deploy/notifications-function-local`), o `sqs-bridge` e a DLQ. Na AWS, os CloudWatch Logs da função |
| Mudei o código de um serviço e a tela não mudou | A imagem em uso é a do GHCR. Publique (o CI constrói) e rode `kubectl -n fiap-games rollout restart deploy/users-api` (ou o serviço que mudou). No k3s, para testar uma imagem local: `docker save ghcr.io/tc2-fiap/users-api:local-test \| sudo k3s ctr images import -` com `--set users-api.image.tag=local-test --set users-api.image.pullPolicy=Never` |
| `ImagePullBackOff` com `denied` que persiste por vários minutos | O pacote no GHCR ficou privado (GitHub → Packages → Change visibility → Public) ou o cluster não alcança `ghcr.io` |
| `sam build` falha com `No dotnet cli executable found!` | Use `make build` em `notifications-function` (publica num contêiner) e depois `sam deploy` |
| `explicit deny in a service control policy` na AWS | O serviço não está liberado para a conta nessa região. Rode a sonda em outras regiões (seção "Perfil e região da AWS" do [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md)) e use uma com `0 bloqueado(s)` |
| `/admin/system` mostra `sha` e `buildTime` como `unknown` | A imagem foi construída sem o `.git` no contexto. Confira o job de build daquele repositório no CI |
| O botão do Google não aparece | Esperado sem `Google:ClientId`: `GET /api/users/config` informa `googleSignInEnabled: false` |
| Nenhum e-mail chega com `EmailProvider=resend` | Quem envia depende do `processor`: `local` é o `notifications-api`; `lambda` é a função. Uma `ResendApiKey` inválida marca a notificação como `Failed` |
| Preços em BRL mesmo com a interface em inglês | As duas fontes de cotação estão fora do ar (`GET /api/quotations/usd-brl` devolve `409`); o frontend volta ao BRL de propósito |
| `POST /api/orders` devolve `409` para um jogo que você acha que não tem | Há um item `Pending` ou `Paid` desse jogo. Só um pedido `Failed` libera uma nova tentativa |
| `kind create cluster` para em "Preparing nodes" | Veja o [relatório](../technical-assessment/KIND_STARTUP_FAILURE.md); k3s e Compose são alternativas |
