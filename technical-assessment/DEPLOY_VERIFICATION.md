# Verificação de Deploy

Como levar o código novo de um serviço até o cluster já rodando, e — a parte que realmente importa — como *provar* que ele chegou lá, em vez de simplesmente assumir que sim. Para a subida inicial do cluster em si, veja [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md).

**O fluxo padrão não precisa de nada disso.** Todo `k8s/values.yaml` aponta para `ghcr.io/tc2-fiap/<serviço>:latest` com `imagePullPolicy: Always`, e o CI publica uma imagem nova ali a cada commit na `main` daquele repositório — então um simples `kubectl rollout restart deployment/users-api -n fiap-games` (ou o serviço que mudou) (sem reconstruir nada, sem `kind load`) já basta para um redeploy normal de "pegar o código mais recente publicado"; o pod que sobe repuxa o `latest` do GHCR sozinho. Tudo abaixo é para o caso em que esse commit novo *ainda não* está no GHCR — testar uma alteração local antes de dar push, o que exige **Docker com o plugin de CLI `buildx`** (o Docker Desktop já vem com ele; uma instalação Linux só com o Engine geralmente não vem — `docker buildx version`, e `sudo apt install docker-buildx` no Debian/Ubuntu se aparecer `unknown command`) para que o `docker build` use o BuildKit em vez do builder antigo, já depreciado.

## Testando uma alteração local, ainda não commitada

Como o `imagePullPolicy` padrão de todo chart agora é `Always` contra uma tag do GHCR, o `kind load docker-image` sozinho não faz mais nada aqui — o kubelet contata o registry a cada (re)início de pod, independente do que esteja no containerd, então uma imagem carregada localmente é silenciosamente ignorada a menos que você também aponte o `image.*` daquele serviço de volta pra ela. Construa, carregue **e** sobrescreva no mesmo `helm upgrade`:

```bash
docker build -t frontend:latest frontend
# o contexto de build de um serviço backend é a raiz do próprio repositório,
# com -f apontando pro Dockerfile aninhado — por exemplo:
docker build -t catalog-api:latest -f catalog-api/src/FiapGames.Catalog.Api/Dockerfile catalog-api

kind load docker-image frontend:latest catalog-api:latest --name fiap-games

cd orchestration
helm upgrade fiap-games . -n default \
  --set frontend.image.repository=frontend --set frontend.image.tag=latest --set frontend.image.pullPolicy=IfNotPresent \
  --set catalog-api.image.repository=catalog-api --set catalog-api.image.tag=latest --set catalog-api.image.pullPolicy=IfNotPresent
kubectl rollout status deployment/frontend deployment/catalog-api -n fiap-games
```

As três flags `--set` por serviço são o que realmente importa — são elas que fazem o `IfNotPresent` (e portanto sua imagem carregada via `kind load`) valer de novo, em vez do `Always` repuxar o `latest` do GHCR e ignorá-la. Repita o trio de `--set` para cada serviço em teste; um `helm upgrade fiap-games .` puro, sem overrides (ou `--reset-values`), devolve todo mundo direto pro `latest` do GHCR.

Se todos os deployments do namespace estiverem escalados para zero (por exemplo, depois de um desligamento por ociosidade que manteve o release em vez de desinstalá-lo), não existe pod pro `rollout restart`/`helm upgrade` substituir — escale de volta primeiro:

```bash
kubectl scale deployment --all -n fiap-games --replicas=1
kubectl wait --namespace fiap-games --for=condition=ready pod --all --timeout=180s
```

## Reimplantando o runner local da Lambda

Com `global.aws.local.enabled=true` (ou `make local-aws` no Compose), o `notifications-function-local` roda a mesma `Function` da Lambda, lendo uma fila ElasticMQ e gravando num DynamoDB Local. A imagem é `ghcr.io/tc2-fiap/notifications-function-local:latest`, publicada pelo CI do `notifications-function` a cada push na `main`. Para pegar uma versão nova:

