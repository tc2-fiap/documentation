> **Fase 3 (atual).** Este guia sobe o sistema da Fase 3: pelo `kind`, k3s, minikube ou Docker Compose, com a escolha de quem processa as notificações. O guia da **Fase 2**, que só conhecia o `kind`, está congelado em [`../phase-2/getting-started/GETTING_STARTED.md`](../phase-2/getting-started/GETTING_STARTED.md).

# Primeiros Passos

Suba todo o sistema distribuído localmente, verifique se está saudável e percorra uma compra completa — incluindo a trilha de auditoria de admin e as notificações — pelo navegador e pela linha de comando.

Para entender a arquitetura, veja [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) (e a evolução da Fase 2 para a Fase 3 em [`evolution-phase-2-to-3.md`](../diagrams/evolution-phase-2-to-3.md)). Para entender por que ela tem essa forma, veja [`notes.md`](../spec/notes.md) (em inglês).

## Pré-requisitos

Em todos os caminhos:

- **Docker**.
- **jq** e **curl** — usados no passo a passo para manter tokens fora do seu histórico do shell de forma visível; não são exigidos pelo sistema em si.
- **Acesso de saída à internet para `ghcr.io`** — a imagem de cada serviço é puxada do GHCR no momento da instalação (veja o [passo 3](#3-as-imagens-são-puxadas-automaticamente)); o cluster já precisa de acesso parecido ao Docker Hub para `postgres`/`rabbitmq`.

Para rodar em Kubernetes (todos os caminhos, menos o Docker Compose): **kubectl** e **Helm** (v3.14 ou mais novo — o guia usa `--reset-then-reuse-values`), e o cluster do caminho que você escolher no [passo 2](#2-escolher-como-subir).

Necessário só para rodar um único serviço isolado: **.NET 10 SDK**, **Node 22+** e **Docker Compose** (veja o `README.md` daquele repositório). A parte da AWS (notificações por Lambda) é **opcional** e tem o [passo a passo próprio](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md): conta AWS, AWS CLI e SAM CLI.

## 1. Clonar os repositórios

O projeto tem dez repositórios de código independentes no GitHub, sob [`github.com/tc2-fiap`](https://github.com/tc2-fiap) — veja [`../README.md`](../README.md) para a visão completa e o que cada um possui. Para rodar o sistema em si são necessários nove: os seis serviços de backend, o `sqs-bridge`, o `frontend` e o `orchestration`. O `notifications-function` (a Lambda) só importa se você for implantar a parte AWS; o `documentation` (este repositório) e o `base-project` (o monólito de referência, à parte) não fazem parte do sistema em execução.

O chart Helm do `orchestration` espera que os outros oito estejam como **diretórios irmãos** no disco — as dependências do seu `Chart.yaml` são caminhos relativos literais (`file://../users-api/k8s`, e assim por diante), não uma busca em um registro. Clone todos em um diretório pai vazio, com os nomes de pasta que o `git clone` já usa:

```bash
mkdir fiap-games && cd fiap-games
for repo in users-api catalog-api orders-api payments-api notifications-api platform-api sqs-bridge frontend orchestration; do
  git clone https://github.com/tc2-fiap/$repo.git
done
```

Todo comando a partir daqui roda a partir desse diretório pai, a menos que um passo diga o contrário.

## 2. Escolher como subir

O chart não depende de um cluster específico. Escolha **um** caminho:

| Caminho | Quando usar | Estado nesta máquina de desenvolvimento |
|---|---|---|
| **k3s** | um Kubernetes de verdade, como serviço do host | **verificado**: sistema inteiro, smoke completo (42 checagens), NetworkPolicies aplicadas |
| **Docker Compose** | sem Kubernetes, o mais simples | **verificado** com as 21 checagens do sistema base (as 21 das avaliações exigem as imagens publicadas com elas); não cobre probes, `securityContext`, NetworkPolicies nem o `platform-api` |
| **kind** | o caminho original da Fase 2 | **instável**: funcionou numa janela e falha de forma intermitente, sem causa identificada ([relatório](../technical-assessment/KIND_STARTUP_FAILURE.md)) |
| **minikube** | outro cluster local | **não testado** aqui; a receita está no README do `orchestration` |

As receitas completas de cada um estão em [`orchestration/README.md`](https://github.com/tc2-fiap/orchestration) ("Rodando em um cluster que não seja o kind" e "Rodando sem Kubernetes"). Abaixo, o essencial, e o que mudou em relação à Fase 2.

### k3s

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--write-kubeconfig-mode 644" sh -     # precisa de sudo
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl get nodes                                                                        # espere Ready
```

O k3s instala o Traefik, que ocupa a porta 80; por isso, aqui, o gateway é publicado como `nodePort` e alcançado em **`http://localhost:30080`** (a variante com `--disable traefik` e `kong.expose.mode=loadBalancer`, em `http://localhost`, está no README do `orchestration` e **não foi verificada**). O k3s aplica `NetworkPolicy` por conta própria: não há passo de Calico. Dois cuidados que nesta máquina foram necessários:

- **AppArmor empilhado** (Ubuntu 26.04, kernel 7.0): `postgres` e `mongo` entram em crash-loop com `could not signal for checkpoint: Permission denied`, porque um processo do contêiner não consegue sinalizar outro. Instale com `--set global.appArmorUnconfined=true` (roda só esses dois pods sem o perfil). Teste o seu host: `kubectl run t --image=alpine --rm -it --restart=Never -- sh -c 'sleep 9 & kill $!'`.
- **Cloudflare WARP**: se estiver **conectado**, ele joga o tráfego para a rede dos pods (`10.42.0.0/16`) dentro do túnel dele e os pods param de responder (`no route to host`). Desconecte: `warp-cli disconnect`.

### Docker Compose

```bash
cd orchestration/compose
make up        # gera a configuração e sobe tudo → http://localhost  (e /grafana)
make smoke
make down      # para, mantém os dados   |   make clean  # para e apaga os dados
```

### kind (o original da Fase 2)

```bash
kind create cluster --config orchestration/kind/cluster-config.yaml
```

Cria um cluster de um nó chamado `fiap-games`, com as portas 80/443 do host mapeadas e o label `ingress-ready` (para o Kong se ligar a elas) e **sem o CNI padrão** (o `kindnet` ignora `NetworkPolicy`), então o nó fica `NotReady` até você instalar o Calico — veja a entrada 16 de [`discovers/DISCOVERIES.md`](../discovers/DISCOVERIES.md):

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/v1_crd_projectcalico_org.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.32.2/manifests/custom-resources.yaml
kubectl wait --for=condition=ready pod -l k8s-app=calico-node -n calico-system --timeout=180s
kubectl get nodes        # espere Ready
```

O CIDR de pods do `custom-resources.yaml` (`192.168.0.0/16`) precisa bater com o `networking.podSubnet` do `cluster-config.yaml`; os dois já batem. Se o `kind create` falhar em "Preparing nodes", é o problema do relatório acima: use k3s ou Compose.

### minikube

`minikube start --cni=calico` e `--set kong.expose.mode=nodePort` — receita completa no README do `orchestration`. **Nunca foi executado** neste projeto.

## 3. As imagens são puxadas automaticamente

Nada para construir. O `k8s/values.yaml` de cada serviço já aponta para `ghcr.io/tc2-fiap/<nome>:latest` com `imagePullPolicy: Always` — o CI publica uma imagem nova ali a cada commit na `main` de cada repositório (job `docker-build-and-push` no próprio `.github/workflows/ci.yml` daquele repo). O `helm install` do próximo passo puxa as imagens direto do GHCR, do mesmo jeito que já puxa as imagens de `postgres`/`rabbitmq` do Docker Hub — sem build local de Dockerfile, sem `kind load docker-image`.

Isso significa que o cluster precisa de acesso de saída à internet para `ghcr.io` (o mesmo tipo de acesso que já é necessário para chegar ao Docker Hub em busca de `postgres`/`rabbitmq`, não uma nova categoria de dependência) e, como a tag é flutuante e a política é `Always`, cada (re)início de pod busca de novo o que estiver atualmente na `main` daquele serviço — não existe aqui o atalho "já carregada, pode pular" que `postgres`/`rabbitmq` têm com `IfNotPresent`.

Um `helm install` do zero dispara essas buscas (uma por serviço) de uma vez, sem autenticação (os pacotes são públicos, não há credencial envolvida) — o endpoint de token para pull anônimo do GHCR já foi observado respondendo a uma rajada dessas com um `denied` transitório em uma ou duas imagens, indistinguível à primeira vista de um erro de permissão de verdade. Isso se resolve sozinho: o kubelet tenta de novo o pull com backoff, então um pod que aparece rapidamente como `ImagePullBackOff` logo depois da instalação e se recupera em um minuto ou dois não é um problema real — só trate como um se continuar falhando vários minutos depois (veja a tabela de Solução de problemas abaixo para esse caso).

Todo `GET /version` (backends) e a linha do frontend em `AdminSystemHealthPage` mostram o commit exato de onde aquela imagem puxada foi construída — cada Dockerfile calcula isso sozinho (`git rev-parse HEAD` no momento do build, gravado em `/build-info.json`) em vez de receber isso de fora, então o que aparece ali é sempre o que o GHCR publicou mais recentemente para a `main` daquele serviço.

### Segredos (obrigatório antes do primeiro `helm install`)

O repositório não traz nenhuma senha nem chave (`notes.md` 111). Gere-as uma vez:

```bash
cd orchestration
scripts/gen-secrets.sh            # escreve secrets.local.yaml (modo 600, fora do git)
# opcional: scripts/gen-secrets.sh --tls   (também um certificado autoassinado para o Kong; use com kong.tls.enabled=true)
```

e instale com ele: `helm install fiap-games . -f secrets.local.yaml` (some às opções de cada cluster abaixo). Sem esse arquivo o `helm install` falha listando o que falta. No Compose, `make up` gera o `compose/.env` na primeira vez. As senhas (Admin e Player semeados, banco, Grafana) ficam nesses arquivos; `smoke.sh` e `security-test.sh` os leem sozinhos. Guarde o arquivo: é a única cópia, e `--force` troca todas as senhas, o que exige apagar os volumes do banco.

## 4. Instalar o sistema

(No Docker Compose, o `make up` do passo 2 já fez isto: pule para o [passo 5](#5-verificar).)

```bash
cd orchestration
helm dependency update

# kind:
helm install fiap-games .

# k3s (gateway em http://localhost:30080; o AppArmor e o WARP estão no passo 2):
helm install fiap-games . --set kong.expose.mode=nodePort --set global.appArmorUnconfined=true
```

`helm dependency update` é obrigatório depois de clonar (ou depois de qualquer alteração em um subchart) — é o que efetivamente resolve as oito dependências `file://../*/k8s` do `Chart.yaml` em `charts/*.tgz` para o Helm instalar.

Isso sobe **14 pods** com o processador de notificações padrão (`local`): Postgres, RabbitMQ, MongoDB, Redis, Prometheus, Grafana, o API Gateway Kong, os seis serviços de backend sempre ligados (users, catalog, orders, payments, notifications, platform) e o frontend, todos no namespace `fiap-games`, todos acessados pelo único gateway em `http://localhost`.

## 5. Verificar

```bash
kubectl get pods -n fiap-games
```

Espere 14 pods (15 com o caminho da Lambda, `global.notifications.processor=lambda` ou `both` — ver `orchestration/README.md`), todos `Running`, todos com `RESTARTS` em `0`. Um reinício aqui quase sempre significa que um serviço iniciou antes do Postgres ou do RabbitMQ estarem prontos — todo serviço com banco carrega um init container `wait-for-postgres` justamente para evitar isso, então um reinício é um sinal real que vale investigar, não algo transitório para simplesmente tentar de novo. O `platform-api` não tem banco de dados, então não tem esse init container nem esse modo de falha.

```bash
kubectl wait --namespace fiap-games --for=condition=ready pod --all --timeout=180s
```

Isolamento de schema, confirmado diretamente contra o Postgres — isto deve ser **recusado**:

```bash
kubectl exec -n fiap-games deploy/postgres -- \
  psql -U orders_role -d fiap_games -c "SELECT * FROM users.\"Users\";"
# ERROR: permission denied for schema users
```

O teste de fumaça faz a verificação de ponta a ponta de uma vez (regras de JWT do gateway, catálogo e cache Redis, avaliações no MongoDB, Prometheus e Grafana, e uma compra que precisa atravessar o RabbitMQ e terminar `Paid`). Ele só precisa de `bash` e `curl`:

```bash
cd orchestration
scripts/smoke.sh http://localhost:30080     # k3s; no kind e no Compose a URL é http://localhost
# esperado: RESULT: 42 passed, 0 failed (21 do sistema base e 21 das avaliações)
```

### 5.1 Escolher quem processa as notificações

Uma única configuração, `global.notifications.processor`, decide quem trata as notificações de boas-vindas e de compra (a variável `Notifications__Processor` do `notifications-api`). Detalhes e diagrama em [`notification-modes.md`](../diagrams/notification-modes.md).

| Valor | Quem processa | Pods | Precisa de AWS |
|---|---|---|---|
| `local` (padrão) | o próprio `notifications-api`, que grava no Postgres | 14 | não |
| `lambda` | a AWS Lambda (via `sqs-bridge` e SQS), que grava no DynamoDB | 15 | sim |
| `both` | os dois, então cada evento gera duas notificações | 15 | sim |

Toda notificação tem um **`source`** (`local` ou `lambda`); no admin ele aparece como o selo **"Processado por"** e como um filtro em *Eventos do sistema*, e no detalhe de cada pedido.

Trocar de modo é outro `helm upgrade` com outro valor. Use `--reset-then-reuse-values` (não `--reuse-values`, que ignora valores novos do chart):

```bash
helm upgrade fiap-games . --kubeconfig <seu kubeconfig> --reset-then-reuse-values \
  --set global.notifications.processor=local          # o padrão
```

Para `lambda` ou `both` é preciso antes implantar a Lambda e passar os valores dela (fila, tabela e as duas chaves de acesso): o passo a passo, em ordem, com o que deu errado no caminho (a região da conta, entre outros), está em [`AWS_DEPLOY_WALKTHROUGH`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md). Para conferir o modo escolhido:

```bash
EXPECT_NOTIFICATIONS=local|lambda|both scripts/smoke.sh <url do gateway>   # 44 checagens (46 em both)
```

> **Cluster criado antes do fluxo local voltar:** o script de init do Postgres só roda na primeira subida do banco, então o role `notifications` não existe. Recrie o volume do Postgres ou crie o role à mão (os mesmos comandos de `orchestration/templates/postgres/configmap-init.yaml`).

(A senha do role está em `orchestration/secrets.local.yaml` (`postgres.roles.<serviço>.password`); o `psql` dentro do pod usa o socket local, então não pede senha.)

## 6. Passo a passo de demonstração

Tudo abaixo passa pela única URL base do gateway — sem port-forward, sem hostname por serviço.

```bash
BASE=http://localhost        # no k3s: BASE=http://localhost:30080
```

### Pelo navegador

```bash
open http://localhost   # (no k3s, http://localhost:30080) ou apenas navegue até lá
```

1. Cadastre-se ou faça login com uma das contas semeadas (contas semeadas `admin@fiapgames.local` e `player@fiapgames.local`; as senhas são geradas na instalação, veja a seção "Segredos") — Admin, pra ver as telas de admin direto, ou Player, pra pular o cadastro. Um botão de login com Google aparece automaticamente só se `Google:ClientId` estiver configurado (`notes.md` 28).
2. Adicione um ou mais jogos ao carrinho a partir do catálogo e revise em `/cart`, ou use `Comprar agora` direto em um único jogo.
3. Confirme em `/checkout` — dos dois jeitos você chega na mesma página, antes de qualquer pedido ser de fato criado: uma revisão item a item (capa, título, gênero/plataforma de cada jogo) e o total em BRL e em USD.
4. Acompanhe a página do pedido: os mesmos itens, uma caixa de status do pedido e do pagamento, o total, e — se um gateway PIX real estiver configurado — um QR code para escanear. A transição `Pending` → `Paid`/`Failed` aparece no instante em que acontece, entregue por uma conexão Server-Sent Events em vez de consultada por polling (`notes.md` 53).
5. Logado como o admin semeado, explore os quatro links de navegação: a visão de todos os pedidos (com página de detalhe por pedido), "Eventos do Sistema" (`/admin/events` — filtros em dropdown por origem, tipo e categoria, intervalo de datas, payload JSON bruto expansível em cada linha), "Gerenciar Jogos" (`/admin/games` — tabela filtrável com Editar, Excluir e um botão "Criar jogo") e "Saúde do Sistema" (`/admin/system` — pods ao vivo e o `/version` de cada serviço).
6. Alterne o idioma no cabeçalho (EN/PT, visível mesmo antes de fazer login). Português sempre mostra o BRL nativo (ex.: `R$ 29,99`); inglês converte todo preço do catálogo para o equivalente em USD usando a cotação ao vivo, voltando para BRL se a cotação estiver indisponível — nunca um preço em branco ou quebrado. O carrinho, o checkout e a página do pedido sempre mostram as duas moedas juntas, independente da alternância. A escolha de idioma persiste entre recarregamentos (`notes.md` 35, 36, 39).
7. **Avalie um jogo**: clique no título de um jogo no catálogo para abrir a página dele (`/catalog/:id`), dê de 1 a 5 estrelas e escreva um comentário; edite ou apague depois. A **sua avaliação aparece em primeiro lugar** na lista, com **Editar** e **Apagar**. Cada avaliação mostra o nome do autor (primeiro nome e inicial) e um selo **Comprou este jogo** / **Não comprou este jogo**, que passa para *comprou* se você comprar o jogo depois de avaliar. A média aparece nos cards do catálogo, que também podem ser **ordenados por avaliação** (melhores ou piores primeiro) e **filtrados por nota mínima**. Como admin, o botão *Remover (moderação)* pede um critério e um motivo; o autor vê os dois e não consegue mais editar a avaliação, e você pode *Restaurar*. A média do jogo se atualiza um instante depois de salvar (é recalculada por um evento).
8. Veja **quem processou cada notificação**: em *Eventos do Sistema*, cada linha de notificação tem um selo (**Local (cluster)** ou **AWS Lambda**) ao lado do tipo e há o filtro **"Processado por"**; o detalhe de cada pedido mostra o mesmo selo ao lado do status da notificação. Com o padrão `local`, tudo aparece como *Local (cluster)*; troque o processador (passo 5.1) e faça uma nova compra para ver a outra origem.

### Pelo terminal

O restante desta seção repete o mesmo fluxo direto pela API (`curl`), chamada a chamada — útil pra ver exatamente o que cada tela dispara por trás dos panos, e para o que a UI não expõe (a trilha de auditoria completa, a listagem de pods).

#### Cadastrar e fazer login

`POST /api/users/register` — e a página `/register` do frontend por trás dele — sempre cria uma conta com a role `Player`; não existe um jeito de se auto-cadastrar como `Admin`. A única forma de conseguir uma conta Admin é já ter uma e promover outra pessoa via `PUT /api/users/{id}/role` (admin-only) — por isso o `users-api` já semeia uma conta Admin (e, por conveniência, uma Player) na primeira subida:

| Conta | Email | Senha | Role |
|---|---|---|---|
| Admin | `admin@fiapgames.local` | `$ADMIN_PASSWORD` (gerada) | `Admin` |
| Player | `player@fiapgames.local` | `$PLAYER_PASSWORD` (gerada) | `Player` |

(As senhas são geradas por `scripts/gen-secrets.sh` e ficam em `orchestration/secrets.local.yaml`, chaves `admin`/`player`; defina `ADMIN_PASSWORD` e `PLAYER_PASSWORD` no shell com esses valores para os comandos abaixo.)

Qualquer senha usada em `POST /api/users/register` precisa ter pelo menos 12 caracteres e conter uma letra maiúscula, uma minúscula, um dígito e um caractere especial; uma pequena lista de senhas fracas comuns (`password123`, `qwerty123` etc.) é recusada mesmo que satisfaça essas regras (`notes.md` 83). O login não tem essa checagem — ele aceita o hash que já está gravado, incluindo qualquer conta pré-existente criada sob a regra antiga, mais curta.

No navegador o login grava um cookie `HttpOnly` e a resposta não traz o token; o cabeçalho `X-Return-Token: true` nos comandos abaixo pede o token no corpo, só para o terminal (`notes.md` 111).

O caminho mais rápido é pular o cadastro e logar direto com a conta Player já semeada:

```bash
TOKEN=$(curl -s -X POST $BASE/api/users/login -H "Content-Type: application/json" -H 'X-Return-Token: true' -d '{
  "email": "player@fiapgames.local",
  "password": "'$PLAYER_PASSWORD'"
}' | jq -r '.accessToken')
```

Ou, para ver o próprio fluxo de cadastro (o e-mail de boas-vindas, `UserCreatedEvent` indo e voltando pelo RabbitMQ), registre uma conta nova e faça login com ela:

```bash
curl -s -X POST $BASE/api/users/register -H "Content-Type: application/json" -d '{
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "password": "CorrectHorse2026!Battery"
}' | jq

TOKEN=$(curl -s -X POST $BASE/api/users/login -H "Content-Type: application/json" -H 'X-Return-Token: true' -d '{
  "email": "ada@example.com",
  "password": "CorrectHorse2026!Battery"
}' | jq -r '.accessToken')
```

Acompanhe `kubectl logs -n fiap-games deploy/notifications-api -f` em outro terminal ao registrar — deve aparecer uma linha de log de e-mail de boas-vindas em um ou dois segundos (isso não acontece ao logar direto com a conta Player semeada, já que nenhum `UserCreatedEvent` novo é publicado nesse caso).

Daqui em diante, `$TOKEN` pode ser tanto o da conta Player semeada quanto o da conta recém-registrada — qualquer uma serve para o resto deste passo a passo.

#### Navegar no catálogo e comprar um jogo

O `catalog-api` se auto-semeia com 30 jogos (a maioria reais, com capas reais do Steam e preços realistas em BRL) na primeira vez que inicia contra um banco vazio, então já existe algo para navegar sem criar nada manualmente — inclusive um jogo fictício, "Corrupted Save: QA Edition", propositalmente precificado em `49.13` para sempre falhar no pagamento (veja a seção abaixo). No navegador isso passa por um carrinho e uma etapa de confirmação de checkout (veja [Pelo navegador](#pelo-navegador) acima); direto na API, uma única chamada cria o pedido:

```bash
curl -s $BASE/api/catalog -H "Authorization: Bearer $TOKEN" | jq
GAME_ID=$(curl -s $BASE/api/catalog -H "Authorization: Bearer $TOKEN" | jq -r '.items[0].id')

ORDER=$(curl -s -X POST $BASE/api/orders -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d "{\"gameIds\": [\"$GAME_ID\"]}")
echo $ORDER | jq
ORDER_ID=$(echo $ORDER | jq -r '.id')
```

Note que o corpo da requisição carrega apenas `gameIds` — uma lista, já que um único checkout pode gerar um pedido com vários jogos (um carrinho, no navegador) — e nunca um preço; o preço de cada item é lido do `catalog-api` e registrado como snapshot no pedido (`instructions.md` §6). Tente a mesma chamada `POST /api/orders` de novo com o mesmo `$GAME_ID` — agora ela retorna `409 Conflict` ("You already own or have a pending order for: `$GAME_ID`"), já que um usuário não pode possuir o mesmo jogo duas vezes. Isso é garantido de duas formas: uma checagem na aplicação, que gera essa mensagem amigável, e — a garantia de fato, à prova de corrida — um índice único parcial no próprio Postgres (`notes.md` 51, 52). De qualquer forma, isso só libera de novo se aquele pedido se resolver como `Failed`.

#### Observar o `Pending` virar `Paid`

```bash
watch -n1 "curl -s $BASE/api/orders/$ORDER_ID -H \"Authorization: Bearer $TOKEN\" | jq '.status'"
```

O gateway de pagamento simulado decide de forma determinística pelo preço, nunca aleatoriamente (`notes.md` 6) — um jogo com preço até `999.00`, que não termine em `.13`, é `Approved`; o pedido vira `Paid` dentro de `PAYMENT_PROCESSING_DELAY_SECONDS`. Uma vez `Paid`, ele aparece na biblioteca:

```bash
curl -s $BASE/api/library -H "Authorization: Bearer $TOKEN" | jq
```

Para ver uma compra rejeitada, compre um jogo com preço acima de `999.00`, ou cujo preço termine em `.13` — o pedido se resolve como `Failed` e nunca aparece na biblioteca. O seed já inclui um jogo pronto exatamente para isso: `"Corrupted Save: QA Edition"`, precificado em `49.13`.

#### Cotação em USD e o seu próprio checkout

```bash
curl -s $BASE/api/quotations/usd-brl -H "Authorization: Bearer $TOKEN" | jq
```

Retorna a cotação USD→BRL atual (Frankfurter, com fallback para ExchangeRate-API se estiver fora do ar), cacheada no servidor por uma hora — chame duas vezes e a segunda resposta é quase instantânea. É isso que o frontend usa para mostrar um preço equivalente em USD quando o idioma da interface está em inglês; todo preço no backend continua sendo um `decimal` em BRL de qualquer forma (`notes.md` 39).

```bash
curl -s $BASE/api/payments/checkout/$ORDER_ID -H "Authorization: Bearer $TOKEN" | jq
```

Diferente da rota admin-only `/api/payments/{orderId}` abaixo, esta rota é para o próprio dono do pedido — ela retorna o status do pagamento, o gateway, o preço e (só quando um gateway PIX real gerou um) um QR code e o código copia-e-cola, nunca o payload bruto completo do gateway. Com o gateway padrão `simulated`, `pixCopyPasteCode`/`pixQrCodeBase64` são ambos `null` — não há nada para escanear, o pedido apenas se resolve sozinho (`notes.md` 40).

#### Login de admin e a trilha de auditoria entre serviços

A conta Admin semeada (a mesma da tabela na seção "Cadastrar e fazer login" acima) pode ver os pedidos de todos os usuários e o ciclo de vida completo de qualquer um deles:

```bash
ADMIN_TOKEN=$(curl -s -X POST $BASE/api/users/login -H "Content-Type: application/json" -H 'X-Return-Token: true' -d '{
  "email": "admin@fiapgames.local",
  "password": "'$ADMIN_PASSWORD'"
}' | jq -r '.accessToken')

curl -s $BASE/api/orders/admin -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s $BASE/api/orders/$ORDER_ID/events -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s $BASE/api/payments/$ORDER_ID -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/notifications?orderId=$ORDER_ID" -H "Authorization: Bearer $ADMIN_TOKEN" | jq
```

Um admin também pode listar todo Pod do cluster — o único endpoint apoiado em RBAC do Kubernetes em vez do Postgres (`notes.md` 75):

```bash
curl -s $BASE/api/platform/admin/pods -H "Authorization: Bearer $ADMIN_TOKEN" | jq
```

Cada notificação traz também o campo **`source`** (`local` ou `lambda`), que diz quem a processou. As respostas de pagamentos e notificações incluem os payloads reais de request/response trocados com o gateway e o provedor de e-mail — JSON real, não um resumo, mesmo para o gateway simulado (entrada de trilha de auditoria do `notes.md`). Confirme que a fronteira se mantém — as mesmas quatro chamadas com `$TOKEN` (um usuário não-admin) em vez de `$ADMIN_TOKEN` devem retornar `403`.

As quatro chamadas acima são restritas a um pedido. Para navegar por todo evento/mensagem do sistema inteiro — cada `UserCreatedEvent` já publicado, cada evento do fluxo de compra, cada pagamento, cada notificação, não só de um pedido — use os endpoints "listar tudo" de todo o sistema (`notes.md` 43):

```bash
curl -s "$BASE/api/users/admin/events" -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/orders/admin/events" -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/payments/admin" -H "Authorization: Bearer $ADMIN_TOKEN" | jq
curl -s "$BASE/api/notifications/admin" -H "Authorization: Bearer $ADMIN_TOKEN" | jq
```

Cada um é paginado (`page`/`pageSize`, limitado a 100) e aceita filtros opcionais — um intervalo de datas `from`/`to` (UTC) nos quatro, além de `eventType` (users/orders), `status` (payments) e `type`/`status` (notifications). O `catalog-api` não tem um endpoint equivalente — ele não tem nenhum desses quatro endpoints "listar tudo", então não há o que listar (ele consome o `TokenRevokedEvent`, sem relação com isso — `notes.md` 84). A mesma verificação de fronteira `403` também se aplica aqui.

## 7. Encerrar o ambiente

```bash
helm uninstall fiap-games
kubectl delete pvc -n fiap-games --all   # também apaga os dados do Postgres — só se você quiser uma próxima instalação verdadeiramente limpa

kind delete cluster --name fiap-games     # se você usou o kind
/usr/local/bin/k3s-uninstall.sh           # se você usou o k3s (remove o k3s inteiro)
cd orchestration/compose && make down     # se você usou o Compose (make clean apaga os dados também)
sam delete --stack-name fiap-games-notifications   # só se você implantou a Lambda; apague também as duas chaves de acesso no IAM, para parar o custo
```

## Rodando os testes automatizados

```bash
cd orchestration
scripts/test-all.sh        # os oito projetos .NET: testes unitários e de integração, com cobertura (85,0%, 437 testes)
```

Só precisa de Docker: o SDK do .NET roda num contêiner e o Testcontainers sobe um Postgres, um MongoDB, um DynamoDB Local e um ElasticMQ de verdade (sem Docker os testes de integração são pulados com uma mensagem). Não precisa de cluster. Detalhes, números e o que não é coberto em [`TEST_COVERAGE.md`](../test-coverage/TEST_COVERAGE.md).

## Rodando um serviço isolado

Todo repositório de backend e o frontend também rodam sozinhos via seu próprio `docker-compose.yml`, independente do cluster — útil para um ciclo de desenvolvimento rápido em um único serviço. Veja o próprio `README.md` daquele repositório para o comando exato; cada um sobe apenas aquele serviço mais o Postgres (e o RabbitMQ, se ele publica ou consome eventos) que ele sozinho precisa.

## Solução de problemas

| Sintoma | Causa provável |
|---|---|
| Um pod reinicia uma vez na instalação | Quase sempre é a prontidão do Postgres/RabbitMQ — verifique `kubectl logs` da instância anterior daquele pod (`kubectl logs -p`) antes de supor que é um bug de verdade; o init container `wait-for-postgres` deveria prevenir isso para o Postgres, mas o RabbitMQ não tem uma proteção equivalente (o MassTransit tenta novamente a própria conexão) |
| `helm install` reclama de um chart archive faltando | Rode `helm dependency update` em `orchestration/` primeiro — as dependências do chart guarda-chuva são caminhos locais `file://` que precisam ser resolvidos em `charts/*.tgz` |
| `helm dependency update` não consegue resolver uma dependência (`../users-api/k8s` não encontrado, etc.) | Os oito repositórios irmãos precisam estar clonados ao lado de `orchestration/`, com seus nomes de pasta padrão — veja o [passo 1](#1-clonar-os-repositórios) |
| `curl $BASE/...` dá connection refused | O pod do Kong ainda não está pronto (`kubectl get pods -n fiap-games -l app=kong`); no kind, o cluster não foi criado com os mapeamentos de porta de `kind/cluster-config.yaml`; no k3s, a URL é `http://localhost:30080`, não a porta 80 (o Traefik a ocupa) |
| No k3s, todos os pods ficam sem responder (`no route to host`) e entram em `CrashLoopBackOff` | O **Cloudflare WARP** está conectado e roteia a rede dos pods (`10.42.0.0/16`) para o túnel dele (`ip route get <ip do pod>` mostra `dev CloudflareWARP`). `warp-cli disconnect`; os pods que já chegaram ao backoff voltam sozinhos ou com `kubectl rollout restart` |
| `postgres` ou `mongo` em crash-loop com `could not signal for checkpoint: Permission denied` | AppArmor empilhado no host: instale com `--set global.appArmorUnconfined=true` (veja o passo 2) |
| `notifications-api` em `CreateContainerConfigError` depois de um `helm upgrade` | O `--reuse-values` ignora um valor novo do chart (aqui, a senha do role `notifications`). Use `--reset-then-reuse-values` |
| `notifications-api` falha ao conectar no Postgres num cluster antigo (`password authentication failed` para `notifications_role`) | O role `notifications` não existe: o init do Postgres só roda na primeira subida. Veja o aviso no passo 5.1 |
| Mudei o código de um serviço e a tela não mudou | A imagem em uso é a publicada no GHCR (`:latest`, `Always`); um build local não chega ao cluster sozinho. Publique (o CI constrói a imagem) e rode `kubectl rollout restart deploy/<serviço>`, ou, no k3s, importe uma imagem local com `docker save <imagem> \| sudo k3s ctr images import -` e use `--set <serviço>.image.tag=<tag> --set <serviço>.image.pullPolicy=Never` |
| `sam build` falha com `No dotnet cli executable found!` | O `sam build` procura um SDK .NET local. Use `make build` (publica em um contêiner Docker) e depois `sam deploy`; veja o passo a passo da AWS |
| Um pod fica brevemente em `ImagePullBackOff`/`ErrImagePull` para `ghcr.io/tc2-fiap/<service>:latest` (`denied`) logo depois do `helm install`, e se recupera sozinho em um ou dois minutos | O endpoint de token para pull anônimo do GHCR limita uma rajada de ~7 requisições simultâneas sem autenticação (confirmado ao vivo — isso é esperado, não uma falha real); o próprio kubelet tenta de novo com backoff e resolve sozinho, sem nenhuma ação sua |
| O mesmo erro `denied` persiste por vários minutos, ou o `kubectl get pods -w` nunca mostra a recuperação | Ou o pacote GHCR daquele repositório foi tornado privado de novo (GitHub → repositório → Packages → configurações daquele pacote → Change visibility → Public), ou o cluster não tem acesso de saída à internet para `ghcr.io` de forma alguma — verifique a mesma conectividade da qual os pulls de `postgres`/`rabbitmq` no Docker Hub já dependem |
| A página "Saúde do Sistema" (`/admin/system`) mostra `sha`/`buildTime` como `unknown` para algum serviço | A build mais recente do CI daquele serviço rodou sem o `.git` no contexto de build (não deveria acontecer com os Dockerfiles atuais, que constroem a partir da raiz do repositório) — verifique a execução do `docker-build-and-push` daquele repositório no CI em vez de qualquer coisa local, já que a imagem agora sempre vem do GHCR |
| O botão do Google nunca aparece | Esperado quando não há `Google:ClientId` configurado — `GET /api/users/config` reporta `googleSignInEnabled: false` e o frontend o esconde deliberadamente, em vez de mostrar um botão fadado a falhar |
| Nenhum e-mail chega apesar de `EmailProvider=resend` | Quem envia é o `global.notifications.processor`: `local` (o padrão) significa o próprio `notifications-api` (veja os logs dele), `lambda` a Lambda `notifications-function` (só então; `both` para as duas); o selo *Processado por* da tela do admin diz qual tratou cada uma. Para a Lambda, verifique os CloudWatch Logs dela e a fila de mensagens mortas; uma `ResendApiKey` ausente/inválida faz o envio falhar e isso fica registrado como `Failed` na própria linha da notificação (visível via o endpoint admin de notificações), não é silenciosamente engolido. Veja o README da `notifications-function` |
| `kind create cluster` para em "Preparing nodes", ou o `kubelet` do nó é morto em loop (`status=9/KILL`) | Visto em uma máquina e sem explicação: veja o [relatório de incidente](../technical-assessment/KIND_STARTUP_FAILURE.md) para o que foi descartado e o que capturar. Qualquer outro Kubernetes também serve (k3s, minikube): veja o README do `orchestration`, "Rodando em um cluster que não seja o kind" |
| Lambda, SQS, DynamoDB ou CloudFormation respondem `explicit deny in a service control policy` | A conta AWS é atribuída a uma região e o comando rodou em outra. Use a região atribuída (aqui `us-east-2`); veja o [passo a passo da AWS](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md) |
| Preços do catálogo aparecem em BRL mesmo com a alternância em inglês | `GET /api/quotations/usd-brl` retornou `409` — tanto o Frankfurter quanto o ExchangeRate-API estão inacessíveis (geralmente um cluster sem acesso de saída à internet); o frontend degrada para o BRL nativo por design, em vez de mostrar um preço quebrado — veja os logs do `catalog-api` para saber qual provedor falhou e por quê |
| `POST /api/orders` retorna `409` para um jogo que você não acha que possui | Você (ou uma execução anterior deste passo a passo) já tem um item de pedido `Pending` ou `Paid` para aquele jogo — `GET /api/library` e `GET /api/orders/admin` (como admin) mostram todos os pedidos entre as tentativas; só um pedido `Failed` permite uma nova tentativa (`notes.md` 42, 51, 52) |
