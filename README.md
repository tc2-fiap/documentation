# FIAP Games

Plataforma de venda de jogos digitais, construída como um sistema distribuído: seis serviços de backend em .NET, um frontend em React e um chart Helm que sobe tudo em Kubernetes local (ou em Docker Compose). Os serviços conversam por eventos (RabbitMQ) e entram pelo navegador através de um único gateway Kong.

Este repositório, `documentation`, guarda a especificação, o registro de decisões e os guias. O código vive em outros dez repositórios sob [`github.com/tc2-fiap`](https://github.com/tc2-fiap).

## Subir o sistema

Com Docker, `kubectl` e Helm, e os repositórios clonados lado a lado (o [guia](getting-started/GETTING_STARTED.md) tem o passo a passo):

```bash
cd orchestration
scripts/gen-secrets.sh                       # senhas e chaves aleatórias, fora do git
helm dependency update
helm install fiap-games . -f secrets.local.yaml
scripts/smoke.sh http://localhost            # verificação ponta a ponta
```

Sem Kubernetes: `cd orchestration/compose && make up`.

As notificações têm três formas de rodar, escolhidas por configuração:

| Modo | Quem processa | Configuração |
|---|---|---|
| `local` (padrão) | o `notifications-api`, gravando no Postgres | nenhuma |
| `lambda`, AWS local | a função `notifications-function` rodando num runner, com SQS (ElasticMQ) e DynamoDB Local | Helm: `--set global.notifications.processor=lambda --set global.aws.local.enabled=true`. Compose: `make local-aws` |
| `lambda`, AWS | a AWS Lambda, alimentada por SQS, gravando no DynamoDB (us-east-2) | fila, tabela e chaves de acesso, em [`AWS_DEPLOY_WALKTHROUGH.md`](technical-assessment/AWS_DEPLOY_WALKTHROUGH.md) |

`both` liga o `local` e o `lambda` ao mesmo tempo, e cada evento gera duas notificações. Toda notificação traz um campo `source`: `local` (processada no cluster), `lambda` (a função na AWS) ou `lambda-local` (a mesma função no runner local), e a tela de admin lista cada fonte na sua aba. O Helm define só por onde passam as novas (`global.notifications.processor` e `global.notifications.lambdaTarget`); listar é independente, e cada fonte configurada tem a sua aba.

## Onde ler

| Para | Leia |
|---|---|
| Rodar, verificar e fazer uma compra | [`GETTING_STARTED.md`](getting-started/GETTING_STARTED.md) |
| Subir em kind ou minikube, trocar o modo das notificações, usar a API pelo terminal, resolver um problema | os guias ao lado de `GETTING_STARTED.md`, listados no fim dele: [`clusters.md`](getting-started/clusters.md), [`notificacoes.md`](getting-started/notificacoes.md), [`testes-e-terminal.md`](getting-started/testes-e-terminal.md), [`solucao-de-problemas.md`](getting-started/solucao-de-problemas.md) |
| Entender o que o sistema faz | [`OVERVIEW.md`](context/OVERVIEW.md) |
| Ver como é construído e o que mudou da Fase 2 para a Fase 3 | [`ARCHITECTURE.md`](architecture/ARCHITECTURE.md) e [`evolution-phase-2-to-3.md`](diagrams/evolution-phase-2-to-3.md) |
| Ver os diagramas (topologia, fluxos de compra, cadastro e avaliações, notificações) | [`diagrams/`](diagrams/) |
| Saber por que uma decisão foi tomada | [`notes.md`](spec/notes.md) (registro de decisões, em inglês) |
| Ler a especificação e os critérios de aceitação | [`instructions.md`](spec/instructions.md) e [`bdd.md`](spec/bdd.md) (em inglês) |
| Conferir cobertura de testes | [`TEST_COVERAGE.md`](test-coverage/TEST_COVERAGE.md) |
| Ler a revisão de segurança | [`SECURITY_REPORT.md`](security/SECURITY_REPORT.md) |
| Reimplantar um serviço e confirmar que a mudança chegou | [`DEPLOY_VERIFICATION.md`](technical-assessment/DEPLOY_VERIFICATION.md) |
| Implantar as notificações na AWS | [`AWS_DEPLOY_WALKTHROUGH.md`](technical-assessment/AWS_DEPLOY_WALKTHROUGH.md) |
| Diagnosticar o `kind` que não sobe | [`KIND_STARTUP_FAILURE.md`](technical-assessment/KIND_STARTUP_FAILURE.md) |
| Ver conceitos e armadilhas encontrados na construção | [`DISCOVERIES.md`](discovers/DISCOVERIES.md) |
| Ver o que vem depois | [`next-phase.md`](next-phase/next-phase.md) |
| Ver cada funcionalidade nova da Fase 3 (como funciona, como ver, como configurar) | [`features/`](features/README.md) |
| Ver como as APIs de terceiros foram integradas (cotação e pagamentos) | [`quotation-feature.md`](features/quotation-feature.md) e [`payment-gateway-simulate.md`](features/payment-gateway-simulate.md) |

## Repositórios

| Repositório | Responsabilidade |
|---|---|
| [`users-api`](https://github.com/tc2-fiap/users-api) | Cadastro, login, login com Google, emissão do JWT, papéis `Player` e `Admin` |
| [`catalog-api`](https://github.com/tc2-fiap/catalog-api) | Catálogo de jogos, avaliações (MongoDB), cache (Redis) e cotação USD/BRL |
| [`orders-api`](https://github.com/tc2-fiap/orders-api) | Pedidos, biblioteca do usuário e log de auditoria por pedido |
| [`payments-api`](https://github.com/tc2-fiap/payments-api) | Gateway de pagamento (simulado por padrão) e registros de pagamento |
| [`notifications-api`](https://github.com/tc2-fiap/notifications-api) | Notificações de boas-vindas e de compra: processa no cluster (`local`) ou lê o DynamoDB (`lambda`) |
| [`notifications-function`](https://github.com/tc2-fiap/notifications-function) | A função de notificações (AWS Lambda, com AWS SAM e Terraform) e o runner local que a executa fora da AWS, com SQS e DynamoDB locais |
| [`sqs-bridge`](https://github.com/tc2-fiap/sqs-bridge) | Encaminha dois eventos do RabbitMQ para a fila SQS |
| [`platform-api`](https://github.com/tc2-fiap/platform-api) | Introspecção dos pods do cluster para a tela de saúde do sistema (admin) |
| [`frontend`](https://github.com/tc2-fiap/frontend) | App React: catálogo, carrinho, checkout, biblioteca, avaliações e área de admin, em português e inglês |
| [`orchestration`](https://github.com/tc2-fiap/orchestration) | Chart Helm guarda-chuva, Docker Compose, Kong, Prometheus e Grafana, `smoke.sh`, `security-test.sh` e `test-all.sh` |

O monólito que este sistema substitui, o `base-project`, está em [`github.com/KainanGuerra/fiap-games`](https://github.com/KainanGuerra/fiap-games) e não é alterado.

## Convenções

- A documentação narrativa é um arquivo por assunto, em português. `instructions.md`, `notes.md` e `bdd.md` ficam em inglês: são a especificação e um registro de decisões que só recebe acréscimos.
- Cada repositório de código tem o próprio `README`, em inglês e português.
- Os repositórios de código são irmãos no disco; o chart do `orchestration` depende disso. Este repositório não precisa estar ao lado deles.