```bash
kubectl -n fiap-games rollout restart deploy/notifications-function-local
kubectl -n fiap-games rollout status deploy/notifications-function-local
kubectl -n fiap-games logs deploy/notifications-function-local --tail=20   # "local notifications-function ready: queue ..." na subida
EXPECT_NOTIFICATIONS=lambda-local scripts/smoke.sh http://localhost:30080   # Welcome e PurchaseConfirmation com source=lambda-local (com a AWS real, EXPECT_NOTIFICATIONS=lambda)
```

Como no resto do sistema, confira que o pod novo realmente subiu com a imagem nova (veja a seção de verificação abaixo) antes de concluir que a correção chegou ao cluster.

## Testando as alterações locais de todos os serviços de uma vez

Às vezes uma mudança realmente afeta as sete imagens — um arquivo do kernel compartilhado editado na cópia duplicada de cada serviço, ou uma mudança transversal como adicionar um novo evento consumido em todo mundo. O ciclo de um único serviço acima continua valendo, só que em loop, com os overrides de todos os serviços reunidos em um único `helm upgrade`:

```bash
cd repos   # ou onde quer que os sete repos de serviço estejam, lado a lado

for svc in users-api catalog-api orders-api payments-api notifications-api platform-api; do
  case "$svc" in
    users-api)         name="Users" ;;
    catalog-api)        name="Catalog" ;;
    orders-api)          name="Orders" ;;
    payments-api)        name="Payments" ;;
    notifications-api)   name="Notifications" ;;
    platform-api)        name="Platform" ;;
  esac
  docker build -t "$svc:latest" -f "$svc/src/FiapGames.$name.Api/Dockerfile" "$svc"
done

docker build -t frontend:latest frontend

kind load docker-image users-api:latest catalog-api:latest orders-api:latest \
  payments-api:latest notifications-api:latest platform-api:latest frontend:latest \
  --name fiap-games

cd orchestration
helm upgrade fiap-games . -n default \
  --set users-api.image.repository=users-api --set users-api.image.tag=latest --set users-api.image.pullPolicy=IfNotPresent \
  --set catalog-api.image.repository=catalog-api --set catalog-api.image.tag=latest --set catalog-api.image.pullPolicy=IfNotPresent \
  --set orders-api.image.repository=orders-api --set orders-api.image.tag=latest --set orders-api.image.pullPolicy=IfNotPresent \
  --set payments-api.image.repository=payments-api --set payments-api.image.tag=latest --set payments-api.image.pullPolicy=IfNotPresent \
  --set notifications-api.image.repository=notifications-api --set notifications-api.image.tag=latest --set notifications-api.image.pullPolicy=IfNotPresent \
  --set platform-api.image.repository=platform-api --set platform-api.image.tag=latest --set platform-api.image.pullPolicy=IfNotPresent \
  --set frontend.image.repository=frontend --set frontend.image.tag=latest --set frontend.image.pullPolicy=IfNotPresent

kubectl wait --namespace fiap-games --for=condition=ready pod --all --timeout=180s
```

**Cuidado com corrupção de tag dentro do loop.** Rodar esse `for`/`case` já produziu, pelo menos uma vez, uma tag mal expandida — `orders-api:latest` virando silenciosamente `orders-apiatest:latest`, uma imagem real com o nome errado, não só um glitch de exibição (detectado via `docker images --format "{{.Repository}}:{{.Tag}}"`, já que o ID da tag corrompida batia exatamente com o hash do manifest no log do build). A causa não foi identificada; construir cada serviço como um comando isolado (fora do loop) evitou o problema de forma confiável. Na dúvida, confira as tags com `docker images --format "{{.Repository}}:{{.Tag}}"` antes do `kind load`, e dê `docker rmi` em qualquer coisa com a tag errada.

**Um override de values só é suficiente para uma mudança puramente de código.** Se a mudança também tocou algo em `*/k8s/templates/` (um novo bloco `securityContext`, uma nova chave de ConfigMap, uma variável de ambiente), o `helm upgrade` acima ainda renderiza de novo cada chart a partir dos templates atuais (então as edições de template chegam ao cluster) — mas confira a saída renderizada com `helm template` primeiro se não tiver certeza de como o override e a mudança de template interagem, já que os dois estão indo juntos no mesmo `helm upgrade`.

