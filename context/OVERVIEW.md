# FIAP Games — Visão geral

FIAP Games é uma loja de jogos digitais. Um usuário se cadastra, navega pelo catálogo, avalia jogos, monta um carrinho, paga e passa a ter os jogos na biblioteca. Um administrador acompanha pedidos, pagamentos, notificações e a saúde do sistema.

O sistema substitui o [`base-project`](https://github.com/KainanGuerra/fiap-games), um monólito modular em .NET com Usuários e Jogos. A arquitetura mudou, as práticas continuam as mesmas: DDD, Clean Architecture e BDD. A fronteira é que mudou: cada contexto (Usuários, Catálogo, Pedidos, Pagamentos, Notificações) virou um repositório, um schema de banco e um deployável próprios, e eles só se falam por eventos. A única exceção é uma chamada HTTP do `orders-api` ao `catalog-api` para ler o preço de cada jogo, porque ali a consistência precisa ser imediata.

## O que o sistema entrega

**Compra orientada a eventos.** Um pedido nasce `Pending` e termina `Paid` ou `Failed`, sempre nessa direção. O pedido, o pagamento e a notificação passam por RabbitMQ com outbox transacional, e todo consumidor é idempotente, então uma entrega repetida não altera um pedido já resolvido.

**Dados isolados por serviço.** Há uma instância de Postgres, e cada serviço tem o próprio schema e o próprio role. O Postgres recusa uma consulta entre schemas, o que impede que um serviço leia os dados de outro mesmo por engano.

**Um único ponto de entrada.** O Kong recebe todo o tráfego externo, valida o JWT, aplica limite de requisições e roteia para os serviços. O JWT usa RS256: só o `users-api` assina. No navegador a sessão fica num cookie `HttpOnly`, com proteção contra CSRF.

**Dados que não cabem numa tabela.** As avaliações de jogos ficam no MongoDB. O catálogo usa Redis como cache. As notificações processadas pela função ficam no DynamoDB.

**Notificações com duas formas de processar.** O mesmo evento pode ser tratado dentro do cluster (`local`) ou por uma função serverless (`lambda`), alimentada por uma fila SQS. A função roda na AWS ou localmente, num runner com SQS e DynamoDB locais. A escolha é uma configuração (`global.notifications.processor`), e cada notificação registra quem a processou.

**Observabilidade.** O `users-api` e o `catalog-api` expõem métricas no formato Prometheus. O Grafana traz um dashboard com latência, volume por status HTTP e taxa de erro.

**Administração.** Duas visões de auditoria: a trilha de um pedido (eventos, pagamento e notificações) e a lista de todos os eventos do sistema, com filtros. Há ainda gerência de jogos, moderação de avaliações e a tela de saúde do sistema, que lista os pods e a versão de cada serviço.

**Compra e exibição.** Carrinho, checkout com resumo, preço em BRL ou em USD convertido ao vivo (só para exibição), código PIX quando há um gateway real, status do pedido em tempo real por Server-Sent Events, trava contra compra duplicada e remoção de jogos da biblioteca.

## Como o sistema roda

| Ambiente | Comando |
|---|---|
| Kubernetes local (k3s, kind ou minikube) | `helm install fiap-games . -f secrets.local.yaml`, em `orchestration/` |
| Docker Compose, sem Kubernetes | `make up`, em `orchestration/compose/` |

O sistema padrão sobe 14 pods: Postgres, RabbitMQ, MongoDB, Redis, Prometheus, Grafana, Kong, os seis serviços de backend e o frontend. Os passos completos estão em [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md).

## Onde continuar

- [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md): como o sistema é construído, serviço a serviço, e o que mudou da Fase 2 para a Fase 3.
- [`GETTING_STARTED.md`](../getting-started/GETTING_STARTED.md): subir o sistema, verificar e percorrer uma compra.
- [`notes.md`](../spec/notes.md): o motivo de cada decisão, com as alternativas rejeitadas (em inglês).
- [`instructions.md`](../spec/instructions.md) e [`bdd.md`](../spec/bdd.md): especificação e cenários de aceitação (em inglês).
- [`TEST_COVERAGE.md`](../test-coverage/TEST_COVERAGE.md) e [`SECURITY_REPORT.md`](../security/SECURITY_REPORT.md): testes e segurança.
- [`design/`](https://github.com/tc2-fiap/frontend/tree/main/design) do frontend: identidade visual.
