# Relatório de segurança — varredura e tratamento (fases 0 a 4)

**Estado:** todas as fases concluídas: base (0), vulnerabilidades conhecidas (1), endurecimento (2), mudanças de design (3) e testes dinâmicos (4). As decisões estão nas entradas 110 e 111 de [`notes.md`](../spec/notes.md).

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

- ~~Grafana público com a senha de desenvolvimento conhecida~~ **resolvido pela fase 3**: não há mais senha de desenvolvimento, e `security-test.sh` confirma que a antiga é recusada.
- ~~Reinícios inexplicados do `users-api` (código 139)~~ **causa encontrada, mitigada pela chave `global.appArmorUnconfined`** ([`notes.md`](../spec/notes.md) 120). O `journalctl -k` registra, no instante da queda, `apparmor="DENIED" operation="signal" signal=rtmin` seguido de `general protection fault` em `libc`: o perfil AppArmor empilhado deste nó (Ubuntu 26.04, kernel 7.0, k3s) nega o sinal que o .NET envia entre as próprias threads para pausar o GC. Não é provocável por um cliente (o pod caiu também sem tráfego), então não é negação de serviço. Com a chave ligada nos serviços .NET, 12 rodadas do `smoke.sh` (60/60) não geraram nenhuma queda nem negativa nova no kernel; a confirmação definitiva é observar por mais tempo (`journalctl -k | grep -E 'apparmor="DENIED"|general protection'`). Antes da correção, o histórico do kernel mostrava 335 quedas do `dotnet` em um único boot do cluster.

## 6. Fase 3: mudanças de design (feitas)

Mudanças de design (entrada 111 do `notes.md`). (1) **Segredos gerados**: nenhuma senha ou chave no repositório, `helm install` falha sem `secrets.local.yaml`, e as senhas de desenvolvimento antigas, que continuam no histórico do git, estão **declaradas queimadas**. (2) **JWT RS256**: só o `users-api` tem a chave privada; os validadores aceitam apenas RS256. (3) **Cookie `HttpOnly; SameSite=Strict`** no lugar do `localStorage`, com proteção CSRF (`X-Requested-With` e `Sec-Fetch-Site`). (4) **TLS opcional** no Kong com HSTS (`kong.tls.enabled`).

**Medido no k3s local, após recriar o banco (14 pods, 0 reinícios):** `scripts/smoke.sh` **50/50** (inclui 8 checagens de cookie e CSRF) e `scripts/security-test.sh` **83 ok, 0 achados, 1 nota** (o 409 no cadastro de e-mail existente, já aceito). Testes (medidos em 02/12/2026, depois da cobertura da `notes.md` 113): 437 passam e nenhum é ignorado, entre eles os de RS256, confusão de algoritmo e CSRF do cookie, agora também contra o `Program.cs` real de cada serviço.

**Não verificado:** o TLS foi renderizado pelo Helm, mas não foi ligado num cluster; o Docker Compose foi validado (`docker compose config`, `render.sh`) mas não subido; o fluxo visual do navegador (login pelo cookie na interface) foi compilado, não exercitado; a rotação da chave JWT é manual e invalida todas as sessões; o cluster demo agora roda com `processor=local` (as chaves AWS da instalação anterior se perderam com o `helm uninstall`).

## 7. O que **não** foi coberto

A conta AWS real (as permissões do usuário de deploy do CI são largas e não foram alteradas, pois isso é feito pelo usuário); testes de carga; engenharia social; o navegador do usuário (as telas foram compiladas, não exercitadas); imagens publicadas no GHCR (foram medidas as construídas localmente, e as publicadas serão substituídas quando o CI rodar); `kind` e Docker Compose com as mudanças desta rodada.