**Voltando pro GHCR.** Depois de dar push no commit, remova todos os overrides `--set` (ou rode `helm upgrade fiap-games . --reset-values -n default`) — os valores padrão do chart assumem de novo e cada serviço volta a puxar `ghcr.io/tc2-fiap/<nome>:latest`.

## Reconstruindo todos os serviços localmente a partir das imagens publicadas no GHCR

Tudo acima é sobre colocar seu **próprio** código, ainda não commitado, rodando. Este é o caso oposto: nenhum build local de Dockerfile — só puxar exatamente as imagens que o CI já publicou, carregá-las no containerd do `kind`, e fixar o cluster nessas cópias locais específicas em vez de deixar o `Always` buscar de novo sozinho. Útil pra contornar uma conexão instável ou limitada por rate-limit com o `ghcr.io` depois do fato, pra garantir que você está inspecionando exatamente os bytes que acabou de testar em vez do que `latest` significar se alguém der push de novo no meio da sessão, ou simplesmente como um refresh completo do sistema mais rápido do que esperar 7 pulls ao vivo separados:

```bash
for svc in users-api catalog-api orders-api payments-api notifications-api platform-api frontend; do
  docker pull "ghcr.io/tc2-fiap/$svc:latest"
done

kind load docker-image \
  ghcr.io/tc2-fiap/users-api:latest ghcr.io/tc2-fiap/catalog-api:latest ghcr.io/tc2-fiap/orders-api:latest \
  ghcr.io/tc2-fiap/payments-api:latest ghcr.io/tc2-fiap/notifications-api:latest ghcr.io/tc2-fiap/platform-api:latest \
  ghcr.io/tc2-fiap/frontend:latest --name fiap-games
```

Essa rajada de 7 pulls pode bater no mesmo rate limit de pull anônimo que o `GETTING_STARTED.md` já documenta para o próprio `helm install` — um `denied` transitório aqui significa a mesma coisa que lá: tente de novo depois que esfriar, não é uma falha real.

**O `kind load` sozinho não muda nada ainda.** O `imagePullPolicy` padrão de todo chart é `Always`, então o kubelet contata o `ghcr.io` de novo no próximo (re)início de pod, independente do que esteja no containerd — o pull acima só deixa os bytes prontos localmente. Para de fato fazer o cluster usar essa cópia local fixada em vez de repuxar ao vivo, basta trocar a política de pull (o repository e a tag já são `ghcr.io/tc2-fiap/<nome>:latest` por padrão, então não há nada para sobrescrever ali):

```bash
cd orchestration
helm upgrade fiap-games . -n default \
  --set users-api.image.pullPolicy=IfNotPresent \
  --set catalog-api.image.pullPolicy=IfNotPresent \
  --set orders-api.image.pullPolicy=IfNotPresent \
  --set payments-api.image.pullPolicy=IfNotPresent \
  --set notifications-api.image.pullPolicy=IfNotPresent \
  --set platform-api.image.pullPolicy=IfNotPresent \
  --set frontend.image.pullPolicy=IfNotPresent

kubectl wait --namespace fiap-games --for=condition=ready pod --all --timeout=180s
```

Com `IfNotPresent`, o kubelet compara pela própria referência de imagem (`ghcr.io/tc2-fiap/<nome>:latest`) contra o que já está no containerd — como essa é exatamente a referência recém-carregada, todo pod sobe a partir da cópia local sem nenhuma ida à rede, mesmo que o GHCR esteja inacessível ou o `latest` já tenha mudado desde então. Confirme que funcionou do mesmo jeito que qualquer outro pull é confirmado: `kubectl describe pod` deve mostrar `Container image "ghcr.io/tc2-fiap/<nome>:latest" already present on machine`, não um evento novo de `Pulling image`.

**Voltando aos pulls ao vivo com `Always`**: remova os overrides de `pullPolicy` (ou `helm upgrade fiap-games . --reset-values -n default`) — o padrão do próprio chart assume de novo, e o próximo (re)início de pod volta a repuxar do GHCR a cada reinício.

