# FIAP Games — Arquitetura

Como o sistema é construído: serviços, dados, eventos, segurança e implantação. Para o motivo de ele existir, veja [`OVERVIEW.md`](../context/OVERVIEW.md); para subir o sistema, [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md). O registro de cada decisão, com a alternativa rejeitada, está em [`notes.md`](../spec/notes.md).

## 1. Visão geral

```
users-api/               cadastro, login, login com Google, emissão do JWT, papéis
catalog-api/             catálogo de jogos, avaliações (MongoDB), cache (Redis), cotação USD/BRL
orders-api/              pedidos, biblioteca, log de auditoria por pedido
payments-api/            gateway de pagamento (simulado por padrão), registros de pagamento
notifications-api/       notificações de boas-vindas e de compra: processa localmente e/ou lê o DynamoDB
platform-api/            introspecção de pods para o painel de saúde do sistema (admin), sem banco
notifications-function/  a função serverless (AWS SAM) que trata as notificações a partir de uma fila SQS
sqs-bridge/              leva dois eventos do RabbitMQ para a fila SQS
frontend/                React + Vite, o único serviço acessado pelo navegador
orchestration/           chart Helm guarda-chuva, Docker Compose, Kong, Prometheus e Grafana, scripts
documentation/           este repositório
```

São dez repositórios de código independentes em [`github.com/tc2-fiap`](https://github.com/tc2-fiap), clonados lado a lado; a documentação é lida no GitHub e não participa da execução. Cada repositório de backend segue a mesma divisão interna: `Domain` → `Application` → `Infrastructure`, com `Endpoints` na camada mais externa e as dependências apontando para dentro. O código compartilhado (resultados, autenticação, tratamento de erros) é **copiado** em cada serviço, não empacotado.

Diagrama: [topologia dos serviços](../diagrams/service-topology.md). Cada seta para o Postgres usa um role restrito a um único schema, então uma consulta entre schemas é recusada pelo próprio banco.

## 2. Modelo de domínio

| Serviço | Entidade | Campos principais |
|---|---|---|
| `users-api` | `User` | Id, Name, Email (único), PasswordHash (nulo em contas só-Google), GoogleSubjectId, Role (`Player`/`Admin`) |
| `users-api` | `UserEvent` | Id, UserId, EventType, Payload (JSON), OccurredAtUtc: log de auditoria de todo o sistema |
| `catalog-api` | `Game` | Id, Title, Genre, Platform, Description, Price, ReleaseDate, CoverImageUrl, RatingAverage e RatingCount (derivados das avaliações) |
| `catalog-api` | `GameReview` (MongoDB) | Id, GameId, UserId (único por jogo e usuário), Rating (1–5), Comment, Purchased (`bool?`), Status (`Visible`/`Removed`) e o registro de moderação |
| `orders-api` | `Order` | Id, UserId, Status (`Pending → Paid \| Failed`, só nesse sentido), CreatedAtUtc, UpdatedAtUtc |
| `orders-api` | `OrderItem` | Id, OrderId, GameId, Price (snapshot do preço no pedido), RemovedFromLibraryAtUtc; UserId e Status são cópias do pedido, mantidas só para sustentar os índices únicos |
| `orders-api` | `OrderEvent` | Id, OrderId, EventType, Payload (JSON), OccurredAtUtc: log de auditoria por pedido |
| `payments-api` | `Payment` | Id, OrderId (único), UserId, Price, Status (`Processing`/`Approved`/`Rejected`), Gateway, ExternalReference, payloads de request e response, dados PIX (gateways reais), NextPollAtUtc, PollAttempts |
| `notifications-api` | `Notification`, `UserProjection` | só no processador `local`/`both`, no schema `notifications`; a projeção guarda nome e e-mail do usuário, atualizados por `UserCreatedEvent` |
| `notifications-api` | `NotificationRecord` | o modelo de leitura que a API devolve, venha do Postgres ou do DynamoDB, com o campo `Source` (`local` ou `lambda`) |
| `notifications-function` | itens `Notification` e `UserProjection` (DynamoDB) | a mesma forma das linhas do Postgres, com `Source = "lambda"` |

## 3. Stack

- **.NET 10**, ASP.NET Core Minimal APIs, FluentValidation, Serilog (log JSON), BCrypt.
- **PostgreSQL** (EF Core/Npgsql): uma instância, um schema e um role por serviço.
- **RabbitMQ** com **MassTransit**, pelo outbox transacional com EF Core.
- **JWT RS256**: só o `users-api` tem a chave privada e assina; os demais serviços e o Kong validam com a chave pública. O navegador guarda a sessão num cookie `HttpOnly; SameSite=Strict` (sem token em `localStorage`), protegido contra CSRF pelo cabeçalho `X-Requested-With` e por `Sec-Fetch-Site`. Scripts usam `Authorization: Bearer`.
- **Google Identity Services** (verificação de ID token) para o login opcional com Google.
- **Kong** (modo sem banco) como ponto de entrada único.
- **MongoDB** (avaliações) e **Redis** (cache) no `catalog-api`.
- **Prometheus e Grafana** para métricas.
- **AWS Lambda, SQS e DynamoDB** (AWS SAM) para as notificações serverless, ou os equivalentes locais (ElasticMQ, DynamoDB Local e um runner), veja a seção 8.
- **React 19, Vite e TypeScript**, sem framework de UI; o frontend chama só caminhos relativos `/api/*`. Idioma inglês/português e preço em R$ ou em USD convertido são tratados no cliente; todo preço no backend é um `decimal` em BRL.
- **Helm** (um subchart por repositório) e **Docker Compose**, que roda o sistema sem Kubernetes.

## 4. Persistência

Cada serviço usa migrações do EF Core, aplicadas na subida (`Database.Migrate()`), com a tabela `__EFMigrationsHistory` dentro do próprio schema. Todo serviço com banco tem um init container `wait-for-postgres`: numa subida a frio, sem ele, o serviço cai antes de o Postgres aceitar conexões.

O Postgres guarda os dados transacionais. Os outros armazenamentos entram onde se encaixam:

| Armazenamento | Uso | Falha |
|---|---|---|
| MongoDB | avaliações de jogos (dado sem schema, não transacional) | — |
| Redis | cache do `catalog-api` (listagem, jogos, cotação, resumos de avaliações) | uma queda vira cache miss, nunca erro |
| DynamoDB | notificações tratadas pela função serverless | — |

O `orders-api` guarda também as tabelas do outbox do MassTransit, que tornam atômicos a gravação do pedido e a publicação do `OrderPlacedEvent`.

## 5. Eventos

Os contratos de evento são fixos entre serviços ([`instructions.md`](../spec/instructions.md) §8) e valem para os três modos de notificação. Renomear ou remodelar um evento afeta vários serviços de uma vez.

### 5.1 Cadastro e 5.2 compra

Diagramas: [cadastro](../diagrams/registration-flow.md) e [compra](../diagrams/purchase-flow.md).

Na compra, o `orders-api` lê o preço de cada jogo no `catalog-api` por HTTP, antes de o fluxo começar. Depois do `OrderPlacedEvent` nenhum serviço espera outro. Duas proteções valem na criação do pedido:

- Quem já possui um jogo (`Paid`) ou tem uma compra em andamento dele (`Pending`) recebe `409` para o pedido inteiro. Um item `Failed` não bloqueia nova tentativa.
- Como a verificação da aplicação sozinha tem condição de corrida, dois índices únicos do Postgres em `order_items` a reforçam: `(order_id, game_id)` e um índice parcial `(user_id, game_id) WHERE Status <> 'Failed' AND RemovedFromLibraryAtUtc IS NULL`. O serviço traduz a violação de unicidade para o mesmo `409`.

**Idempotência.** Todo consumidor verifica uma chave de deduplicação ou é idempotente pelo estado do domínio: as notificações usam uma chave única (Postgres) ou um *put* condicional (DynamoDB, porque a SQS entrega ao menos uma vez); `MarkPaid` e `MarkFailed` não fazem nada depois que o pedido sai de `Pending`; o `payments-api` confere se já existe um `Payment` antes de cobrar.

**Gateway de pagamento real.** Com `PaymentGateway:Providers` contendo `abacatepay` e/ou `mercadopago`, a cobrança pode voltar `Processing`. O `payments-api` grava o `Payment` e só publica o `PaymentProcessedEvent` quando o provedor responde: um serviço em segundo plano consulta o provedor com backoff exponencial. O receptor de webhook existe, mas fica inativo enquanto não houver URL pública. Veja `notes.md` 38.

### 5.3 Adições HTTP que não criam eventos

- **`GET /api/quotations/usd-brl`** (`catalog-api`): cotação USD→BRL da Frankfurter, com a ExchangeRate-API como alternativa, em cache de uma hora. Só o frontend converte, e só para exibir.
- **`GET /api/payments/checkout/{orderId}`** (`payments-api`): visão restrita do pagamento para o dono do pedido (outro usuário recebe `404`), com o QR code e o código copia-e-cola quando um gateway PIX real os gerou.
- **`GET /api/orders/{id}/stream`** (`orders-api`): Server-Sent Events com a transição `Pending → Paid | Failed`, sem polling. O frontend lê o fluxo com `fetch` (o `EventSource` não envia cabeçalhos). O canal é em memória por pod, o que exige uma única réplica do `orders-api`; escalar pediria um backplane. No Kong a rota tem o buffer de resposta desligado.
- **`DELETE /api/library/{gameId}`** (`orders-api`): remove o jogo da biblioteca e libera uma recompra. Não reverte o pedido `Paid` nem mexe no `Payment`; não é reembolso.

### 5.4 Revogação de JWT no logout

`POST /api/users/logout` publica `TokenRevokedEvent { Jti, ExpiresAtUtc }` e limpa o cookie. Todos os seis serviços consomem o evento e guardam os `jti` revogados em memória, até o token expirar naturalmente (60 minutos por padrão). Um reinício do pod esquece as revogações, mas a exposição nunca passa da vida restante do token. Cada serviço declara a própria fila (`<serviço>-token-revoked`); sem nome explícito, o MassTransit juntaria os seis consumidores numa fila só e eles dividiriam as mensagens.

### 5.5 Avaliações de jogos

Diagrama: [fluxo de avaliações](../diagrams/review-flow.md).

Cada avaliação é um documento no MongoDB, único por jogo e usuário. **Salvar é síncrono; a nota do jogo é assíncrona.** Depois de salvar, apagar, moderar ou restaurar, o `catalog-api` publica `GameReviewsChangedEvent { GameId }` e o consome: recalcula a média das avaliações visíveis e grava `RatingAverage` e `RatingCount` no `Game` (Postgres), o que permite ordenar e filtrar o catálogo por nota (`sortBy=rating`, `minRating`). O evento não carrega a nota, então o consumidor é idempotente. Se uma publicação se perder, a média fica velha até a próxima mudança ou a próxima subida do serviço, que recalcula todos os jogos.

Duas consultas ao salvar e ao listar usam o token do próprio usuário e falham abertas (timeout de 2 s):

- o `orders-api` diz se há pedido `Paid` do jogo, e o `catalog-api` grava a etiqueta *comprou* (ou "desconhecido"); quando o pedido vira `Paid` depois, o `OrderPaidEvent` atualiza a etiqueta;
- o `users-api` devolve nomes mascarados dos autores (primeiro nome e inicial, nunca o e-mail).

O admin remove a avaliação de outro com um critério de lista fechada e um motivo obrigatório. A remoção é lógica: sai da lista pública e da média, o autor vê o critério e o motivo e não pode editá-la nem apagá-la, e o admin pode restaurá-la.

## 6. RBAC e auditoria

O `users-api` cria uma conta `Admin` na subida, com a senha vinda de um Secret; novos admins são promovidos por `PUT /api/users/{id}/role`. Os endpoints de admin exigem a role `Admin` (`403` para um jogador, `401` sem autenticação). O cadastro cria sempre um `Player`, e as rotas de mudança de role e de exclusão recusam o próprio usuário, para o sistema nunca ficar sem admin. O login bloqueia a conta por 15 minutos depois de 5 falhas seguidas, e a senha exige 12 ou mais caracteres com as quatro classes.

A visão de auditoria é composta na tela de admin; nenhuma consulta junta schemas.

- **Por pedido:** quatro endpoints de admin, um por serviço, cada um com o dado real do próprio serviço. Diagrama: [trilha de auditoria](../diagrams/audit-trail.md).
- **De todo o sistema:** a página `/admin/events` tem duas abas. *Eventos gerais* filtra por origem, tipo, categoria e data a partir de endpoints "listar tudo" de `users-api`, `orders-api` e `payments-api`. *Notificações* tem uma sub-aba por fonte (processamento local, Lambda local e AWS Lambda). Diagrama: [eventos do sistema](../diagrams/system-events.md). Só o `users-api` precisou de uma tabela nova (`UserEvent`).

A `UserProjection` existe porque o `PaymentProcessedEvent` traz só um `UserId` e o envio precisa do e-mail. Cada notificação guarda o `source` (`local`, `lambda` ou `lambda-local`), e a resposta da API traz também a `origin`: `notifications-api` para `local` e `notifications-function` para as duas Lambdas. A tela mostra o selo "Processado por" e lista cada fonte na sua aba.

## 7. Qualidade

- **Testes.** Unitários na camada de serviço e de integração contra Postgres, MongoDB, DynamoDB Local e ElasticMQ reais, com o host de cada serviço de pé (Testcontainers e `WebApplicationFactory`). Só o RabbitMQ é trocado, pelo harness em memória do MassTransit; o broker real é coberto pelo `scripts/smoke.sh`. Números e como rodar: [`TEST_COVERAGE.md`](../test-coverage/TEST_COVERAGE.md).
- **Erros.** Um `GlobalExceptionHandler` registra a exceção no servidor e devolve um `ProblemDetails` com o trace id, nunca um stack trace. Falhas esperadas (não encontrado, conflito, validação) são `Result`, mapeado para HTTP por `ToHttpResult()`.
- **Logs.** Uma linha JSON por requisição (Serilog); cada publicação e consumo registra `{OrderId}` (ou `{UserId}`), então um id percorre os logs de três serviços.
- **Métricas.** `users-api` e `catalog-api` expõem `/metrics` (o gateway não o expõe). O Prometheus raspa os dois e o Grafana mostra, em `/grafana`, taxa de requisições, percentis de latência e taxa de erros 5xx.

## 8. Implantação

### Onde roda

O chart não depende de um cluster específico. `kong.expose.mode` escolhe como o gateway é alcançado: `hostPort` (kind), `loadBalancer`, `nodePort` (k3s, minikube) ou `clusterIP` (`port-forward`). O Docker Compose roda o sistema sem Kubernetes. Cada serviço também tem um `docker-compose.yml` próprio. Receitas por ambiente: [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md).

### Quem processa as notificações

Uma configuração decide: `global.notifications.processor` no Helm, `NOTIFICATIONS_PROCESSOR` no Compose. Diagrama: [modos de notificação](../diagrams/notification-modes.md).

| Valor | Quem processa | Onde guarda | `source` |
|---|---|---|---|
| `local` (padrão) | `notifications-api` | PostgreSQL | `local` |
| `lambda` | `notifications-function`, via `sqs-bridge` e SQS | DynamoDB | `lambda` (AWS real) ou `lambda-local` (AWS local) |
| `both` | os dois; cada evento gera duas notificações | os dois | `local` e `lambda` ou `lambda-local` |

No modo `lambda` (e em `both`) a fila e o DynamoDB podem estar na AWS ou rodar no próprio ambiente:

| Opção | Como ligar | O que sobe |
|---|---|---|
| AWS local | Helm: `--set global.notifications.processor=lambda --set global.aws.local.enabled=true`. Compose: `make local-aws` | ElasticMQ (SQS), DynamoDB Local e o runner `notifications-function-local`, além do `sqs-bridge` |
| AWS real (us-east-2) | Helm: `global.aws.queueUrl`, `global.aws.notificationsTable`, `global.aws.region`, `aws.bridge.*` e `aws.reader.*`. Compose: perfil `aws` com `SQS_QUEUE_URL`, `NOTIFICATIONS_TABLE` e as chaves | o `sqs-bridge`; a função, a fila e a tabela estão na AWS (passo a passo em [`AWS_DEPLOY_WALKTHROUGH.md`](../technical-assessment/AWS_DEPLOY_WALKTHROUGH.md)) |

O runner executa o mesmo código da `Function`. Ele faz long poll na fila, entrega até 10 mensagens por vez como um `SQSEvent` e apaga as que a função tratou com sucesso. As que falham voltam à fila depois do tempo de visibilidade, e depois de 5 recebimentos a política de redrive as move para a fila de mensagens mortas (`fiap-notifications-dlq`). Ao subir, o runner cria a fila, a DLQ e as duas tabelas (`fiap-notifications` e `fiap-user-projections`) com o mesmo esquema do `template.yaml`. Variáveis do runner:

| Variável | Para quê |
|---|---|
| `SQS_ENDPOINT`, `DYNAMODB_ENDPOINT` | endereços do ElasticMQ e do DynamoDB Local (obrigatórias) |
| `NOTIFICATIONS_TABLE`, `USER_PROJECTIONS_TABLE` | nomes das tabelas |
| `SQS_QUEUE_NAME`, `SQS_DLQ_NAME` | nomes das filas (padrão `fiap-notifications` e `fiap-notifications-dlq`) |
| `SQS_VISIBILITY_TIMEOUT` | segundos até uma mensagem com falha voltar (padrão 10) |
| `EMAIL_PROVIDER` | `console` (padrão) ou `resend` |
| `NOTIFICATION_SOURCE` | valor gravado em `source` (padrão `lambda-local` no runner; a `Function` grava `lambda` quando a variável não existe) |

Em `global.aws.local.enabled=true` não há chaves AWS: os emuladores aceitam credenciais fictícias. O DynamoDB Local grava em um volume (`dynamodb-local-data`, `awsLocal.dynamodbStorage`; volume nomeado no Compose), então o que a Lambda local processou sobrevive a reiniciar o pod; só se perde se o volume for apagado (`helm uninstall`).

**Processar e listar são configurações separadas.** O Helm define por onde passam as novas notificações: `global.notifications.processor` (`local`, `lambda` ou `both`) e `global.notifications.lambdaTarget` (`aws`, `local` ou `auto`; `auto` escolhe `local` quando `global.aws.local.enabled=true` e não há `global.aws.queueUrl`). A leitura não depende disso: cada fonte configurada é listável na sua aba. O `notifications-api` lê o Postgres sempre que tem o schema configurado, o DynamoDB Local quando `global.aws.local.enabled=true` e o DynamoDB da AWS quando `global.aws.notificationsTable` e `aws.reader.*` estão definidos. As duas pilhas podem coexistir, e `lambdaTarget=local` exige `global.aws.local.enabled=true`.

| Variável do `notifications-api` | Para quê |
|---|---|
| `Notifications__Processor` | quem processa: `local`, `lambda` ou `both` |
| `Notifications__LambdaTarget` | qual Lambda recebe as novas: `aws` ou `local` (vazio escolhe a que estiver configurada) |
| `Dynamo__NotificationsTable`, `Dynamo__Region` | DynamoDB na AWS (fonte `lambda`), com as chaves do usuário reader |
| `DynamoLocal__ServiceUrl`, `DynamoLocal__NotificationsTable` | DynamoDB Local (fonte `lambda-local`) |

`GET /api/notifications/admin/sources` informa, por fonte, `state`, `reason`, `detail` e `processing`; `GET /api/notifications/admin?source=` lista uma fonte (409 se não configurada, 503 se não legível). Detalhes em [eventos do sistema](../diagrams/system-events.md).

### Pods

| Configuração | Pods |
|---|---|
| `local` | 14: Postgres, RabbitMQ, MongoDB, Redis, Prometheus, Grafana, Kong, os seis serviços e o frontend |
| `lambda` ou `both` na AWS real | 15 (acrescenta o `sqs-bridge`) |
| `global.aws.local.enabled=true` | +3 (ElasticMQ, DynamoDB Local e o runner), qualquer que seja o processador, para a aba da Lambda local poder listar |
| `lambda` ou `both` com AWS local | 18 (os 14, o `sqs-bridge` e os 3 da pilha local) |

### Roteamento do gateway

| Caminho | Destino |
|---|---|
| `/api/users/*` | `users-api` (login, cadastro e config são públicos) |
| `/api/catalog/*`, `/api/quotations/*` | `catalog-api` |
| `/api/orders/*`, `/api/library` | `orders-api` (`/api/orders/{id}/stream` é o SSE) |
| `/api/payments/*` | `payments-api` (admin; `/checkout/{orderId}` é do jogador; `/webhooks/{provider}` é público) |
| `/api/notifications/*` | `notifications-api` (admin; cada item traz o `source`) |
| `/api/platform/*` | `platform-api` (admin; único serviço com RBAC de cluster) |
| `/grafana` | Grafana, sem JWT (o Prometheus não é exposto) |
| `/*` | `frontend` |

O `platform-api` tem um `Role` com `get`, `list` e `watch` em `pods`, restrito ao namespace.

### Segurança

- **Segredos.** Nenhum segredo vai para o repositório. `scripts/gen-secrets.sh` gera senhas aleatórias e o par de chaves RSA em `secrets.local.yaml` (Helm) ou `compose/.env` (Compose), ambos ignorados pelo git, e o chart recusa a instalação enquanto faltar algum (`templates/validate.yaml` lista o que falta). Toda variável de ambiente sensível usa `secretKeyRef`.
- **TLS** no Kong é opcional (`kong.tls.enabled`); ligado, o cookie ganha `Secure` e as respostas trazem HSTS.
- **Rede.** O k3s aplica `NetworkPolicy` por conta própria. No kind o CNI padrão ignora as políticas, então o cluster sobe sem ele e com o Calico. São 12 políticas de entrada (negação por padrão no namespace, mais liberações que reproduzem as setas da topologia) e 2 de saída: os serviços falam só com DNS, com os pods do namespace nas portas que usam e com a internet na porta 443, sem faixas privadas. No modo AWS local entram mais duas, para o ElasticMQ e o DynamoDB Local.
- **Contêineres.** Os contêineres de aplicação rodam sem capabilities (`drop: ["ALL"]`), sem escalada de privilégio e como usuário não root. Postgres e RabbitMQ ficam de fora, porque suas imagens oficiais precisam de root na partida. Todas as cargas declaram `requests` e `limits`.
- **Frontend.** O `nginx.conf` serve `Content-Security-Policy` restrita ao que a SPA carrega, além de `X-Content-Type-Options`, `X-Frame-Options: DENY` e `Referrer-Policy`.
- Relatório completo: [`SECURITY_REPORT.md`](../security/SECURITY_REPORT.md).

### CI/CD

Cada repositório tem um `.github/workflows/ci.yml` com `build-and-test` (com cobertura e um piso de 40% de linhas), `dependency-audit` (falha com pacote NuGet vulnerável) e, em push na `main`, a construção e a publicação da imagem no GHCR, depois de um scan de vulnerabilidades. O `notifications-function` também publica a imagem do runner local e redeploya a stack da Lambda com `sam deploy`; sem as chaves AWS nos segredos do GitHub, esse passo é pulado.

## 9. O que mudou da Fase 2 para a Fase 3

A Fase 2 entregou os microsserviços com nginx-ingress, Postgres, RabbitMQ e notificações processadas dentro do cluster (9 pods, só em kind). A Fase 3 acrescentou o que segue; o desenho da diferença está em [`evolution-phase-2-to-3.md`](../diagrams/evolution-phase-2-to-3.md). Cada funcionalidade nova tem seu documento em [`features/`](../features/README.md).

| Item | Fase 2 | Fase 3 | Por quê |
|---|---|---|---|
| Ponto de entrada | nginx-ingress, só roteia | **Kong** valida o JWT RS256 com a chave pública, limita a taxa e põe um id de correlação | uma porta só, com a autenticação aplicada antes de qualquer serviço |
| Notificações | o `notifications-api` consome o evento, envia e grava no Postgres | **função serverless**: `sqs-bridge` (RabbitMQ → SQS), função acionada pela fila, DynamoDB; o `notifications-api` só lê. Um parâmetro escolhe entre `local`, `lambda` e `both` | tirar um contêiner sempre ligado do caminho e mostrar o gatilho por fila |
| Onde roda a parte serverless | não existia | AWS real ou local (ElasticMQ, DynamoDB Local, runner) | rodar o fluxo inteiro sem conta na nuvem |
| Persistência | só PostgreSQL | PostgreSQL **mais MongoDB** (avaliações) | avaliações são dado flexível e não transacional |
| Cache | nenhum | **Redis** no `catalog-api`, tolerante a falhas | reduzir leituras no banco |
| Avaliações | não existiam | estrelas, comentário, nota por evento, ordenar e filtrar por nota, etiqueta *comprou*, moderação | funcionalidade que usa o MongoDB de ponta a ponta |
| Observabilidade | logs | **Prometheus e Grafana**, `/metrics` em `users-api` e `catalog-api`, dashboard provisionado | latência, volume e erros em tempo real |
| Segredos | valores de exemplo no repositório | nenhum segredo no repositório; geração local e instalação que recusa o que falta | não publicar credenciais |
| Sessão e JWT | HS256 com segredo compartilhado, token no navegador | **RS256** (só o `users-api` assina) e sessão em cookie `HttpOnly; SameSite=Strict` com proteção contra CSRF; TLS opcional | um serviço comprometido não forja tokens, e um script injetado não lê o token |
| Rede | 5 políticas, todas de entrada | 12 de entrada e 2 de saída | os novos serviços e o controle de para onde cada pod pode ir |
| Testes | unitários com repositório mockado | + integração com Postgres, MongoDB, DynamoDB Local e ElasticMQ reais, e o `smoke.sh` de ponta a ponta | provar constraints, índices e consultas contra os bancos de verdade |
| Onde roda | só kind | qualquer Kubernetes (k3s verificado) ou Docker Compose | o kind é instável em algumas máquinas |
