# Fase 2 — documentação congelada

Esta pasta é um **instantâneo** de como a documentação estava **no fim da Fase 2** (a arquitetura de microsserviços com Ingress nginx, que roda só em `kind`, nove pods, e notificações processadas dentro do cluster). Ela existe para que a arquitetura inicial, com os diagramas originais, **não se perca** e possa ser comparada com a Fase 3, que é a atual.

> **Não edite estes arquivos.** Cada um é a cópia fiel do arquivo de mesmo nome no commit `e5e98fe` (o último antes de a documentação da Fase 3 ser escrita), alterada só por um aviso no topo e pelos links relativos, ajustados para continuarem resolvendo. Se algo da Fase 2 estiver errado, o lugar de registrar isso é o `spec/notes.md`, que é cumulativo.

Como foi gerado (e como conferir):

```bash
git show e5e98fe:<caminho> > phase-2/<caminho>
diff <(git show e5e98fe:<caminho>) phase-2/<caminho>   # só o aviso e os links aparecem
```

## O que há aqui, e onde está o equivalente na Fase 3

| Fase 2 (congelado) | Fase 3 (atual) | O que mudou |
|---|---|---|
| [`architecture/ARCHITECTURE.pt-BR.md`](architecture/ARCHITECTURE.pt-BR.md) | [`../architecture/ARCHITECTURE.pt-BR.md`](../architecture/ARCHITECTURE.pt-BR.md) | Kong no lugar do nginx-ingress, MongoDB, Redis, Prometheus/Grafana, notificações por Lambda ou local |
| [`context/OVERVIEW.pt-BR.md`](context/OVERVIEW.pt-BR.md) | [`../context/OVERVIEW.pt-BR.md`](../context/OVERVIEW.pt-BR.md) | Escopo e entregáveis da Fase 3 |
| [`getting-started/GETTING_STARTED.pt-BR.md`](getting-started/GETTING_STARTED.pt-BR.md) | [`../getting-started/GETTING_STARTED.pt-BR.md`](../getting-started/GETTING_STARTED.pt-BR.md) | Subir em `kind`, k3s, minikube ou Docker Compose; escolher quem processa as notificações |
| [`spec/instructions.md`](spec/instructions.md) | [`../spec/instructions.md`](../spec/instructions.md) | Seções novas ou alteradas pela Fase 3 estão marcadas na tabela de fases dele |
| [`diagrams/service-topology.md`](diagrams/service-topology.md) | [`../diagrams/service-topology.md`](../diagrams/service-topology.md) | Topologia completa da Fase 3 |
| [`diagrams/registration-flow.md`](diagrams/registration-flow.md) | [`../diagrams/registration-flow.md`](../diagrams/registration-flow.md) | Cadastro com os dois processadores de notificação |
| [`diagrams/purchase-flow.md`](diagrams/purchase-flow.md) | [`../diagrams/purchase-flow.md`](../diagrams/purchase-flow.md) | Compra com os dois processadores de notificação |
| [`diagrams/audit-trail.md`](diagrams/audit-trail.md) | [`../diagrams/audit-trail.md`](../diagrams/audit-trail.md) | A notificação traz o `source` |
| [`diagrams/system-events.md`](diagrams/system-events.md) | [`../diagrams/system-events.md`](../diagrams/system-events.md) | Idem |

Para ver a **diferença exata** entre as duas fases num único desenho, abra [`../diagrams/evolution-phase-2-to-3.md`](../diagrams/evolution-phase-2-to-3.md).

## O que **não** foi congelado, de propósito

O `spec/notes.md` (registro de decisões, só de acréscimo), o `spec/bdd.md`, o `discovers/`, o `technical-assessment/`, o `test-coverage/` e o `next-phase/` são **cumulativos**: as entradas da Fase 2 e da Fase 3 convivem nele, cada uma com seu número. Duplicá-los só criaria dois registros que podem divergir.