## Verificando que uma reconstrução realmente chegou ao sistema em execução

Um `rollout status` dizendo "successfully rolled out" só prova que um pod novo iniciou — não que esse pod está rodando o código que você imagina. O `docker build` terminando limpo e o `kind load` imprimindo um ID novo também parecem prova, e pro frontend eles realmente são; para um serviço backend em .NET, não são — por motivos que vale entender, em vez de contornar às cegas.

### Frontend: comparar os nomes de arquivo com hash de conteúdo do Vite

O Vite nomeia o resultado do build com um hash do conteúdo do próprio arquivo — `dist/assets/index-<hash>.js`. Isso significa que comparar o nome de arquivo que seu build local acabou de gerar com o nome que o sistema em execução está de fato servindo é uma prova real, byte a byte, não um palpite:

```bash
# Logo depois do `npm run build`:
ls dist/assets/
# index-5Do0QEo6.js
# index-DZwwwKOy.css

# Depois do kind load e do helm upgrade com o override correspondente (veja acima), de qualquer lugar:
curl -s http://localhost/ | grep -oE '/assets/index-[^"]+\.(js|css)'
# /assets/index-5Do0QEo6.js
# /assets/index-DZwwwKOy.css
```

Se os nomes baterem, o conteúdo bate — o Vite teria escolhido um hash diferente para bytes diferentes. Como verificação ainda mais forte, dá pra fazer `grep` no bundle servido procurando por uma string literal ou objeto que você acabou de escrever (uma chave de tradução, uma constante numérica específica) para confirmar que não é só uma coincidência de nome de arquivo.

### Backend: o que parece prova mas não é

A ideia igualmente óbvia para um serviço backend é comparar o ID de imagem que o Docker calculou localmente com o ID de imagem que o Kubernetes reporta para o pod em execução:

```bash
docker image inspect catalog-api:latest --format '{{.Id}}'
kubectl get pod -n fiap-games -l app=catalog-api -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
```

Esses valores quase nunca vão bater, por dois motivos independentes, ambos confirmados ao vivo:

1. **O `kind load docker-image` muda o formato da imagem.** Ele funciona rodando `docker save` e importando o resultado no containerd via `ctr images import`, convertendo o manifesto do Docker para o formato containerd/OCI. As duas ferramentas calculam o "ID da imagem" sobre coisas diferentes, então o `.Id` do `docker image inspect` e o do containerd (o que `kubectl`/`crictl` reportam) nunca estão no mesmo espaço de digest — nem mesmo para a imagem exatamente igual.
2. **A atestação de proveniência do BuildKit torna cada build não determinístico**, independente do primeiro problema. Reconstruir o `catalog-api` duas vezes seguidas com *zero* mudanças de código-fonte — todas as camadas aparecendo como `CACHED` nas duas vezes — ainda assim produziu dois IDs de imagem finais diferentes, porque os metadados de atestação que o BuildKit anexa ao manifesto exportado embutem um timestamp de build. Um ID de imagem que mudou não é evidência de que seu código mudou.

Não use essa comparação para nada. Foi testada, parecia razoável, e não funciona.

### Backend: o que realmente funciona

**1. Ler o próprio log do `docker build`.** O cache de camadas do Docker é baseado no conteúdo real do que uma etapa `COPY` copia — diferente do digest do manifesto externo, essa parte não sofre com o ruído da atestação. Se a camada `COPY . .` e a camada `dotnet publish`/`build` aparecerem como `CACHED`, seu código-fonte é idêntico, byte a byte, ao último build (o que significa ou que sua edição não foi salva, ou que você já buildou exatamente esse conteúdo antes). Se elas executarem de verdade, sua mudança foi incorporada:

```
#9  [build 3/6] COPY FiapGames.Catalog.Api.csproj .
#9  CACHED
#10 [build 5/6] COPY . .
#10 CACHED          <- se isso aparecer CACHED logo depois de você editar código, algo está errado
#11 [build 6/6] RUN dotnet publish ...
#11 CACHED
```

