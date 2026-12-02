**English** · [Português](ARCHITECTURE.pt-BR.md)

# FIAP Games — Architecture

See [`../context/OVERVIEW.en-US.md`](../context/OVERVIEW.en-US.md) for why this system exists and what it delivers; this document is the technical deep-dive — how it's actually built.

## 1. Solution architecture

```
users-api/            # registration, login, Google sign-in, JWT issuance, roles
catalog-api/          # game catalog — product reference data only
orders-api/           # the Order aggregate, purchase lifecycle, library, audit log
payments-api/         # payment gateway abstraction, persisted payment records
notifications-api/    # welcome emails, purchase confirmations (console or Resend)
platform-api/         # Kubernetes pod introspection for the admin System Health dashboard — no database, no schema
frontend/             # React + Vite — the only service reached by a browser directly; also owns design/, the brand assets
orchestration/        # Postgres, RabbitMQ, MongoDB, Redis, Kong, Prometheus/Grafana, umbrella Helm chart
notifications-function/  # Phase 3: the AWS Lambda (AWS SAM) that sends emails, triggered by SQS
sqs-bridge/           # Phase 3: forwards two RabbitMQ events to SQS (cluster side of the Lambda)
```

Eight independent repos under [`github.com/tc2-fiap`](https://github.com/tc2-fiap), cloned as flat siblings — see `GETTING_STARTED.md` §1. `documentation` (this repo) is published separately (also `github.com/tc2-fiap/documentation`) and isn't part of that local layout — it's reference material, not something the running system or its build needs on disk (`notes.md` 47, 49).

Every one of these nine repos has its own `README.md` (`notes.md` 34, 44). Each backend repo follows the same internal layering `base-project`'s modules used — `Domain` → `Application` → `Infrastructure`, with `Endpoints` outermost, dependencies pointing inward — but as the *entire* repo's structure, not a module within a shared host. Framework-free kernel code (`Result`, `Entity`, `IRepository`, pagination) and JWT/error-handling infrastructure are **duplicated per service**, not packaged (`notes.md` 21) — six copies of ~13 small files, chosen over a shared NuGet package specifically to avoid reintroducing the coupling the split was meant to remove. `platform-api` is the one service with no `Domain`/`Infrastructure/Persistence` layer at all — it owns no aggregate, only a thin `Application`/`Infrastructure` pair wrapping the Kubernetes API (`notes.md` 75).

See the diagram: [Service topology](../diagrams/service-topology.md) (labels in Portuguese — see `notes.md` for why `diagrams/` is single-language).

Every arrow into Postgres uses a role scoped to exactly one schema — a cross-schema query is refused by Postgres itself, verified live by attempting one with another service's credentials (`instructions.md` §14).

## 2. Domain model

| Service | Aggregate/entity | Key fields |
|---|---|---|
| `users-api` | `User` | Id, Name, Email (unique), PasswordHash (nullable — null for Google-only accounts), GoogleSubjectId, Role (`Player`/`Admin`) |
| `users-api` | `UserEvent` | Id, UserId, EventType, Payload (raw JSON), OccurredAtUtc — the system-wide event audit log (`notes.md` 43) |
| `catalog-api` | `Game` | Id, Title, Genre, Platform, Description, Price, ReleaseDate, CoverImageUrl (nullable — display only, see §5.3) |
| `orders-api` | `Order` | Id, UserId, Status (`Pending → Paid \| Failed`, one-way), CreatedAtUtc, UpdatedAtUtc — a cart checkout places one `Order` for several games, so pricing and per-game identity live on `OrderItem`, not here (`notes.md` 51) |
| `orders-api` | `OrderItem` | Id, OrderId, GameId, Price (**snapshot**, never live); UserId and Status are denormalized copies of the parent `Order`'s, kept in sync by `Order.MarkPaid`/`MarkFailed` — needed only so the two DB constraints below can be expressed, `Order.Status` stays the single source of truth (`notes.md` 51, 52); RemovedFromLibraryAtUtc (nullable, one-way) marks the item removed from the library — a field independent of `Status`, never reversing the order (`notes.md` 54) |
| `orders-api` | `OrderEvent` | Id, OrderId, EventType, Payload (raw JSON), OccurredAtUtc — the per-order audit log |
| `payments-api` | `Payment` | Id, OrderId (unique), UserId, Price, Status (`Processing`/`Approved`/`Rejected` — local only, never on the wire), Gateway, ExternalReference, RequestPayload, ResponsePayload, PixCopyPasteCode, PixQrCodeBase64 (both nullable — real PIX gateways only, see §5.3), NextPollAtUtc, PollAttempts |
| `notifications-api` | `Notification` | Id, DedupeKey (unique), Type, UserId, OrderId (nullable), Recipient, Subject, Body, Channel, Status, ProviderRequestPayload, ProviderResponsePayload |
| `notifications-api` | `UserProjection` | UserId (key), Name, Email — a local read-model, not a cross-service read (see §5) |

## 3. Technology stack

- **.NET 10**, ASP.NET Core Minimal APIs.
- **PostgreSQL** via EF Core/Npgsql — one instance, one schema and role per service (`notes.md` 13, 14).
- **RabbitMQ** via **MassTransit** — chosen over raw `RabbitMQ.Client` specifically for its EF Core transactional outbox (`notes.md` 12, 15, 22).
- **JWT** with a shared symmetric signing secret (`notes.md` 19) — `users-api` is the only issuer, every service validates independently.
- **Google Identity Services** (ID-token verification, not the OAuth redirect flow) for optional sign-in (`notes.md` 28).
- **FluentValidation**, **Serilog** (structured JSON logging), **BCrypt** for password hashing.
- **xUnit** + **NSubstitute** — every test is service-layer with mocked repositories; no live database or broker in any test suite.
- **React 19 + Vite + TypeScript**, `react-router-dom`, no UI framework — the frontend calls only relative `/api/*` paths.
- **A hand-rolled `LocaleContext`** (English/Portuguese UI toggle, mirroring the existing `AuthContext` pattern rather than adding an i18n library) and `Intl.NumberFormat` for price display, one formatter each for `pt-BR`/BRL and `en-US`/USD (`notes.md` 35, 36, 39) — every backend price is still a plain BRL `decimal`; the USD figure is a display-only conversion, never a value any service stores or trusts.
- **Helm** — a subchart per repo, an umbrella chart in `orchestration` (`notes.md` 20).
- **kind** — the local Kubernetes cluster (`notes.md` per the plan's environment prerequisite).
- **Docker Compose** — every service repo also runs standalone, independent of the cluster (`notes.md` 24).

## 4. Persistence

Unlike `base-project`'s schemaless MongoDB (index migrations only), this system uses ordinary **EF Core relational migrations** per service, each service's `__EFMigrationsHistory` table living inside its own schema. Migrations run automatically at container startup (`db.Database.Migrate()`), guarded by a `wait-for-postgres` init container on every DB-backed service — without it, a genuinely cold cluster start races Postgres and the service's process crashes before Postgres is ready to accept a connection (`notes.md` 25).

`orders-api` additionally carries **MassTransit's EF Core transactional outbox** tables (`InboxState`, `OutboxMessage`, `OutboxState`) in its own schema — the mechanism that makes the order write and its `OrderPlacedEvent` atomic (§5).

## 5. Event-driven communication

Two flows, both fixed contracts across services (`instructions.md` §8) — renaming or reshaping either casually breaks six services at once. The purchase flow's contract *was* deliberately reshaped once, to support multi-item orders — the one documented exception to that rule, not a casual drift (`notes.md` 51).

### 5.1 Registration

See the diagram: [Registration flow](../diagrams/registration-flow.md).

### 5.2 Purchase

See the diagram: [Purchase flow](../diagrams/purchase-flow.md).

The synchronous price read (§ Orders → Catalog) is a query that happens *before* the flow starts, once per requested game — the flow itself never blocks on another service once `OrderPlacedEvent` is published (`instructions.md` §6, §8). Before even that read, `OrderService.CreateAsync` checks `IOrderRepository.GetConflictingGameIdsAsync(userId, gameIds)` — a user who already owns any requested game (`Paid`) or has a purchase for it in flight (`Pending`) gets the *whole* order rejected with `409 Conflict`, all-or-nothing rather than partial fulfillment; a prior `Failed` item never blocks a retry (`notes.md` 42). That check alone is TOCTOU-racy under concurrent requests, so it's backed by two real Postgres unique indexes on `order_items` — `(order_id, game_id)` and a partial `(user_id, game_id) WHERE status <> 'Failed'` — which `OrderService.CreateAsync` also has to catch as a `DbUpdateException`/`PostgresException` unique-violation and translate into the same `409`, for the rare case two concurrent requests both pass the application check (`notes.md` 52, verified against a live Postgres instance).

**Idempotency, concretely.** Every consumer above either checks a dedupe key before acting (`notifications-api`, both events) or is naturally idempotent by domain state (`orders-api`'s `MarkPaid`/`MarkFailed` no-op once the order has left `Pending`; `payments-api` checks for an existing `Payment` row before charging). Verified live with a throwaway MassTransit replay tool: redelivering any of these three events produces zero duplicate effects — no second email, no second `Payment` row, no order flipping backwards.

**When a real gateway is configured** (`PaymentGateway:Providers` includes `abacatepay` and/or `mercadopago`), the `P->>P: IPaymentGateway.ChargeAsync` step in the purchase-flow diagram resolves through `PaymentGatewayChain` and can return `Processing` instead of a final outcome — `payments-api` still persists the `Payment` row but does **not** publish `PaymentProcessedEvent` yet. A background `PaymentStatusPollingService` then polls the real provider on an exponential backoff until it resolves (or times out into a forced `Rejected`), and publishes then. `Order` stays `Pending` the whole time from `orders-api`'s perspective — no event contract changed. See `notes.md` 38 for the full design, including why polling stands in for the webhook receiver that's built but currently dormant.

### 5.3 Quotation display, checkout, and live status (synchronous/HTTP additions, no new events)

Four later, purely synchronous/HTTP additions sit alongside the flows above without changing either broker event contract (`notes.md` 39, 40, 53, 54):

- **`GET /api/quotations/usd-brl`** (`catalog-api`) proxies a live USD→BRL rate — Frankfurter first, ExchangeRate-API as an automatic fallback, both keyless, the resolved rate cached in-memory for an hour. The frontend is the only consumer that converts anything: a game's stored BRL price is shown as USD only when the language toggle is English, degrading to native BRL if the rate is unavailable. `Game.Price`/`Order.Price`/`Payment.Price` never change meaning — this is display-only, end to end.
- **`GET /api/payments/checkout/{orderId}`** (`payments-api`) is a second, player-facing route alongside the existing admin-only `GET /api/payments/{orderId}` — any authenticated user can call it for their *own* order (ownership checked against `Payment.UserId`, a mismatch returns `404`), getting back a narrow view (status, gateway, price, and — only when a real PIX gateway produced one — a QR image and copy-paste code) rather than the admin route's full raw gateway payloads. `Order` itself carries no game details beyond its items' `GameId`s, so the frontend resolves each purchased game's title separately from `catalog-api`. This is called once, when the order is first observed `Pending` (with a short bounded retry, since the `Payment` row is created asynchronously and may not exist yet), not repeatedly — see the SSE bullet below for why there's no longer a tick to hang it off of. With the default `simulated` gateway there's nothing to scan; the order still settles on its own via the existing delay mechanism.
- **`GET /api/orders/{id}/stream`** (`orders-api`, Server-Sent Events) delivers the `Pending → Paid | Failed` transition to the frontend's order-status page without polling: it pushes the order's current status immediately, then one more update the moment the order leaves `Pending`, then closes. Backed by a new singleton `IOrderStatusBroadcaster` (one `System.Threading.Channels` channel per in-flight `OrderId`), published to by `PaymentProcessedConsumer` right after it commits a `Paid`/`Failed` transition — implemented with ASP.NET Core's native Minimal API SSE support (`TypedResults.ServerSentEvents`, already available on the service's `net10.0` target, no new package). The frontend can't use the browser's `EventSource` API here, since it can't send an `Authorization` header and putting the JWT in the URL would leak it into server logs and browser history — instead a small hand-rolled reader (`src/api/sse.ts`) sends the request via `fetch` with the same bearer header as every other call and parses the `text/event-stream` frames itself. This is safe as an in-memory, per-pod mechanism only because `orders-api` runs a single replica; scaling it out would need a real backplane (e.g. a fanout RabbitMQ queue) instead. The Ingress (`repos/orchestration/templates/ingress.yaml`) needed `nginx.ingress.kubernetes.io/proxy-buffering: "off"` and longer `proxy-read-timeout`/`proxy-send-timeout` (`"120"`, up from nginx's 60s default) — both fatal to a long-lived connection otherwise, and previously absent since the Ingress had no annotations at all before this. See `notes.md` 53.
- **`DELETE /api/library/{gameId}`** (`orders-api`, confirmed client-side via a modal) removes a game from the caller's library. It sets `OrderItem.RemovedFromLibraryAtUtc` — a field entirely separate from `Order.Status`/`OrderItem.Status`, so the underlying order stays `Paid` on record and no `Payment` is touched; this is a library-visibility decision, not a refund. The same field is excluded from the `order_items(user_id, game_id)` partial unique index (`notes.md` 52), so removing a game immediately frees it up for a fresh full-price repurchase. See `notes.md` 54.

### 5.4 Cross-cutting: JWT revocation on logout (a third event, outside both flows)

`POST /api/users/logout` (`users-api`) publishes `TokenRevokedEvent { Jti, ExpiresAtUtc }` off the caller's own token claims. Unlike the two flows above, every one of the six services consumes it — including `catalog-api` and `platform-api`, which otherwise sit outside the broker entirely (§1, §6). JWTs here are stateless, validated independently by each service off a shared signing secret (`notes.md` 19), so without this a revoked token would keep authenticating until its natural expiry (`Jwt:ExpiryMinutes`, 60 by default) regardless of logout. Each service holds its own `ITokenRevocationStore`/`InMemoryTokenRevocationStore` — a per-pod `ConcurrentDictionary<Jti, ExpiresAtUtc>`, swept opportunistically on read rather than by a background timer — checked in a new `OnTokenValidated` hook added to the already-duplicated `AuthenticationExtensions.AddJwtAuthentication`. Being in-memory and per-pod, a restart forgets active revocations, but the exposure window is bounded to whatever's left of the affected token's natural lifetime, never indefinite (`notes.md` 84).

Each of the six services declares its own explicit `cfg.ReceiveEndpoint("<service>-token-revoked", ...)`, the same convention `orders-api`'s/`payments-api`'s existing consumers already use, and for a reason discovered live during this feature's own rollout: MassTransit's default endpoint-naming convention derives a queue name from the consumer/message type alone, so six identically-named `TokenRevokedConsumer` classes without an explicit name would land on one shared queue and compete for messages round-robin instead of each service getting its own copy (`notes.md` 84).

## 6. RBAC and the cross-service admin audit trail

Added after the core purchase flow (`notes.md` 26–30, 32), once the requirement surfaced that an admin needs to see, for any order, its full lifecycle across all three services that touch it — not just a summary.

`users-api` seeds one `Admin` account at startup from Secret-provided config (promotion needs an existing admin, so the first one can't be self-service); every other admin is promoted via `PUT /api/users/{id}/role`. Every admin endpoint is `RequireAuthorization(Roles: "Admin")` — confirmed live to return `403` for a non-admin token and `401` unauthenticated.

**Account safety.** Self-registration always creates a `Player` (`notes.md` 26) — the only route to an `Admin` is an existing one promoting someone else — so `PUT /api/users/{id}/role` and `DELETE /api/users/{id}` both reject `id == callerId` outright, closing off the one way this system could otherwise strand itself with zero admins. Role changes now also publish `RoleChangedEvent { UserId, OldRole, NewRole, ChangedByUserId }`, persisted into the same `UserEvent` audit log `UserCreatedEvent` already uses, so it surfaces in `/admin/events` (§ above) with no new admin-facing code. Separately, `POST /api/users/login` locks an account for 15 minutes after 5 consecutive failed attempts (tracked as `FailedLoginAttempts`/`LockedUntilUtc` on `User` itself, reset on a successful login) — per-account, not per-IP. Registration's `Password` rule requires 12+ characters across all four character classes (upper/lower/digit/special) plus rejection of a small common-weak-password denylist, up from an earlier 8-characters-only rule. See `notes.md` 83, 84.

The audit view is **composed at the view layer, never joined at the database layer** — cross-schema queries stay refused. Four independent admin-only endpoints, each returning its own service's data with the *actual* payload exchanged, not a summary:

See the diagram: [Per-order audit trail](../diagrams/audit-trail.md).

The one new architectural piece this required: `notifications-api`'s `UserProjection`, a local read-model kept current from `UserCreatedEvent`, because `PaymentProcessedEvent`'s fixed contract carries only a `UserId` and this service needs an email address to actually send to (`notes.md` 30).

**System-wide events, not just one order (`notes.md` 43).** The per-order view above answers "what happened to this order" — it doesn't answer "show me every `UserCreatedEvent` ever published." A second admin page, `/admin/events`, does that: filterable by source, kind, type, and date range, composed the same way from four *different* admin-only "list all" endpoints:

See the diagram: [System-wide events](../diagrams/system-events.md).

Only `users-api` needed a new table (`UserEvent`) — it was the one service with no record at all that `UserCreatedEvent` had been published. `orders-api`, `payments-api`, and `notifications-api` already had a table with everything needed (`OrderEvent`, `Payment`, `Notification` respectively); each just gained a new unscoped, paginated query over data it already persisted. `catalog-api` is absent from both diagrams — it publishes and consumes no event either diagram is about (it does consume the unrelated, cross-cutting `TokenRevokedEvent` — §5.4).

## 7. Quality: tests, error handling, and observability

- **Backend test suites** — every one service-layer with a mocked repository, no live Postgres or RabbitMQ in any suite. `orders-api`'s share grew with the move to multi-item orders: coverage for placing a multi-game order, the whole-order-rejected-on-any-conflict path, the `OrderStatusBroadcaster` behind the SSE endpoint (`notes.md` 51, 53), and `RemoveFromLibrary`'s one-way removal plus its `OrderService.RemoveFromLibraryAsync` service-layer path (`notes.md` 54). `payments-api`'s deterministic price rule is tested at the exact `999.00` boundary; `AbacatePayGateway`/`MercadoPagoGateway`'s provider-vocabulary mapping and PIX QR field extraction, `PaymentGatewayChain`'s fallthrough behavior, `PaymentStatusPollingWorker`'s backoff/timeout logic, and `catalog-api`'s `QuotationService` fallback/caching are all covered too (HTTP mocked via a fake `HttpMessageHandler`, no live sandbox calls — see `notes.md` 38, 39). See [`../test-coverage/TEST_COVERAGE.en-US.md`](../test-coverage/TEST_COVERAGE.en-US.md) for the actual test counts and measured line coverage per service — kept in exactly one place instead of restated (and drifting) here too.
- **Global exception handling**: identical `GlobalExceptionHandler` (copied per service) catches anything unhandled, logs it in full server-side, and returns a generic `ProblemDetails` response with a trace id — never a stack trace to the client.
- **Structured logging**: every service emits one JSON log line per request (Serilog + `CompactJsonFormatter`), and every publish/consume logs `{OrderId}` (or `{UserId}` for registration) as a named property — confirmed live that a single `OrderId` traces a purchase across `orders-api`, `payments-api`, and `notifications-api`'s logs.
- **Result pattern**: every expected failure (not found, conflict, unauthorized, validation) is a `Result`/`Result<T>`, mapped to an HTTP status by the shared `ToHttpResult()` extension — never an exception for a case the caller should reasonably expect.

## 8. Deployment

- **Helm**: one subchart per repo (`Chart.yaml`, `values.yaml`, `templates/`), `orchestration` as the umbrella chart depending on all seven (`notes.md` 20). `platform-api`'s subchart is the only one whose templates include RBAC (`ServiceAccount`/`Role`/`RoleBinding`) instead of a database-connection Secret — a namespaced `Role` scoped to `get`/`list`/`watch` on `pods`, never a `ClusterRole` (`notes.md` 75).
- **kind**: the local cluster, configured with `extraPortMappings` and the `ingress-ready` node label so the Kong gateway can bind host ports 80/443 directly (it replaced nginx-ingress, `notes.md` 99).
- **Gateway routing** (Kong, single base URL):

  | Path | Service |
  |---|---|
  | `/api/users/*` | `users-api` |
  | `/api/catalog/*`, `/api/quotations/*` | `catalog-api` (`notes.md` 76 — renamed from `/api/games`) |
  | `/api/orders/*`, `/api/library` | `orders-api`; `/api/orders/{id}/stream` is the Server-Sent Events endpoint behind the live order-status UI (`notes.md` 53); `DELETE /api/library/{gameId}` removes a game from the caller's library and frees it up for repurchase, without reversing the underlying `Paid` order (`notes.md` 54) |
  | `/api/payments/{orderId}`, `/api/payments/admin` | `payments-api`, admin-only; `/api/payments/checkout/{orderId}` is a separate, player-facing, ownership-checked route on the same prefix (`notes.md` 40); `/api/payments/webhooks/{provider}` is built and wired but dormant — this local topology confirms real gateway charges by polling, not webhook, see `notes.md` 38 |
  | `/api/notifications/*` | `notifications-api` (admin-only) |
  | `/api/platform/*` | `platform-api` (admin-only, `GET /api/platform/admin/pods`) — the only service backed by cluster RBAC instead of Postgres (`notes.md` 75) |
  | `/*` | `frontend` |

- **Ingress annotations (historical — superseded by Kong, `notes.md` 99; the Ingress resource no longer exists)**: the single Ingress resource had none at all until the SSE endpoint needed them — `nginx.ingress.kubernetes.io/proxy-buffering: "off"` and `proxy-read-timeout`/`proxy-send-timeout: "120"`, since nginx's default buffering and 60s timeout would otherwise break a long-lived `/api/orders/{id}/stream` connection. They apply system-wide (one Ingress for every route) but are harmless for ordinary request/response traffic (`notes.md` 53).
- **Secrets audit**: `helm template | grep -iE "password\|secret\|apikey"` surfaces literal values only inside `Secret` resources themselves — every `Deployment` env var referencing one uses `secretKeyRef`, confirmed across all seven charts. Those `Secret` resources are still populated from plaintext values committed in `orchestration/values.yaml` (the JWT signing key, every Postgres/RabbitMQ password, the seeded Admin/Player passwords) — reviewed directly and kept as a deliberate tradeoff for this college project, not an oversight: a working, zero-config `helm install` with known, documented credentials outweighs secret rotation for a non-production, localhost-only cluster nobody else can reach (`notes.md` 93).
- **Network segmentation**: `kind`'s default CNI (`kindnet`) doesn't enforce `NetworkPolicy` at all — confirmed via research before relying on it — so the cluster now provisions with it disabled and Calico installed instead (`orchestration/kind/cluster-config.yaml`'s `networking.disableDefaultCNI`, `GETTING_STARTED.md` step 2). Four `NetworkPolicy` resources (`orchestration/templates/network-policy.yaml`) enforce a default-deny-ingress baseline for the namespace, then explicit allows matching exactly the [service topology diagram](../diagrams/service-topology.md)'s own arrows: Kong → the 7 app pods, `orders-api` → `catalog-api` (its one direct pod-to-pod HTTP call), the 5 DB-backed services → Postgres, the 6 event publishers/consumers → RabbitMQ.
- **Resource limits**: every one of the 9 workloads (7 app pods, Postgres, RabbitMQ) now declares CPU/memory `requests`/`limits` — modest values sized for a local `kind` node, not load-tested.
- **Capability dropping**: all 7 application containers, and their `wait-for-postgres` init containers, run with every Linux capability dropped (`capabilities.drop: ["ALL"]`) alongside the existing `allowPrivilegeEscalation: false`. `postgres`/`rabbitmq` deliberately don't get this — both official images' own entrypoints need root-level setup (`chown`, `su-exec`) before de-escalating to an unprivileged user internally, confirmed live by the startup failure that resulted from stripping it (`repos/documentation/discovers/DISCOVERIES.en-US.md` 17).
- **Frontend security headers**: `frontend/nginx.conf` serves a real `Content-Security-Policy` — scoped to exactly what the SPA loads (Google Sign-In's script/iframe from `accounts.google.com`, the System Health page's `api.github.com` compare call, external catalog cover art, the PIX QR code's `data:` image) — plus `X-Content-Type-Options`, `X-Frame-Options: DENY`, and `Referrer-Policy`.
- **Two runtime environments** (`notes.md` 24): every backend repo also carries its own `docker-compose.yml`, bringing up that service plus only the infrastructure it alone needs, so it's independently developable without the cluster.
- **CI/CD**: each of the seven repos carries its own `.github/workflows/ci.yml`, adapted from [`base-project/.github/workflows/ci-cd.yml`](https://github.com/KainanGuerra/fiap-games/blob/main/.github/workflows/ci-cd.yml)'s two-job shape: `build-and-test` (restore/build/test for .NET repos, install/lint/build for the frontend) runs on every push and PR; `docker-build-and-push` runs only on a push to `main`, after the first job passes, publishing to GHCR. None of these executed during the build itself — this workspace's root was never `git init`'d for its duration, deliberately. Since then, all eight runtime repos were published individually to GitHub under a dedicated org, `tc2-fiap` (`notes.md` 47). Each initially defaulted to a `master` branch (`git init`'s local default) while this trigger is scoped to `main`, so CI silently never fired on any of them — every repo's default branch was renamed to `main` shortly after specifically to fix that (`notes.md` 48), and CI now runs on every push. `documentation` (this repo) was published later still, directly on `main`, but carries no CI workflow of its own (`notes.md` 49).

## 9. Phase 3: gateway, serverless notifications, observability, polyglot persistence

Five additions, each with its decision record in `notes.md` (99–102). **Verified on a real k3s cluster** (all 13 pods healthy, an end-to-end smoke test passing 21/21 including a purchase over RabbitMQ, NetworkPolicies enforced) and, in a window when it started, on `kind` (which fails intermittently on the developer's corporate machine — `technical-assessment/KIND_STARTUP_FAILURE`), except everything AWS, which is not deployed — `notes.md` 103 lists exactly what was and wasn't proven.

- **API Gateway (Kong, `notes.md` 99).** Kong in DB-less mode replaced nginx-ingress as the single entry point for every route. It validates the JWT (HS256, same secret as `users-api`) on every `/api/*` route except the public ones (`/api/users/{config,register,login}`, `/api/payments/webhooks`); the services still validate tokens themselves. Config is one declarative file in `orchestration/templates/kong/`. Rate limiting per IP and a correlation id are applied globally; the SSE stream (`notes.md` 53) works because the orders route has response buffering off.
- **Serverless notifications (`notes.md` 102).** `notifications-api`'s consumers became **`notifications-function`**, an AWS Lambda triggered by SQS (own repo, AWS SAM). Because a cloud Lambda cannot reach the RabbitMQ in the local cluster, a small **`sqs-bridge`** forwards `UserCreatedEvent` and `PaymentProcessedEvent` from RabbitMQ to SQS. The function records outcomes and the user projection in **DynamoDB**; `notifications-api` survives as a **read-only** view over that table so the admin audit screens keep working. Since `notes.md` 106 the cluster can also process notifications itself: **one setting, `global.notifications.processor` (`local` default, `lambda`, `both`)** chooses who does, and every notification carries a `source` (`local` / `lambda`) that the admin screens show. In `local`, `notifications-api` consumes the two events, sends (console) and stores them in its own Postgres schema again; `lambda` is the path above; `both` runs both. A plain `helm install` needs no cloud account. The topology diagram predates this and does not show it.
- **Observability, option A (`notes.md` 101).** `users-api` and `catalog-api` expose Prometheus metrics; Prometheus and Grafana run from manifests, with a provisioned dashboard (request rate, latency percentiles, 5xx error rate) at `/grafana`.
- **MongoDB (`notes.md` 100).** `catalog-api` stores game reviews in MongoDB, the one schemaless, non-transactional data set; the transactional services stay on Postgres (`notes.md` 13).
- **Redis (`notes.md` 100).** A distributed cache for `catalog-api` (list, single games, USD/BRL rate, review summaries), failure-tolerant: a Redis outage degrades to cache misses, never to errors.

Pods: 14 by default (`local`, includes `notifications-api`); 15 with `lambda` or `both` (adds `sqs-bridge`).
