# Sessão em cookie e JWT RS256

O `users-api` assina o token de sessão com uma chave privada RSA; todos os outros serviços e o Kong só têm a chave pública. No navegador, o token vive num cookie `HttpOnly; SameSite=Strict`: o JavaScript da página nunca o lê.

## Fase 2 → Fase 3

| | Fase 2 | Fase 3 |
|---|---|---|
| Assinatura | HS256, um segredo compartilhado por seis serviços e pelo Kong | RS256: só o `users-api` assina; um serviço comprometido não forja token |
| Token no navegador | corpo do login, guardado em `localStorage` e decodificado pelo frontend | cookie `fiap_session` `HttpOnly; SameSite=Strict`; o frontend não guarda nem decodifica token |
| CSRF | não se aplicava (cabeçalho `Authorization`) | `SameSite=Strict` mais cabeçalho `X-Requested-With` nas escritas autenticadas só por cookie |
| Algoritmo aceito | o que o token declarasse | só RS256 (`ValidAlgorithms`) |

## Como ver funcionando

```bash
BASE=http://localhost:30080
ADMIN_PASSWORD=$(sed -n 's/^admin: *{ *password: *"\([^"]*\)".*/\1/p' orchestration/secrets.local.yaml)
BODY="{\"email\":\"admin@fiapgames.local\",\"password\":\"$ADMIN_PASSWORD\"}"

# O login grava o cookie e não devolve o token no corpo
curl -si -c jar -X POST $BASE/api/users/login -H 'Content-Type: application/json' -d "$BODY" | grep -iE 'set-cookie|accessToken'
# fiap_session=...; HttpOnly; samesite=strict   (e "accessToken":null)

curl -s -b jar $BASE/api/users/me                                              # só o cookie autentica: id, e-mail, papel
curl -s -o /dev/null -w '%{http_code}\n' -b jar -X POST $BASE/api/users/logout  # 403: escrita por cookie sem X-Requested-With
curl -s -o /dev/null -w '%{http_code}\n' -b jar -X POST $BASE/api/users/logout -H 'X-Requested-With: curl'   # 204: sessão encerrada
curl -s -o /dev/null -w '%{http_code}\n' -b jar $BASE/api/users/me             # 401

# Scripts pedem o token no corpo e usam Bearer
curl -s -X POST $BASE/api/users/login -H 'Content-Type: application/json' -H 'X-Return-Token: true' -d "$BODY" | jq -r .accessToken
```

## Como é construído

- **Emissão:** `users-api/src/FiapGames.Users.Api/Shared/Infrastructure/Auth/JwtTokenService.cs` assina com RS256 (claims `sub`, `email`, `jti`, papel; validade de `Jwt:ExpiryMinutes`). A chave privada é lida só quando se emite um token, então os outros serviços sobem sem ela.
- **Chaves:** `Auth/JwtKeys.cs` carrega os PEM; o `kid` é o início do SHA-256 da chave pública.
- **Validação:** `Extensions/AuthenticationExtensions.cs` valida emissor, audiência, validade e assinatura, com `ValidAlgorithms = [RS256]`. Isso fecha o ataque "HS256 assinado com a chave pública" e o `alg=none`. Sem cabeçalho `Authorization`, o token vem do cookie.
- **Cookie e CSRF:** `Extensions/SessionCookie.cs` grava e limpa o cookie (`HttpOnly`, `SameSite=Strict`, `Path=/`, `Secure` em HTTPS) e `UseCookieCsrfProtection()` devolve 403 a uma escrita autenticada só por cookie que não traga `X-Requested-With` ou venha marcada `Sec-Fetch-Site: cross-site`. Requisições com `Authorization` ficam de fora.
- **Login:** `Endpoints/UserEndpoints.cs` grava o cookie e só devolve o token no corpo com `X-Return-Token: true`. `GET /api/users/me` devolve id, e-mail e papel.
- **Logout:** publica `TokenRevokedEvent { Jti, ExpiresAtUtc }`; cada serviço guarda o `jti` num `InMemoryTokenRevocationStore` até a expiração natural do token.
- **Frontend:** `frontend/src/api/client.ts` usa `credentials: 'same-origin'` e envia `X-Requested-With: fiap-web`; `auth/AuthContext.tsx` descobre quem está logado por `/api/users/me`.
- O código de autenticação é duplicado por serviço, sem pacote compartilhado. Chaves e entrega em [segredos e TLS](segredos-e-tls.md); o lado do gateway em [Kong](api-gateway-kong.md).

## Configuração

| Chave | Padrão | Efeito |
|---|---|---|
| `jwt.issuer` / `jwt.audience` | `FiapGames` / `FiapGames.Client` | emissor e audiência esperados |
| `jwt.expiryMinutes` | `60` | duração do token e do cookie |
| `jwt.privateKeyPem` | gerada | Secret `jwt-signing-key`, montado só no `users-api` |
| `jwt.publicKeyPem` | gerada | ConfigMap `jwt-config`, para os outros serviços e o Kong |
| `Jwt__CookieName` (serviço) | `fiap_session` | nome do cookie |
| `Jwt__CookieSecure` (serviço) | `auto` | `auto` marca `Secure` quando a requisição, ou o gateway, usou HTTPS; também aceita `true` e `false` |

## Verificação

- `orchestration/scripts/smoke.sh`, passo *Browser session*: cookie `HttpOnly`, `SameSite=Strict`, corpo do login sem token, só o cookie autentica `/me`, escrita sem `X-Requested-With` e escrita marcada cross-site dão 403, logout limpa a sessão e a sessão revogada dá 401.
- `orchestration/scripts/security-test.sh`: token assinado pelo atacante, HS256 com a chave pública, emissor, audiência e expiração errados, cookie adulterado e escrita por cookie sem o cabeçalho; todos recusados.
- Testes de unidade e integração do `users-api` (`JwtRs256Tests`, `SessionCookieTests`).

## Decisões

- [Entrada 111](../spec/notes.md): RS256, cookie, CSRF por cabeçalho. Rejeitados: HS256 com segredo por instalação, ES256, prefixo `__Host-` (exige `Secure`, que o `localhost` em HTTP não tem) e endpoint de token CSRF.
- [Entrada 84](../spec/notes.md): logout com revogação do `jti` por evento, em memória por pod.
- [Entrada 19](../spec/notes.md): o segredo simétrico compartilhado, substituído pela 111.

## Limites

- A revogação é em memória: reiniciar um pod esquece as revogações dele, e o risco vai até a expiração do token (no máximo `jwt.expiryMinutes`).
- Trocar a chave JWT é manual: gerar um par novo, reinstalar e todas as sessões terminam. Não há sobreposição de chaves por `kid`.
- O Kong não checa revogação; quem recusa o token revogado são os serviços.