**2. O endpoint `/version`.** Os seis serviços de backend (`users-api`, `catalog-api`, `orders-api`, `payments-api`, `notifications-api`, `platform-api`) expõem `GET /version`, retornando o commit exato e o horário de build embutidos naquela imagem específica:

```json
{"sha": "5eb124839f1e4962b2e911e64a1241daad5df858", "buildTime": "2026-09-13T00:23:41Z"}
```

Isso é calculado pelo próprio Dockerfile, não passado de fora. O contexto de build de cada backend é a **raiz do próprio repositório** (não só a subpasta do serviço, exatamente para que o `.git` esteja presente), e uma etapa `RUN` no estágio `build` roda `git rev-parse HEAD` + `date -u` e grava o resultado em `/build-info.json`, copiado para o estágio `runtime` junto com a aplicação publicada — veja por exemplo `catalog-api/src/FiapGames.Catalog.Api/Dockerfile`, `Shared/Infrastructure/BuildInfo.cs` (lê esse arquivo) e a linha `app.MapGet("/version", ...)` no `Program.cs` daquele serviço, logo depois de `app.MapHealthChecks("/health")`:

```bash
docker build -t catalog-api:latest -f catalog-api/src/FiapGames.Catalog.Api/Dockerfile catalog-api
```

Nenhum `--build-arg` pra passar — uma versão anterior desse mecanismo usava `ARG BUILD_SHA`/`ARG BUILD_TIME` passados de fora, e este projeto teve problema de verdade com isso na prática: fácil esquecer de passar, ou calcular contra um `HEAD` ainda não commitado bem antes de commitar (os dois já aconteceram). Calcular dentro da própria imagem significa que só pode refletir o que realmente foi copiado via `COPY` — o que, desde que você commite antes de buildar, é sempre o código que está de fato rodando. `BuildInfo.Read()` cai em `"unknown"` para qualquer um dos campos em vez de falhar se `/build-info.json` estiver ausente ou ilegível (ex.: um contexto de build sem `.git`, ou uma troca de imagem base que descartou o arquivo).

## Como alcançar `/health` e `/version` — e por que precisa de `kubectl port-forward`

Nenhum dos dois endpoints é alcançável pelo navegador via `http://localhost/...`, e isso é proposital, não um descuido: o gateway Kong (`orchestration/templates/kong/secret.yaml`) só roteia prefixos de path específicos para cada backend — `/api/users`, `/api/catalog`, `/api/quotations`, `/api/orders`, `/api/library`, `/api/payments`, `/api/notifications`, `/api/platform`, e `/` (o frontend). `/health` e `/version` ficam na raiz de cada serviço, fora de todos esses prefixos, então uma requisição a, por exemplo, `/api/catalog/health` não chega ao `catalog-api` de jeito nenhum — ela cai na regra `/` e acaba no roteador do próprio frontend, que então redireciona para algum lugar sensato por não reconhecer essa rota.

As próprias sondas de liveness/readiness do Kubernetes alcançam `/health` diretamente (IP do pod, sem passar pelo gateway), então isso nunca foi um problema pra elas — só vira um problema no momento em que uma pessoa quer checar `/health` ou `/version` manualmente. O `kubectl port-forward` abre um túnel direto de uma porta local até o pod, contornando o gateway inteiramente.

Primeiro, liste os nomes reais dos Services — o `svc/<nome>` abaixo tem que ser um desses, não um chute:

```bash
kubectl get svc -n fiap-games
# NAME                TYPE        CLUSTER-IP      PORT(S)
# catalog-api         ClusterIP   10.96.x.x       8080/TCP
# users-api           ClusterIP   10.96.x.x       8080/TCP
# orders-api          ClusterIP   10.96.x.x       8080/TCP
# payments-api        ClusterIP   10.96.x.x       8080/TCP
# notifications-api   ClusterIP   10.96.x.x       8080/TCP
# platform-api        ClusterIP   10.96.x.x       8080/TCP
# ...
```

