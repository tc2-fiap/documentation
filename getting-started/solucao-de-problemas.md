# Solução de problemas

Sintomas conhecidos ao subir e usar o sistema, com a causa e a saída. O caminho principal está em [`GETTING_STARTED.md`](GETTING_STARTED.md).

| Sintoma | Causa e saída |
|---|---|
| Um pod reinicia uma vez na instalação | Quase sempre é o RabbitMQ ainda subindo (o MassTransit reconecta sozinho). Confirme com `kubectl logs -p` |
| `helm install` reclama de chart archive faltando, ou `helm dependency update` não acha `../users-api/k8s` | Rode `helm dependency update` em `orchestration/` e confirme que os repositórios estão clonados ao lado dele (passo 1 de [`GETTING_STARTED.md`](GETTING_STARTED.md)) |
| `helm install` falha listando segredos ausentes | Rode `scripts/gen-secrets.sh` e passe `-f secrets.local.yaml` |
| `curl $BASE/...` dá connection refused | O Kong ainda não está pronto (`kubectl get pods -n fiap-games -l app=kong`). No k3s a URL é `http://localhost:30080`; no kind, o cluster precisa ter sido criado com `kind/cluster-config.yaml` |
| No k3s, os pods ficam sem resposta (`no route to host`) | O Cloudflare WARP está conectado: `warp-cli disconnect` |
| O Grafana abre com "Unable to find application file" (`?chunkNotFound=true` na URL) logo depois do login, e o Kong registra `403` nos arquivos de `/grafana/public/build/` | O Grafana 13 recusa (`403 origin not allowed`) toda requisição com cookie de sessão cujo `Origin` não bata com o `Host` que ele recebe. A rota do Grafana no Kong usa `preserve_host: true` para repassar o `Host` do navegador. Numa instalação anterior a essa regra: `helm upgrade fiap-games . --reuse-values` e `kubectl -n fiap-games rollout restart deploy/kong` (o Kong só relê a configuração ao reiniciar). Detalhes em [`DEPLOY_VERIFICATION.md`](../technical-assessment/DEPLOY_VERIFICATION.md) |
| `postgres` ou `mongo` em crash-loop com `could not signal for checkpoint: Permission denied`, ou um serviço .NET que reinicia sozinho com `Exit Code: 139` (`kubectl -n fiap-games describe pod`) | Instale com `--set global.appArmorUnconfined=true` (passo 3 de [`GETTING_STARTED.md`](GETTING_STARTED.md)); num cluster já instalado, `helm upgrade fiap-games . --reset-then-reuse-values --set global.appArmorUnconfined=true`. Confirme no kernel: `journalctl -k | grep -E 'apparmor="DENIED"|general protection'` |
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
