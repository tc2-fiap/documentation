# Funcionalidades

O que a Fase 3 acrescentou ou mudou em relação à Fase 2, uma funcionalidade por documento. Todos seguem o mesmo roteiro: o que é, o que mudou da Fase 2 para a Fase 3, como ver funcionando, como é construído, configuração, verificação, decisões relacionadas e limites.

Para o desenho do sistema inteiro, veja [`ARCHITECTURE.md`](../architecture/ARCHITECTURE.md) (a seção 9 resume a diferença entre as fases) e [`evolution-phase-2-to-3.md`](../diagrams/evolution-phase-2-to-3.md). O porquê de cada escolha está no [`notes.md`](../spec/notes.md), citado em cada documento pelo número da entrada.

## Entrada, sessão e segurança

| Funcionalidade | O que mudou | Decisões |
|---|---|---|
| [Gateway Kong](api-gateway-kong.md) | O nginx-ingress só roteava; o Kong valida o JWT na borda, limita a taxa e põe um id de correlação | 99 |
| [Sessão em cookie e JWT RS256](sessao-cookie-rs256.md) | Do HS256 com segredo compartilhado e token no navegador para RS256 (só o `users-api` assina) e cookie `HttpOnly; SameSite=Strict` com proteção contra CSRF | 111 |
| [Segredos e TLS](segredos-e-tls.md) | Nenhum segredo no repositório: geração local, instalação que recusa o que falta e TLS opcional no gateway | 110, 111 |
| [Segurança do cluster](seguranca-do-cluster.md) | Políticas de rede de entrada e de saída, contêineres endurecidos, auditoria de dependências e de imagens no CI | 103, 110, 120 |

## Notificações

| Funcionalidade | O que mudou | Decisões |
|---|---|---|
| [Notificações serverless](notificacoes-serverless.md) | De um contêiner sempre ligado para uma função acionada por fila (SQS, Lambda, DynamoDB), com um parâmetro que escolhe quem processa | 102, 104, 105, 106, 117 |
| [AWS local](aws-local.md) | O mesmo fluxo sem conta na nuvem: ElasticMQ, DynamoDB Local (em volume) e um runner que executa a mesma função | 114, 119 |
| [Notificações por fonte](notificacoes-por-fonte.md) | A tela de admin lista cada fonte em sua própria aba e explica por que uma fonte não pode ser lida | 117, 118 |

## Dados e desempenho

| Funcionalidade | O que mudou | Decisões |
|---|---|---|
| [Avaliações de jogos](avaliacoes-jogos.md) | Novo: estrelas, comentário, nota recalculada por evento, etiqueta *comprou* e moderação, no MongoDB | 100, 108, 109 |
| [Cache Redis](cache-redis.md) | Novo: cache distribuído no catálogo, tolerante a falhas | 100 |

## Operação e qualidade

| Funcionalidade | O que mudou | Decisões |
|---|---|---|
| [Observabilidade](observabilidade.md) | Prometheus e Grafana, `/metrics` no `users-api` e no `catalog-api`, dashboard provisionado | 101 |
| [Testes de integração](testes-de-integracao.md) | Além dos unitários, testes contra Postgres, MongoDB, DynamoDB Local e ElasticMQ reais | 113, 115 |
| [Ambientes de execução](ambientes-de-execucao.md) | O chart roda em qualquer Kubernetes (k3s verificado) e em Docker Compose, não só no `kind` | 103, 120 |

## Integrações com serviços de terceiros

Notas de referência das APIs externas usadas pelo `catalog-api` e pelo `payments-api`, em inglês. Ficam aqui por descreverem rotas e formatos de resposta que não cabem na arquitetura.

| Documento | Conteúdo | Decisões |
|---|---|---|
| [`quotation-feature.md`](quotation-feature.md) | Cotação USD/BRL só para exibição: Frankfurter com ExchangeRate-API de reserva | 39 |
| [`payment-gateway-simulate.md`](payment-gateway-simulate.md) | AbacatePay e Mercado Pago atrás de uma cadeia de gateways, com confirmação por polling | 38 |

O que ainda não foi construído está em [`next-phase/`](../next-phase/next-phase.md), incluindo a ideia de eventos internos com MediatR, que antes ficava aqui.
