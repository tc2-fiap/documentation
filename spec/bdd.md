# FIAP Games — Microservices Behavior (BDD)

Gherkin scenarios describing the observable, cross-service behavior of the distributed system specified in [`instructions.md`](instructions.md). Same role [`base-project/docs/behavior/behavior.md`](https://github.com/KainanGuerra/fiap-games/blob/main/docs/behavior/behavior.md) plays for the monolith: this is the acceptance layer, not implementation detail.

Per-service CRUD/auth behavior (register, login, get/list/update/delete, pagination) already has a proven template in that document — restate it per service when each repo is scaffolded. This file covers what's *new* in the distributed system: event flows crossing service boundaries, order lifecycle, gateway selection, cross-service authorization, and Kubernetes deployment shape.

**Phases.** Every feature whose heading says *(Phase 3)* was added in Phase 3 (gateway, reviews, cache, observability, notifications processor); every other feature is the Phase 2 baseline, unchanged in meaning. The one Phase 2 feature Phase 3 reshaped is the notification step of the registration and purchase flows: it now depends on the notifications processor (see *Notifications processor and source (Phase 3)* below).

---

## Feature: User registration triggers a welcome notification

```gherkin
Feature: User registration event flow
  As a new user
  I want a welcome notification when I register
  So that I know my account was created

  Scenario: Successful registration publishes an event
    Given no user is registered with the email "player@example.com"
    When I POST /api/users/register on UsersAPI with a valid name, email, and password
    Then the response status is 201 Created
    And UsersAPI publishes a UserCreatedEvent containing the new user's id, name, and email

  Scenario: NotificationsAPI consumes the event
    Given a UserCreatedEvent has been published for user "player@example.com"
    When NotificationsAPI consumes that event
    Then NotificationsAPI logs a simulated welcome email to the console, addressed to "player@example.com"
    And no real email is sent

  Scenario: Duplicate email never reaches the event bus
    Given a user already exists with the email "player@example.com"
    When I POST /api/users/register with the email "player@example.com"
    Then the response status is 409 Conflict
    And no UserCreatedEvent is published
```

## Feature: Token revocation on logout

```gherkin
Feature: Cross-service JWT revocation
  As an authenticated user
  I want logging out to actually invalidate my token
  So that it stops working immediately instead of staying valid until it naturally expires

  Scenario: Logging out publishes a revocation event
    Given I am authenticated with a valid access token
    When I POST /api/users/logout
    Then the response status is 204 No Content
    And UsersAPI publishes a TokenRevokedEvent containing that token's Jti

  Scenario: Every service rejects the revoked token afterward
    Given a TokenRevokedEvent has been published for a token's Jti
    When that same token is used to call any authenticated endpoint on any of the six services
    Then the response status is 401 Unauthorized

  Scenario: Revoking one user's token doesn't affect another user's session
    Given user A's token has just been revoked
    When user B calls an authenticated endpoint with their own, still-valid token
    Then the response status is 200 OK
```

## Feature: Placing an order

```gherkin
Feature: Order creation
  As an authenticated user
  I want to place an order for one or more games in a single checkout
  So that the purchase flow starts

  Scenario: Placing an order prices it from the catalog
    Given I am authenticated
    And game "The Witcher 3" exists in CatalogAPI with price 29.99
    When I POST /api/orders on OrdersAPI with GameIds containing only that game
    Then the response status is 202 Accepted
    And an Order is persisted with Status "Pending" and one OrderItem priced 29.99
    And OrdersAPI publishes an OrderPlacedEvent containing OrderId, UserId, GameIds, and TotalPrice

  Scenario: Placing a cart checkout with multiple games in one order
    Given I am authenticated
    And game "Hollow Knight" exists in CatalogAPI with price 34.99
    And game "Elden Ring" exists in CatalogAPI with price 249.90
    When I POST /api/orders with GameIds containing both games
    Then the response status is 202 Accepted
    And a single Order is persisted with Status "Pending", two OrderItems, and TotalPrice 284.89
    And OrdersAPI publishes one OrderPlacedEvent for that OrderId containing both GameIds and TotalPrice 284.89

  Scenario: A client-supplied price is ignored
    Given I am authenticated
    And a game exists in CatalogAPI with price 299.00
    When I POST /api/orders with that game's id and a body also claiming a price of 0.01
    Then the created Order's OrderItem has Price 299.00, taken from CatalogAPI
    And the published OrderPlacedEvent carries TotalPrice 299.00

  Scenario: Ordering a game that does not exist
    Given I am authenticated
    When I POST /api/orders with a GameId that CatalogAPI does not recognize
    Then the response status is 404 Not Found
    And no Order is persisted
    And no OrderPlacedEvent is published

  Scenario: The order price is a snapshot
    Given I have a Pending order for a game priced at 29.99
    When the game's price is changed to 9.99 in CatalogAPI
    Then my existing order's OrderItem still has Price 29.99
    And the change does not propagate to any existing order

  Scenario: A duplicate game id in the same checkout is rejected
    Given I am authenticated
    And game "Hollow Knight" exists in CatalogAPI
    When I POST /api/orders with GameIds listing that same game twice
    Then no Order is persisted
    And this is enforced by a unique index on order_items(order_id, game_id), not only request validation

  Scenario: Ordering a game I already own or have pending is rejected
    Given I am authenticated
    And I have a Paid order containing "Elden Ring"
    When I POST /api/orders with GameIds containing "Elden Ring" again
    Then the response status is 409 Conflict
    And no new Order is persisted
    And a concurrent duplicate request for the same user and game is rejected by a partial unique index on order_items(user_id, game_id) even if both requests pass the initial application-level check

  Scenario: Placing an order requires authentication
    When I POST /api/orders without a bearer token
    Then the response status is 401 Unauthorized

  Scenario: CatalogAPI unavailable blocks new orders
    Given I am authenticated
    And CatalogAPI is unreachable
    When I POST /api/orders with a valid GameId
    Then the order is not created
    And no OrderPlacedEvent is published
    And the response reports the failure rather than creating an unpriced order
```

## Feature: Persistence boundaries and the outbox

```gherkin
Feature: Schema isolation
  As an operator
  I want the database to enforce service boundaries
  So that isolation does not depend on developers remembering a rule

  Scenario: A service can read its own schema
    Given all five services share one PostgreSQL instance
    When OrdersAPI queries its own tables with its own role
    Then the query succeeds

  Scenario Outline: A service cannot read another service's schema
    Given all five services share one PostgreSQL instance
    When I connect with <service>'s credentials and query the <other> schema
    Then Postgres refuses the query with a permission error
    And the refusal comes from the database, not from application code

    Examples:
      | service       | other    |
      | orders-api    | users    |
      | catalog-api   | orders   |
      | payments-api  | orders   |

  Scenario: Each service owns its migration history
    Given the system has been deployed to a clean database
    When I inspect the migration history tables
    Then each service's history table lives inside that service's own schema
    And no service's migrations appear in another's history
```

```gherkin
Feature: Transactional outbox
  As an operator
  I want the order write and its event to be atomic
  So that a crash can never leave an order nobody will process

  Scenario: The order and its event are written together
    Given I am authenticated
    When I POST /api/orders successfully
    Then the Order row and the outbox row are written in the same transaction
    And the relay subsequently publishes OrderPlacedEvent to RabbitMQ and marks the outbox row sent

  Scenario: A crash before publishing loses neither
    Given an order has been committed with its outbox row
    When OrdersAPI is killed before the relay publishes
    And OrdersAPI restarts
    Then the relay publishes the pending OrderPlacedEvent
    And the order is processed normally, with no manual intervention

  Scenario: A crash before commit creates nothing
    Given a POST /api/orders is in flight
    When OrdersAPI is killed before the transaction commits
    Then no Order row exists
    And no OrderPlacedEvent is ever published for it

  Scenario: The relay does not publish twice
    Given the relay has published an OrderPlacedEvent and marked its outbox row sent
    When the relay runs again
    Then that row is not republished
```

## Feature: Purchase flow — approved payment

```gherkin
Feature: Purchase flow (approved)
  As an authenticated user
  I want an approved payment to add the game to my library
  So that I can play what I bought

  Scenario: PaymentsAPI processes the order and approves it
    Given an OrderPlacedEvent has been published for OrderId "<id>"
    When PaymentsAPI consumes that event and the payment is approved
    Then PaymentsAPI publishes a PaymentProcessedEvent with Status "Approved" for OrderId "<id>"

  Scenario: OrdersAPI marks the order paid
    Given a PaymentProcessedEvent with Status "Approved" has been published for OrderId "<id>"
    When OrdersAPI consumes that event
    Then the order's Status becomes "Paid"
    And a subsequent GET /api/library includes that game

  Scenario: NotificationsAPI confirms the purchase
    Given a PaymentProcessedEvent with Status "Approved" has been published for OrderId "<id>"
    When NotificationsAPI consumes that event
    Then NotificationsAPI logs a simulated purchase-confirmation email to the console

  Scenario: CatalogAPI is not in the message path
    Given a full purchase flow completes for OrderId "<id>"
    When I inspect what CatalogAPI published and consumed during that flow
    Then CatalogAPI published no events and consumed no events
```

## Feature: Purchase flow — rejected payment

```gherkin
Feature: Purchase flow (rejected)
  As an authenticated user
  I want a rejected payment to leave my library unchanged
  So that I never receive a game I didn't pay for

  Scenario: PaymentsAPI rejects the order
    Given an OrderPlacedEvent has been published for OrderId "<id>"
    When PaymentsAPI consumes that event and the payment is rejected
    Then PaymentsAPI publishes a PaymentProcessedEvent with Status "Rejected" for OrderId "<id>"

  Scenario: OrdersAPI marks the order failed
    Given a PaymentProcessedEvent with Status "Rejected" has been published for OrderId "<id>"
    When OrdersAPI consumes that event
    Then the order's Status becomes "Failed"
    And a subsequent GET /api/library does not include that game

  Scenario: NotificationsAPI reports the failure instead of confirming
    Given a PaymentProcessedEvent with Status "Rejected" has been published for OrderId "<id>"
    When NotificationsAPI consumes that event
    Then NotificationsAPI logs a simulated payment-failed email to the console
    And no purchase-confirmation email is logged
```

## Feature: Order state machine

```gherkin
Feature: Order state transitions
  As an operator
  I want order state to move only forward
  So that a late or duplicated event can never corrupt a settled order

  Scenario Outline: The library reflects only paid orders
    Given I have an order with Status <status>
    When I GET /api/library
    Then the game is <visibility> in my library

    Examples:
      | status  | visibility |
      | Pending | absent     |
      | Paid    | present    |
      | Failed  | absent     |

  Scenario: A settled order does not move backwards
    Given an order has Status "Paid"
    When a PaymentProcessedEvent with Status "Rejected" arrives late for that same OrderId
    Then the order remains "Paid"
    And the anomaly is logged

  Scenario: An unknown OrderId is handled safely
    Given a PaymentProcessedEvent arrives for an OrderId OrdersAPI has never seen
    When OrdersAPI consumes it
    Then no order is created from the event
    And the event is acknowledged without crashing the consumer
```

## Feature: Remove a game from the library

```gherkin
Feature: Remove a game from the library
  As a player
  I want to remove a game from my library
  So that I can repurchase it later without a stale entitlement blocking me

  Scenario: Removing an owned game frees it up for repurchase
    Given I own a game via a Paid order
    When I DELETE /api/library/{gameId} and confirm
    Then the game no longer appears in a subsequent GET /api/library
    And a subsequent POST /api/orders for that same gameId succeeds instead of returning 409
    And the original order's Status remains "Paid"

  Scenario: Removal is not a refund
    Given I own a game via a Paid order
    When I DELETE /api/library/{gameId}
    Then the order's Status stays "Paid"
    And no Payment record is modified

  Scenario: A game not owned cannot be removed
    Given I do not own the requested game
    When I DELETE /api/library/{gameId}
    Then the request returns 404
```

## Feature: Payment gateway selection

```gherkin
Feature: Swappable payment gateway chain
  As an operator
  I want to choose an ordered list of payment gateways by configuration
  So that the system runs offline in tests and falls back gracefully against real sandboxes in a demo

  Scenario Outline: Simulated outcomes follow the price rule
    Given PaymentGateway:Providers is set to "simulated"
    When PaymentsAPI processes an OrderPlacedEvent with TotalPrice <price>
    Then the payment outcome is <status>
    And processing the same order again produces <status> every time, never a random result

    Examples:
      | price   | status   |
      | 29.99   | Approved |
      | 0.00    | Approved |
      | 1500.00 | Rejected |
      | 49.13   | Rejected |

  Scenario: The pending state is observable
    Given PaymentGateway:Providers is "simulated" and PAYMENT_PROCESSING_DELAY_SECONDS is 5
    And I am authenticated
    When I POST an order and immediately GET that order
    Then its Status is "Pending"
    And the game is not yet in my library
    And after the delay elapses, the order's Status is "Paid" and the game appears in my library

  Scenario: Switching the gateway chain requires no rebuild
    Given the system is deployed with PaymentGateway:Providers set to "simulated"
    When PaymentGateway:Providers is changed to "abacatepay,mercadopago,simulated" in the ConfigMap and the Deployment is restarted
    Then PaymentsAPI tries AbacatePay first for each new order
    And no container image was rebuilt and no source file was changed

  Scenario: An unavailable gateway falls through to the next one in the chain
    Given PaymentGateway:Providers is "abacatepay,mercadopago,simulated"
    And AbacatePay has no API key configured
    When PaymentsAPI processes an OrderPlacedEvent
    Then AbacatePay is skipped without failing the order
    And Mercado Pago is tried next
    And if Mercado Pago is also unavailable, the order is still charged via the simulated gateway
```

## Feature: Real payment gateway confirmation via polling

This is the **active** confirmation path for real gateways in this local topology — see `notes.md` 38 for why polling stands in for the webhook design below, which is built but currently unreachable (no public Ingress in this environment).

```gherkin
Feature: Poll a real gateway until the charge resolves
  As the system
  I want to confirm a real gateway's charge without an inbound public URL
  So that PaymentsAPI can run entirely on a local cluster with no tunnel

  Scenario: A charge starts Processing and is confirmed by polling
    Given PaymentGateway:Providers includes "abacatepay"
    When PaymentsAPI processes an OrderPlacedEvent
    Then a Payment row is persisted with Status "Processing" and no PaymentProcessedEvent is published yet
    And PaymentsAPI immediately triggers AbacatePay's dev-mode "simulate-payment" endpoint so no human has to click anything
    And PaymentStatusPollingService polls AbacatePay's status endpoint on an exponential backoff
    When the provider reports the charge as paid
    Then PaymentsAPI publishes a PaymentProcessedEvent with Status "Approved" for that OrderId

  Scenario: A charge that never resolves eventually settles as Rejected
    Given a Payment row has been Processing for PaymentGateway:Polling:MaxAttempts polling attempts
    When PaymentStatusPollingService polls again and the provider still reports it unresolved
    Then the Payment is forced to Status "Rejected"
    And a PaymentProcessedEvent with Status "Rejected" is published
    And the order never stays Pending forever
```

## Feature: Real payment gateway webhook (built, scoped for a future public deployment)

This describes `IPaymentWebhookHandler` and the `POST /api/payments/webhooks/{provider}` endpoint as actually built — still architecturally correct, and the one exception `notes.md` 3 carves out of "no webhooks between our own services." Nothing in this project's local topology can reach this route today (no public Ingress); the scenarios above under "confirmation via polling" describe the path that's actually active. See `notes.md` 38.

```gherkin
Feature: AbacatePay sandbox webhook
  As an operator
  I want payment outcomes to arrive from the real provider
  So that the approval genuinely originates outside the system, once a public Ingress exists

  Scenario: A signed webhook produces a domain event
    Given PaymentGateway:Providers includes "abacatepay"
    And a payment has been created in AbacatePay dev mode for OrderId "<id>"
    When AbacatePay POSTs a payment-completed webhook with a valid signature
    Then PaymentsAPI verifies the signature before parsing the body
    And PaymentsAPI publishes a PaymentProcessedEvent with Status "Approved" for OrderId "<id>"
    And the event carries no AbacatePay-specific vocabulary, only OrderId, UserId, and Status
    And if PaymentStatusPollingService had already finalized the same Payment first, this webhook is a harmless no-op

  Scenario: An unsigned or tampered webhook is rejected
    Given PaymentGateway:Providers includes "abacatepay"
    When a webhook arrives with a missing, malformed, or incorrect signature
    Then the request is rejected
    And no PaymentProcessedEvent is published
    And the rejection is logged as a security event

  Scenario: The provider retries until acknowledged
    Given AbacatePay POSTs a valid webhook to PaymentsAPI
    When PaymentsAPI processes it successfully
    Then PaymentsAPI responds with HTTP 200
    And the provider does not retry the notification

  Scenario: Provider credentials never appear outside a Secret
    Given the system is deployed with PaymentGateway:Providers including "abacatepay"
    When I inspect the manifests, the container image, and the repository history
    Then the AbacatePay API key and webhook signing secret appear only as references to a Kubernetes Secret
    And neither value is hardcoded anywhere
```

## Feature: Cross-service authorization

```gherkin
Feature: Shared JWT authorization across services
  As an API consumer
  I want the same token to work across every service
  So that I authenticate once with UsersAPI and use the whole system

  Scenario: A token issued by UsersAPI is accepted elsewhere
    Given I have logged in via UsersAPI and hold a valid access token
    When I call a protected CatalogAPI or OrdersAPI endpoint with "Authorization: Bearer <token>"
    Then the response status is 200 OK, not 401

  Scenario: The browser session is an HttpOnly cookie, not a token the page can read
    When I log in through the web app
    Then the response sets a "fiap_session" cookie that is HttpOnly and SameSite=Strict
    And the response body does not contain the access token
    And a request carrying only that cookie is authenticated

  Scenario: A cookie-authenticated write needs the CSRF header
    Given I am signed in with the session cookie only
    When I send a POST, PUT, PATCH or DELETE without "X-Requested-With", or flagged "Sec-Fetch-Site: cross-site"
    Then the response status is 403 Forbidden

  Scenario: Only UsersAPI can sign tokens
    Given a token signed with any key other than UsersAPI's private key, or an HS256 token keyed with the public key
    When I send it to any protected endpoint
    Then the response status is 401 Unauthorized

  Scenario: A missing token is rejected independently by each service
    When I call any protected endpoint on UsersAPI, CatalogAPI, OrdersAPI, PaymentsAPI, or NotificationsAPI without a bearer token
    Then each responds 401 Unauthorized on its own, without calling UsersAPI synchronously to check

  Scenario: An expired or malformed token is rejected
    When I call a protected endpoint on any service with an expired or malformed bearer token
    Then the response status is 401 Unauthorized

  Scenario: A user sees only their own library
    Given user A and user B each have Paid orders
    When user A calls GET /api/library with their own token
    Then only user A's games are returned
    And none of user B's games are visible

  Scenario: A client cannot grant itself a game
    Given I am authenticated
    And I have a Pending order
    When I call OrdersAPI directly claiming the payment succeeded, with no PaymentProcessedEvent having been published
    Then the order remains "Pending"
    And the game never becomes owned on the client's say-so
```

## Feature: Event consumer resilience

```gherkin
Feature: Idempotent event consumption
  As an operator
  I want redelivered events to be safe to reprocess
  So that a broker retry or a provider webhook retry never duplicates a side effect

  Scenario: A redelivered UserCreatedEvent does not send two welcome emails
    Given NotificationsAPI has already processed a UserCreatedEvent for user "player@example.com"
    When the same event is redelivered
    Then no second welcome email is logged for that user

  Scenario: A redelivered PaymentProcessedEvent does not duplicate a library entry
    Given OrdersAPI has already marked OrderId "<id>" as "Paid"
    When the same event is redelivered for that OrderId
    Then the order remains "Paid"
    And the game appears exactly once in the user's library

  Scenario: A redelivered OrderPlacedEvent does not charge twice
    Given PaymentsAPI has already processed OrderId "<id>"
    When the same OrderPlacedEvent is redelivered
    Then no second PaymentProcessedEvent is published for that OrderId

  Scenario: One OrderId traces the whole flow
    Given a purchase completes for OrderId "<id>"
    When I search the structured logs of all five services for that OrderId
    Then each service that participated logged at least one line carrying it
    And the full sequence can be reconstructed in order
```

## Feature: Kubernetes deployment shape

```gherkin
Feature: Kubernetes deployment rules
  As an operator running the system locally
  I want every workload managed correctly
  So that the cluster matches the mandatory deployment rules

  Scenario: No bare Pods exist
    Given the local cluster has the system's namespace applied
    When I list all Pods in that namespace
    Then every Pod is owned by a Deployment
    And no Pod exists without an owning Deployment

  Scenario: Non-sensitive configuration comes from a ConfigMap
    Given all backend services are deployed
    When I inspect each Deployment's environment configuration
    Then queue/topic names, service base URLs, and PAYMENT_GATEWAY_PROVIDERS are sourced from a ConfigMap
    And none are hardcoded in the Deployment spec or the container image

  Scenario: Sensitive configuration comes from a Secret
    Given all backend services are deployed
    When I inspect each Deployment's environment configuration
    Then database connection strings, the JWT private signing key (only in UsersAPI), broker credentials, and payment provider keys are sourced from a Secret, and none of them has a default value in the repository
    And none are hardcoded in the Deployment spec or the container image

  Scenario: The full local environment comes up from a clean cluster
    Given a clean local Kubernetes cluster with no prior state
    When the orchestration repo's bring-up procedure is applied
    Then the message broker, the databases, the gateway, all backend services, and the frontend become ready
    And each backend service exposes a working health check
```

## Feature: API gateway (Phase 3)

Kong is the only entry point. It validates the JWT before any service sees the request; the services still validate it themselves. See `notes.md` 99.

```gherkin
  Scenario: A protected route without a token is rejected at the gateway
    Given the system is running behind the Kong gateway
    When I call a protected route such as GET /api/catalog without a token
    Then the response is 401
    And the request never reaches catalog-api

  Scenario: A garbage or expired token is rejected at the gateway
    When I call GET /api/catalog with an Authorization bearer that is not a valid, unexpired JWT signed by the system
    Then the response is 401

  Scenario: Public routes need no token
    When I call POST /api/users/login, POST /api/users/register or GET /api/users/config without a token
    Then the gateway forwards the request to users-api

  Scenario: Service metrics are not reachable from outside the cluster
    When I request /metrics through the gateway
    Then I do not get Prometheus metrics
```

## Feature: Game reviews (Phase 3, MongoDB)

Reviews live in MongoDB; the game stays in PostgreSQL and the review only references its id. See `notes.md` 100.

```gherkin
  Scenario: A player reviews a game
    Given I am authenticated and the game exists
    When I PUT my review for the game with a rating from 1 to 5
    Then the review is stored under my user id
    And the game's review summary reflects it

  Scenario: Saving a second review overwrites the first
    Given I already reviewed a game
    When I PUT another review for the same game
    Then there is still exactly one review by me for that game
    And it keeps its original id and creation time

  Scenario: A rating outside 1 to 5 is rejected
    When I PUT a review with rating 9
    Then the response is 400 with a field-level error

  Scenario: Reviewing a game that does not exist
    When I PUT a review for an unknown game id
    Then the response is 404
```

## Feature: Redis cache degrades instead of failing (Phase 3)

```gherkin
  Scenario: A repeated catalog query is served from the cache
    Given I listed the catalog once
    When I list it again with the same filters
    Then the second response is served from Redis, not PostgreSQL

  Scenario: A write invalidates the cached lists
    Given the catalog list is cached
    When an admin creates, updates or deletes a game
    Then the next list reflects the change

  Scenario: Redis is down
    Given Redis is unreachable
    When I list the catalog
    Then the response is still 200, served from PostgreSQL
    And only the first request after the outage pays the cache timeout
```

## Feature: Observability (Phase 3, Prometheus and Grafana)

```gherkin
  Scenario: Prometheus scrapes the instrumented services
    Given users-api and catalog-api are running
    Then Prometheus reports both scrape targets as up

  Scenario: The dashboard shows real errors
    Given catalog-api's database is unreachable and requests to it fail with 500
    Then the Grafana dashboard's 5xx error rate for catalog-api rises above zero
    And requests without errors show 0%, not "No data"
```

## Feature: Serverless notifications (Phase 3, deployed and verified on AWS)

An AWS Lambda triggered by SQS sends the emails, fed by `sqs-bridge` from RabbitMQ. The stack is deployed to AWS (us-east-2) and was verified end to end (`notes.md` 104, 106); the scenarios below are also covered against DynamoDB Local and ElasticMQ in the repos' tests.

```gherkin
  Scenario: A new user gets a welcome email
    Given the bridge forwarded a UserCreatedEvent to the queue
    When the function runs
    Then one welcome notification is recorded for that user and the email is sent (or logged, with the console provider)

  Scenario: A duplicate SQS delivery sends one email
    Given the same event is delivered to the function twice, even concurrently
    Then exactly one email is sent, because only one conditional write can claim the dedupe key

  Scenario: A payment event that races its user's projection is retried, not lost
    Given a PaymentProcessedEvent arrives before the UserCreatedEvent that populates the projection
    When the function runs
    Then that record is reported as failed and retried by SQS
    And after the projection exists, the purchase notification is sent

  Scenario: One bad message does not fail the batch
    Given a batch of ten messages in which one is malformed
    Then only that message is retried, and after the redrive limit it lands in the dead-letter queue
```

## Feature: Notifications processor and source (Phase 3)

Who processes the welcome and purchase notifications is one setting, `global.notifications.processor` (`Notifications__Processor` in `notifications-api`): `local` (default), `lambda` or `both` (`notes.md` 106). Every notification carries a `source`: `local` (processed by `notifications-api`), `lambda` (the function on AWS) or `lambda-local` (the same function on the local SQS / DynamoDB stand-in, `notes.md` 114, 117).

```gherkin
  Scenario: By default the cluster processes notifications itself
    Given the processor is local
    When a user registers and buys a game
    Then notifications-api records a welcome and a purchase notification in PostgreSQL
    And each carries source "local"
    And no sqs-bridge pod exists

  Scenario: The Lambda processes them when so configured
    Given the processor is lambda and the notifications-function stack is deployed
    When a user registers and buys a game
    Then the Lambda records the notifications in DynamoDB with source "lambda"
    And notifications-api only reads them back, and consumes no UserCreatedEvent or PaymentProcessedEvent

  Scenario: The local stand-in processes them without an AWS account
    Given the processor is lambda and global.aws.local.enabled is true (or make local-aws on Compose)
    When a user registers and buys a game
    Then the runner hands the queued messages to the same function, which records them in DynamoDB Local with source "lambda-local"
    And notifications-api reads them back from DynamoDB Local
    And a message the function cannot handle ends in the dead-letter queue after five receives

  Scenario: Both processors can run at once, to compare them
    Given the processor is both
    When a user registers and buys a game
    Then the same purchase has two notifications, one with source "local" and one with source "lambda" (or "lambda-local" on the local stand-in)
    And each source lists its own notification on its own tab
    And nothing de-duplicates them across sources

  Scenario: The admin sees who processed each notification
    Given notifications from the three sources exist
    When an admin opens the system events page or an order's detail
    Then each notification shows a "processed by" badge: "Local (cluster)", "AWS Lambda" or "Lambda local"
    And its origin is "notifications-api" for source "local" and "notifications-function" for "lambda" and "lambda-local"

  Scenario: Each source has its own tab
    Given notifications exist in more than one source
    When an admin opens the Notifications tab of the system events page
    Then there is one sub-tab per source: local processing, local Lambda and AWS Lambda
    And each sub-tab lists only its own source, never a merged list
    And the tab and sub-tab are part of the URL (?tab=notifications&source=...)

  Scenario: A source can be listed whichever processor is set
    Given the processor is lambda and PostgreSQL still holds notifications written earlier in local mode
    When an admin opens the local-processing sub-tab
    Then the earlier notifications are listed
    And the sources endpoint reports processing false for it

  Scenario: A source that is not configured says what to configure
    Given the installation has no DynamoDB Local and no DynamoDB on AWS
    When an admin opens the local Lambda sub-tab
    Then the screen explains that the source is not configured and names the Helm value or Compose target that enables it
    And GET /api/notifications/admin?source=lambda-local answers 409 with reason "not-configured"

  Scenario: A source that is down says why and what to check
    Given the DynamoDB Local pod is not running
    When an admin opens the local Lambda sub-tab
    Then the screen shows the reason (unreachable) and tells the admin which pods to check
    And GET /api/notifications/admin?source=lambda-local answers 503 with reason "unreachable"
    And the other sub-tabs keep working

  Scenario: A wrong setting is refused instead of silently ignored
    When the processor is neither local, lambda nor both
    Then the chart fails to render and the service refuses to start, naming the setting

  Scenario: The Lambda target decides which stack receives the new notifications
    Given the processor is lambda or both, and both the local stack and the AWS settings are configured
    When global.notifications.lambdaTarget is "aws"
    Then the sqs-bridge sends to the queue on AWS and the AWS Lambda tab is the one marked as receiving
    And the local Lambda tab stays listable and is marked as history only
    And with lambdaTarget "local" the roles are swapped
    And with "auto" the target is local when global.aws.local.enabled is true and no global.aws.queueUrl is given, aws otherwise

  Scenario: The history of the local Lambda survives a restart
    Given the local stack runs and the local Lambda has processed notifications
    When the dynamodb-local pod is deleted and recreated
    Then the same notifications are listed again on the local Lambda tab
    And the runner does not recreate tables that already exist

  Scenario: The AWS values are required only for what is used on AWS
    Given the processor is lambda or both and the target is aws
    When global.aws.queueUrl or the aws.bridge keys are missing
    Then the chart fails to render, saying which value is missing
    And a global.aws.notificationsTable without the aws.reader keys also fails to render
    But with the target local no AWS value is needed
```

## Feature: Game reviews in the frontend (Phase 3)

Reviews are one document per user and game in MongoDB; the game carries a derived average that an event recomputes (`notes.md` 108).

```gherkin
  Scenario: A player rates a game and comments
    Given I am signed in
    When I give a game 4 stars and a comment
    Then my review is saved immediately
    And it appears in the game's list under my name as "You"

  Scenario: A rating outside 1 to 5 is refused
    When I try to save a review with 9 stars
    Then the request is rejected with 400

  Scenario: Editing my own review keeps one review per user and game
    Given I already reviewed a game
    When I change the stars and the comment
    Then there is still exactly one review of mine for that game
    And it shows that it was edited

  Scenario: The review says whether the author bought the game
    Given I have a Paid order for a game
    When I review it
    Then my review is tagged "bought this game"
    And someone who never bought it is tagged "has not bought this game"
    And if orders-api cannot be asked, the review is saved without a tag

  Scenario: Buying a game after reviewing it turns the tag to bought
    Given I reviewed a game I had not bought, so my review says "has not bought this game"
    When I buy that game and the order becomes Paid
    Then orders-api publishes OrderPaidEvent
    And my review of that game changes to "bought this game"
    And an order that stays Pending or fails changes nothing

  Scenario: My own review leads the list and carries edit and delete
    Given I wrote a review of a game
    When I open the game's reviews
    Then my review is the first one on page 1
    And only my review shows Edit and Delete
    And if an admin removed it, it still leads my list, marked removed with the criterion and the reason, without those buttons

  Scenario: Reviewers' names come from users-api
    When the reviews of a game are listed
    Then each author is shown as first name and the initial of the last name
    And no e-mail address is returned
    And if users-api is down, the author is shown as "Jogador"

  Scenario: The game's average is recomputed after a review changes
    Given a game has no reviews
    When a review is saved
    Then GameReviewsChangedEvent is published
    And shortly afterwards the game's rating count and average reflect it
    And a duplicate delivery of the event changes nothing

  Scenario: The catalog can be sorted and filtered by rating
    When I sort by rating, best first
    Then rated games come first, ordered by average and then by number of reviews
    And unrated games come last
    When I sort by rating, worst first
    Then unrated games are still last
    When I filter by a minimum of 4 stars
    Then only games whose average is at least 4 are listed

  Scenario: An admin removes a review with a criterion and a reason
    Given a review by another user
    When an admin removes it with the criterion "Spam" and a reason
    Then it disappears from the public list and from the average
    And the author sees that it was removed, with the criterion and the reason
    And the author cannot edit or delete it
    But an admin can restore it, and the average counts it again

  Scenario: Removing a review needs a reason
    When an admin removes a review without a reason, or with a criterion outside the list
    Then the request is rejected with 400
    And a player who tries to moderate gets 403
```