Depois, encaminhe uma porta local até a porta desse Service:

```bash
kubectl port-forward -n fiap-games svc/catalog-api 18080:8080 &
curl -s http://localhost:18080/version; echo
curl -s http://localhost:18080/health; echo
```

Em `18080:8080`, só o segundo número é fixo — precisa ser a porta real do Service (`8080` em todo backend aqui, batendo com o `ASPNETCORE_URLS=http://+:8080` de cada container, confirmado pela coluna `PORT(S)` acima). O primeiro número, `18080`, é totalmente arbitrário: é só em qual porta da *sua própria máquina* o túnel vai escutar, escolhida aqui só pra não colidir com algo que já esteja usando `8080` localmente. Qualquer porta local livre serve — `19999:8080`, `8888:8080`, o que estiver livre.

Encerre o port-forward quando terminar (`kill %1`, ou `pkill -f "port-forward.*<serviço>"`) — ele não sai sozinho.

## Grafana pelo gateway: o `Host` precisa chegar intacto

O Grafana fica atrás do Kong, em `/grafana`. Com o Grafana 13, a tela de login funcionava e a interface quebrava logo depois: o navegador mostrava "Unable to find application file" (`?chunkNotFound=true`), o painel não carregava e o websocket de `/grafana/api/live/ws` nunca abria.

A causa é a verificação de origem do Grafana. Toda requisição que traz o cookie de sessão e o cabeçalho `Origin` (os arquivos JS carregados em modo CORS, os POSTs e o websocket) é comparada com o `Host` recebido, e a diferença vira `403 origin not allowed`. O Kong, por padrão, troca o `Host` pelo do serviço de destino (`grafana:3000`), enquanto o navegador envia `Origin: http://localhost:30080`. Como o `curl` não manda cookie de sessão nem `Origin`, o problema só aparece no navegador logado.

A rota do Grafana em `orchestration/templates/kong/secret.yaml` tem `preserve_host: true`, e o Kong passa a repassar o `Host` do navegador. O campo pertence à **rota**: na seção `services` o Kong recusa a configuração (`preserve_host: unknown field`) e o pod novo entra em `CrashLoopBackOff`, enquanto o antigo continua atendendo.

Para reproduzir e conferir, sem navegador (a sessão é falsa, basta o cookie existir):

```bash
BASE=http://localhost:30080     # http://localhost no Compose e no kind
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Origin: $BASE" -H "Cookie: grafana_session=x" \
  $BASE/grafana/public/build/runtime.f6bd22711abefe1a.js
# esperado: 200 (com a rota sem preserve_host: 403 e o corpo "origin not allowed")
```

O nome do arquivo `runtime.*.js` muda a cada versão do Grafana; pegue o atual em `curl -s $BASE/grafana/login | grep -o 'public/build/runtime[^"]*'`.

Mudar a configuração do Kong exige reiniciar o pod, porque ele só lê o arquivo declarativo na subida:

```bash
helm upgrade fiap-games . --reuse-values
kubectl -n fiap-games rollout restart deploy/kong
kubectl -n fiap-games rollout status deploy/kong
```

Se o `rollout status` não termina, leia o log do pod novo (`kubectl -n fiap-games logs <pod-do-kong>`): erro de configuração declarativa aparece ali, e o pod antigo segue servindo até você corrigir.

## Prometheus: como abrir a UI e conferir os alvos

O Prometheus não tem rota no Kong nem porta publicada: nada escuta em `localhost:9090` até você abrir um túnel. Sem ele, `http://localhost:9090` recusa a conexão, e isso não indica falha do sistema.

No k3s:

```bash
kubectl --kubeconfig <arquivo do k3s> -n fiap-games port-forward svc/prometheus 9090:9090
curl -s http://localhost:9090/api/v1/targets | python3 -c 'import sys,json; [print(t["labels"]["job"], t["health"]) for t in json.load(sys.stdin)["data"]["activeTargets"]]'
```

