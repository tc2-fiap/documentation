# Segredos gerados e TLS opcional

O repositório não contém nenhum segredo. Um script gera senhas e o par de chaves JWT na sua máquina, e o chart se recusa a instalar sem eles. O gateway pode ainda servir HTTPS com um certificado seu.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Senhas e chaves | valores de exemplo no `values.yaml`, nos `appsettings.Development.json` e nos `.env.example` | todos vazios no repositório; gerados por `scripts/gen-secrets.sh` |
| Instalação sem segredos | funcionava, com as senhas conhecidas | `helm install` falha listando o que falta |
| JWT | segredo HS256 compartilhado, no repositório | par RSA gerado; a privada só no `users-api` |
| Transporte | HTTP | HTTP por padrão; HTTPS no Kong com `kong.tls.enabled` |

As senhas antigas continuam no histórico do git e são tratadas como queimadas: o `security-test.sh` confere que a senha antiga do Grafana deixou de funcionar.

## Como ver funcionando

```bash
cd orchestration
scripts/gen-secrets.sh                 # cria secrets.local.yaml (modo 600), uma vez
scripts/gen-secrets.sh                 # de novo: recusa sobrescrever, avisa e sai com erro
helm template t . | head               # sem -f secrets.local.yaml: falha com a lista "Missing secrets"
helm install fiap-games . -f secrets.local.yaml
git check-ignore -v secrets.local.yaml compose/.env     # os dois são ignorados pelo git
```

Com TLS (certificado autoassinado para `localhost`), numa instalação nova:

```bash
scripts/gen-secrets.sh --tls
helm install fiap-games . -f secrets.local.yaml --set kong.expose.mode=nodePort
curl -k https://localhost:30443/api/users/config
```

## Como é construído

- **Gerador:** `orchestration/scripts/gen-secrets.sh`, só com `openssl`. Senhas de 28 caracteres aleatórios, senhas de admin e player que cumprem a política de cadastro, par RSA de 3072 bits. Escreve com `umask 077`.
- **Saídas:** `secrets.local.yaml` (Helm, `-f`) ou `compose/.env` (`--compose`; o `make up` do Compose chama o script na primeira vez). Os dois estão no `.gitignore`.
- **Recusa do que falta:** `orchestration/templates/validate.yaml` lista cada valor vazio (senhas do Postgres, Mongo, Redis, RabbitMQ e Grafana, chaves JWT, senhas de admin e player) e falha a instalação. O Compose passa `compose.render=true` porque só renderiza a configuração do Kong, do Prometheus e do Grafana.
- **Chaves JWT:** `jwt.privateKeyPem` vira o Secret `jwt-signing-key`; `jwt.publicKeyPem`, o ConfigMap `jwt-config`. Ver [sessão e RS256](sessao-cookie-rs256.md).
- **Quem lê os segredos:** `scripts/lib-credentials.sh` acha as credenciais em variáveis de ambiente, no `secrets.local.yaml` ou no `compose/.env` (`CREDENTIALS_FROM=compose` prefere o `.env`), para o `smoke.sh` e o `security-test.sh`.
- **TLS:** `templates/kong/tls-secret.yaml` cria o Secret `kong-tls` (`tls.crt`, `tls.key`); o Kong ganha o listener 8443 e a política de rede libera a porta. Com TLS ligado, o cookie de sessão sai `Secure` (`Jwt__CookieSecure=auto`) e toda resposta traz `Strict-Transport-Security`.

## Configuração

| Opção | Efeito |
|---|---|
| `gen-secrets.sh` | gera `secrets.local.yaml` |
| `--compose` | gera `compose/.env` |
| `--tls` | acrescenta certificado autoassinado para `localhost` (365 dias) |
| `--force` | sobrescreve o arquivo existente, o que muda toda senha |

| Chave Helm | Padrão | Efeito |
|---|---|---|
| `kong.tls.enabled` | `false` | liga o listener HTTPS |
| `kong.tls.certPem` / `keyPem` | vazio | certificado e chave (obrigatórios com TLS ligado) |
| `kong.tls.hostPort` / `nodePort` | `443` / `30443` | porta do listener por modo de exposição |
| `kong.tls.hstsMaxAgeSeconds` | `31536000` | validade do HSTS (`includeSubDomains`) |

## Verificação

- `helm template` sem os segredos falha com a lista; com `-f secrets.local.yaml` renderiza.
- `scripts/security-test.sh`: a senha antiga do Grafana é recusada.
- `scripts/smoke.sh` e `scripts/security-test.sh` rodam sem nenhuma senha no repositório (50/50 e 0 achados no k3s local).
- O `helm template` com `kong.tls.enabled` renderiza o Secret, o listener e o cabeçalho HSTS. O smoke não exercita o listener HTTPS.

## Decisões

- [Entrada 111](../spec/notes.md): segredos gerados, RS256, cookie e TLS opcional. Rejeitados: gerar senhas no chart com `randAlphaNum`/`lookup` (mudariam a cada renderização) e redirecionar HTTP para HTTPS no Kong.
- [Entrada 110](../spec/notes.md): a revisão que adiou essas mudanças.
- [Entrada 93](../spec/notes.md): aceitou as senhas versionadas para a demonstração; superada em parte pela 111.

## Limites

- `--force` troca todas as senhas: os volumes de Postgres e Mongo precisam ser recriados, porque os roles já criados mantêm a senha antiga.
- O certificado gerado é autoassinado, só para `localhost`; em produção a chave e o certificado vêm de uma autoridade real.
- Não há rotação automática de senhas nem de chaves.
- O arquivo gerado é a única cópia das senhas: perdê-lo exige reinstalar.
