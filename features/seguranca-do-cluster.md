# Segurança do cluster e da cadeia de entrega

Cada pod roda com o mínimo de privilégio, a rede entre pods é fechada por política, e o CI barra dependência vulnerável e imagem com falha corrigível antes de publicar.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Rede | 5 políticas de entrada | 12 de entrada e 2 de saída (mais 2 de entrada para a pilha local da AWS) |
| Pods | `runAsNonRoot`, limites de recurso, capabilities removidas e sem token do Kubernetes | acrescenta seccomp `RuntimeDefault` e sistema de arquivos raiz somente leitura |
| CI | build e testes | auditoria de dependências, scan de imagem antes do push, ações fixadas por SHA, Dependabot |
| Verificação | testes funcionais | `security-test.sh`: ataques reais contra o gateway local |
| Host com AppArmor empilhado | não aparecia | chave `global.appArmorUnconfined` para `postgres`, `mongo` e os serviços .NET |

## Como ver funcionando

```bash
kubectl -n fiap-games get networkpolicy                          # 14 políticas
kubectl -n fiap-games get pod -l app=users-api -o jsonpath='{.items[0].spec.securityContext}{"\n"}{.items[0].spec.containers[0].securityContext}{"\n"}'

# A saída é filtrada: de dentro do catalog-api, o endereço de metadados e a porta 80 externa ficam bloqueados
kubectl -n fiap-games exec deploy/catalog-api -c catalog-api -- bash -c 'for h in 169.254.169.254:80 1.1.1.1:80; do timeout 3 bash -c "echo > /dev/tcp/${h%:*}/${h#*:}" 2>/dev/null && echo "$h ABRIU" || echo "$h bloqueado"; done'

cd orchestration && scripts/security-test.sh http://localhost:30080   # só contra o seu próprio ambiente
journalctl -k | grep -E 'apparmor="DENIED"|general protection'      # sinais negados pelo AppArmor, quando existirem
```

## Como é construído

- **Rede:** `orchestration/templates/network-policy.yaml`. Entrada: negar tudo; Kong é o único que fala com os serviços (`allow-kong-to-apps`); só os serviços com banco chegam ao Postgres, ao Mongo (catálogo) e ao Redis (catálogo); só os serviços que publicam ou consomem eventos chegam ao RabbitMQ; o Prometheus raspa só os dois serviços instrumentados; o Grafana só é alcançado pelo Kong. Saída (`egress-apps`): DNS, as portas do namespace (5432, 5672, 27017, 6379, 8080) e 443 externo com as faixas privadas excluídas. `platform-api` fica fora da política de saída porque fala com a API do Kubernetes. O `kind` precisa do Calico para aplicar política; o k3s aplica sozinho.
- **Pods dos serviços** (`*/k8s/templates/deployment.yaml`): `runAsNonRoot` com UID numérico 1654, seccomp `RuntimeDefault`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, requests e limits, e `automountServiceAccountToken: false` (exceto o `platform-api`, que tem dois Roles restritos ao namespace e nenhum ClusterRole).
- **Infraestrutura:** Postgres, MongoDB e RabbitMQ recebem seccomp e política de rede, mas não o sistema de arquivos somente leitura, porque as imagens oficiais exigem entrypoint com root.
- **CI** (`.github/workflows/ci.yml` de cada repositório): job `dependency-audit` que falha com `dotnet list package --vulnerable --include-transitive`; scan `trivy` da imagem construída (alta e crítica corrigíveis, `exit-code: 1`) antes do push; ações fixadas por SHA e `permissions: contents: read`. `.github/dependabot.yml` abre PRs semanais de NuGet, Docker e GitHub Actions.
- **AppArmor empilhado:** num host cujo perfil `cri-containerd` empilhado nega sinais entre processos do mesmo contêiner, o `postgres` e o `mongo` caem com `could not signal for checkpoint` e os serviços .NET, com saída 139. A causa dos serviços .NET é o `SIGRTMIN` que o runtime envia às próprias threads para pausar o GC. A chave `global.appArmorUnconfined` coloca `appArmorProfile: Unconfined` só nesses pods.

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `global.appArmorUnconfined` | `false` | roda sem o perfil AppArmor o `postgres`, o `mongo`, os seis serviços .NET, o `sqs-bridge` e o runner da Lambda local; seccomp, root-fs somente leitura, capabilities removidas e usuário não-root continuam |

Teste do host: `kubectl run t --image=alpine --rm -it --restart=Never -- sh -c 'sleep 9 & kill $!'`; `Permission denied` indica o problema.

## Verificação

- `scripts/security-test.sh`: autenticação (token forjado, adulterado e reutilizado após o logout), autorização (jogador B contra os dados do A e a superfície de admin), entrada (injeção, malformada, grande), abuso (força bruta, limite de taxa, métodos, CORS), exposição (cabeçalhos, páginas de erro, arquivos estáticos, ferramentas internas) e webhooks. Resultado medido no k3s local: 83 ok, 0 achados, 1 nota (o 409 no cadastro de e-mail existente).
- Smoke com `appArmorUnconfined=true`: 12 rodadas seguidas em 60/60, sem queda de pod e sem negativa nova no log do kernel.
- Relatório completo, riscos aceitos e o que não foi coberto: [`SECURITY_REPORT.md`](../security/SECURITY_REPORT.md).

## Decisões

- [Entrada 84](../spec/notes.md): bloqueio de conta, `securityContext` e revogação de token.
- [Entrada 93](../spec/notes.md): Calico e `NetworkPolicy` reais, limites de recurso, capabilities removidas.
- [Entrada 110](../spec/notes.md): vulnerabilidades corrigidas, endurecimento das imagens e dos pods, política de saída, testes dinâmicos.
- [Entrada 103](../spec/notes.md): o perfil AppArmor empilhado e a chave de contorno.
- [Entrada 120](../spec/notes.md): a mesma chave passa a cobrir os serviços .NET.

## Limites

- A chave do AppArmor reduz o confinamento dos pods em que atua; fica desligada por padrão e só se liga no host afetado.
- As imagens do próprio sistema usam `latest` com `Always`, por simplicidade da demonstração; não há registro privado.
- Os dados da AWS (DynamoDB sem recuperação pontual, sem chave própria) são de demonstração.
- A política de saída não cobre o `platform-api`.