Os seis alvos (`kong`, `users-api`, `catalog-api`, `orders-api`, `payments-api`, `notifications-api`) devem aparecer como `up`; a UI mostra o mesmo em `http://localhost:9090/targets`. O túnel morre quando o terminal fecha ou o pod do Prometheus é recriado (por exemplo depois de um `rollout restart`): abra-o de novo.

No Compose o Prometheus não publica porta. A mesma conferência, por dentro da rede do Compose:

```bash
docker compose -f orchestration/compose/docker-compose.yml exec prometheus wget -q -O- http://localhost:9090/api/v1/targets
```

Um alvo `down` logo depois de subir um serviço costuma ser só o primeiro scrape que ainda não rodou; se persistir, a causa mais comum é uma NetworkPolicy (`allow-prometheus-scrape`, `allow-prometheus-to-kong`) sem o serviço na lista.

## Adicionando uma nova chamada direta entre serviços

Quase tudo neste sistema fala com o resto através do gateway Kong (frontend → um backend) ou do RabbitMQ (eventos); as chamadas HTTP diretas de pod para pod são poucas e cada uma tem sua própria regra explícita: `orders-api → catalog-api` (a consulta síncrona de preço) e `catalog-api → orders-api` e `users-api` (se o autor comprou o jogo e os nomes mascarados das avaliações, `notes.md` 108). Isso não é descuido: o cluster aplica um `NetworkPolicy` de negação por padrão para o ingress e o egress entre pods (`orchestration/templates/network-policy.yaml`, `notes.md` 93, 110), então toda chamada direta nova precisa de uma regra de liberação de **entrada** própria no serviço que recebe; a **saída** dos serviços de aplicação já é liberada em bloco por `egress-apps` (DNS, os pods do namespace nas portas que o sistema usa, e a internet só na 443).

**Se você adicionar uma nova chamada direta entre dois serviços, ela vai travar silenciosamente.** Isso aconteceu de verdade construindo o próprio conjunto de `NetworkPolicy`: o `POST /api/orders` dava timeout sem erro nenhum em lugar algum, porque nada liberava o `orders-api` para alcançar o `catalog-api` ainda. Um `NetworkPolicy` não recusa uma conexão bloqueada com um erro claro — ele simplesmente descarta os pacotes, então quem chama só vê um timeout de conexão comum, indistinguível à primeira vista de o serviço de destino estar fora do ar ou lento. Se uma nova chamada entre serviços der timeout e o pod de destino estiver saudável (`kubectl get pods` mostra `Running`), verifique `kubectl get networkpolicy -n fiap-games` antes de suspeitar de outra coisa.

**Adicionando uma nova regra de liberação** — mesmo formato da política `allow-orders-to-catalog` já existente em `orchestration/templates/network-policy.yaml`, só trocando os dois nomes de serviço e a porta:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-<quem-chama>-to-<quem-recebe>
  namespace: {{ .Values.global.namespace }}
spec:
  podSelector:
    matchLabels:
      app: <quem-recebe>
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: <quem-chama>
      ports:
        - protocol: TCP
          port: 8080
```

**Ou, liberando geral para todos os serviços de uma vez** — substitua `allow-kong-to-apps` (que substituiu o `allow-ingress-nginx` quando o Kong virou a entrada, `notes.md` 99), `allow-orders-to-catalog`, `allow-postgres` e `allow-rabbitmq` — e as de Mongo, Redis, Prometheus e Grafana acrescentadas na Fase 3 — por uma única política liberando todo pod de aplicação para alcançar qualquer outro pod de aplicação na porta `8080` (Postgres/RabbitMQ podem manter suas próprias regras mais restritas, ou serem incluídos também). Isso abre mão do próprio motivo de existir do conjunto de políticas — agora, um pod `frontend` comprometido nem consegue tentar uma conexão com `payments-api` ou o Postgres; com uma liberação geral, ele conseguiria alcançar tudo de novo, como antes de qualquer coisa disso existir. Razoável de fazer deliberadamente se uma funcionalidade genuinamente precisar de uma malha de chamadas entre serviços; não é algo para usar só pra fazer uma chamada nova funcionar sem pensar no assunto.
