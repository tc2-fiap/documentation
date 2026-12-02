# Relatório de segurança — varredura e tratamento (fases 0, 1, 2 e 4)

**Estado:** concluídas as fases de varredura de base (0), vulnerabilidades conhecidas (1), endurecimento sem mudança de comportamento (2) e testes dinâmicos (4). **A fase 3 (mudanças de design) está adiada** e é listada no fim. Decisão e justificativas em [`../spec/notes.md`](../spec/notes.md) 110. Tudo foi medido em 2026-12-02 no cluster k3s de demonstração, com as ferramentas rodando em contêineres Docker.

## 1. O que foi coberto, e como

| Área | Ferramenta ou método | Resultado |
|---|---|---|
| Dependências .NET (diretas e transitivas) | `dotnet list package --vulnerable --include-transitive`, em cada um dos 8 repositórios | achado e corrigido (seção 3) |
| Dependências npm | `npm audit` | 4 vulnerabilidades, corrigidas pelo `npm audit fix` do lockfile: 0 |
| Imagens de contêiner (SO e bibliotecas) | trivy sobre as 8 imagens construídas | 0 alta/crítica após as correções |
| Sistema de arquivos, Helm, Dockerfiles, Terraform | trivy `fs` (vuln, secret, misconfig), hadolint | 171 achados de configuração (seção 4) |
| Segredos | gitleaks no **histórico completo** de cada repositório | limpo nos 11 |
| SAST | semgrep (OWASP, C#, TypeScript, Dockerfile, secrets) | 62 avisos de Actions por tag mutável (corrigidos) e 3 de IaC; **nada em C# ou TypeScript**, mas a cobertura de C# do semgrep é limitada |
| GitHub Actions | semgrep e zizmor | permissões amplas e tags mutáveis (corrigidos) |
| Dinâmico, contra o k3s local | [`orchestration/scripts/security-test.sh`](https://github.com/tc2-fiap/orchestration/blob/main/scripts/security-test.sh) | 78 verificações ok, 1 achado aberto (Grafana), 2 notas |

## 2. Linha de base (antes das correções)

- **.NET:** `System.Security.Cryptography.Pkcs` 9.0.0 (alta, GHSA-846f-f764-76mx) nos projetos de 5 serviços e `System.Security.Cryptography.Xml` 9.0.0 (alta, GHSA-37gx-xxp4-5rgx) nos projetos de teste.
- **Imagens:** `frontend` (`nginx:1.27-alpine`, Alpine 3.21): 3 críticas e 74 altas (openssl, libxml2, libexpat, curl). Imagem antiga do `payments-api`: 18 altas e 2 críticas (runtime ASP.NET 10.0.12 e `apt`). As imagens .NET construídas mais recentemente já estavam limpas.
- **Infraestrutura (trivy):** 31 altas, 51 médias, 89 baixas, quase todas em `orchestration` (pods sem `readOnlyRootFilesystem` e sem seccomp, imagens `:latest`, portas de host) e 4 em `notifications-function` (SQS sem criptografia, DynamoDB sem PITR).
- **CI:** 62 usos de Actions por tag mutável e permissões do token amplas em todos os workflows.
- **Código:** busca do catálogo, de usuários (admin) e de pedidos (admin) aceitavam curingas `%` e `_` do usuário (LIKE injection, severidade baixa).

## 3. Corrigido e reverificado

| Item | Correção | Verificação |
|---|---|---|
| `Pkcs`/`Xml` 9.0.0 | `Microsoft.EntityFrameworkCore.Design` com `PrivateAssets=all` e os dois pacotes elevados à 10.0.15 (corrigidos desde a 10.0.13) | `dotnet list package --vulnerable` sem achados em 10 projetos; 5 suítes de teste passam |
| `frontend` (npm) | `npm audit fix` (react-router 7.18.7, vite 8.4.1, source-map-js 1.3.0) | `npm audit` = 0; build e lint passam |
| Imagem do `frontend` | `nginx:stable-alpine` fixado por digest e `apk upgrade` | trivy: 0 alta/crítica |
| Imagens .NET | bases fixadas por digest, `apt-get upgrade`, `USER 1654` numérico | trivy: 0 alta/crítica nas 7 |
| CI | `uses:` por SHA, `permissions: contents: read`, job `dependency-audit` que falha, scan trivy antes do push, `dependabot.yml` em 10 repositórios | YAML validado; **o CI ainda não rodou com estas mudanças** |
| SQS | `SqsManagedSseEnabled` no SAM e no Terraform | `sam validate --lint` e `terraform validate` ok |
| Pods | `readOnlyRootFilesystem`, `seccompProfile: RuntimeDefault` nos 8 serviços, seccomp na infraestrutura, `HOME` em `/tmp` | smoke 44/44 e 0 reinícios |
| Egress | `NetworkPolicy` de saída: DNS, portas do próprio namespace e só 443 externo, com faixas privadas excluídas | de dentro do `catalog-api`: `api.frankfurter.dev:443` abre; `1.1.1.1:80`, `169.254.169.254`, `10.43.0.1:443` bloqueados; cotação responde 200 |
| Kong | `request-size-limiting` (1 MB), limite de taxa de 30/min nas 3 rotas públicas de autenticação, `KONG_HEADERS=off` | corpo de 2 MB → 413; 429 no login; sem `Server`/`Via` |
| nginx | `server_tokens off`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy` | cabeçalhos presentes no teste dinâmico |
| ASP.NET | `Server: Kestrel` removido; Swagger só em Development ou com `Swagger__Enabled` | testes dinâmicos |
| LIKE | `LikePattern.Escape` nos 3 repositórios, com `ESCAPE '\'` | `title=%` deixou de listar tudo; 21 testes novos |

## 4. Riscos aceitos (com justificativa e condição de reabertura)

| Risco | Por que fica | Reabrir se |
|---|---|---|
| Imagens do próprio sistema com tag `:latest` (`KSV-0013`, 7 ocorrências) | o projeto publica `latest` e `sha-<commit>` e o chart usa `latest` com `Always` por simplicidade da demonstração | houver um ambiente que não seja de demonstração: fixar por digest na implantação |
| Imagens de infraestrutura de `docker.io` (`KSV-0125`) | são as imagens oficiais de Postgres, RabbitMQ, MongoDB, Redis, Kong, Prometheus e Grafana | houver um registro privado |
| Postgres, RabbitMQ e MongoDB sem `readOnlyRootFilesystem` e com entrypoint que precisa de root | as imagens oficiais exigem (`DISCOVERIES` 17); recebem seccomp e `NetworkPolicy` | a imagem passar a suportar |
| `hostPort` do Kong (`KSV-0024`) | só no modo `kind`; o k3s usa `nodePort` | o modo `hostPort` for usado fora de uma máquina de desenvolvimento |
| Sem `HEALTHCHECK` nas imagens (`DS-0026`) | as sondas do Kubernetes fazem esse papel; a imagem `aspnet` não traz `curl` | o Compose precisar de healthcheck por contêiner |
| DynamoDB sem PITR e sem chave própria (`AWS-0024`, `AWS-0025`) e logs sem CMK | PITR e KMS custam, e o foco do projeto é custo zero; os dados são de demonstração | os dados deixarem de ser de demonstração |
| Lambda sem X-Ray | idem | idem |
| `platform-api` sem política de saída | fala com a API do Kubernetes, cujo endereço varia entre clusters | o endereço puder ser fixado |
| `AllowedHosts: *` | o gateway e as `NetworkPolicy` são a fronteira; restringir quebraria as sondas | houver exposição direta dos serviços |
| Cadastro com e-mail existente responde 409 | revela que o e-mail existe, compromisso usual | a política de privacidade exigir o contrário |
| Falhas de runtime do `users-api` (seção 5) | sem causa conhecida | ver seção 5 |

## 5. Abertos

- **Grafana público em `/grafana` com a senha de desenvolvimento conhecida** (achado do teste dinâmico). Será resolvido pela fase 3 (segredos gerados).
- **Reinícios inexplicados do `users-api`** (código 139). O log do kernel mostra `abort()` chamado numa thread do pool do .NET (instrução `hlt` em `abort()` de `libc`), sem mensagem em stderr. Não foi reproduzido em 28 chamadas sequenciais nem durante o teste dinâmico, e 0 reinícios nas últimas execuções. Pode ser uma interação kernel 7.0, glibc e .NET desta máquina; **não foi provado**. Se for provocável por um cliente, é negação de serviço.

## 6. Adiado: fase 3 (mudanças de design)

Decididas e **ainda não feitas**: (1) segredos gerados em vez de versionados (as senhas de desenvolvimento antigas ficam declaradas queimadas, pois continuam no histórico do git), (2) JWT assimétrico, de modo que só o `users-api` possa assinar, (3) token em cookie `HttpOnly; SameSite=Strict` em vez de `localStorage`, com proteção contra CSRF, e (4) TLS opcional no gateway. Exigem recriar o banco do cluster de demonstração e substituem as decisões 19 e 93 do `notes.md`.

## 7. O que **não** foi coberto

A conta AWS real (as permissões do usuário de deploy do CI são largas e não foram alteradas, pois isso é feito pelo usuário); testes de carga; engenharia social; o navegador do usuário (as telas foram compiladas, não exercitadas); imagens publicadas no GHCR (foram medidas as construídas localmente, e as publicadas serão substituídas quando o CI rodar); `kind` e Docker Compose com as mudanças desta rodada.
