**English** · [Português](AWS_DEPLOY_WALKTHROUGH.pt-BR.md)

# Walkthrough — deploying the serverless notifications to AWS, once the account worked

**Status: done and verified on 2026-12-01.** The `notifications-function` stack (AWS Lambda, SQS, DynamoDB, two IAM users) was deployed to a new personal AWS account in **us-east-2 (Ohio)**, wired to the k3s cluster, and `EXPECT_NOTIFICATIONS=1 scripts/smoke.sh` passed **23/23**, including a purchase and a registration that travelled `sqs-bridge` → SQS → Lambda → DynamoDB and were read back through `notifications-api`. This page records what was done, in order, and what went wrong on the way. The decision record is `notes.md` 104.

## 1. Why this took a detour

The first `sam deploy` failed with `explicit deny in a service control policy`, and a read-only probe showed Lambda, SQS, DynamoDB and CloudFormation denied. We suspected the Free plan, then a pending account verification. **It was the region:** a Free-plan account is assigned one region (here *us-east-2 (Ohio)*; the console says "Return to United States (Ohio) us-east-2… to access other regions, upgrade your plan"), and every earlier attempt ran in `us-east-1`. The same probe in `us-east-2` allowed everything, with no upgrade. The CloudShell message "account verification is in progress" was **not** explained by this and may be a separate matter.

## 2. Prerequisites

- An AWS account and an IAM user for deploying (here `fiap-deployer`, not the root account), plus a [budget alert](https://console.aws.amazon.com/billing/home#/budgets) set first.
- The [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), the [SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) and Docker (no local .NET needed).
- A running cluster with the system up (13 pods). On a machine running Cloudflare WARP, **disconnect it first** (`warp-cli disconnect`) — see `KIND_STARTUP_FAILURE.en-US.md` §6.
- Your AWS CLI profile name: `aws configure list-profiles`; check it with `aws sts get-caller-identity`.

## 3. Step by step

Part 1 — deploy to AWS (creates real resources):

1. `cd repos/notifications-function`
2. `export AWS_PROFILE=<profile>` and `export AWS_DEFAULT_REGION=us-east-2`.
3. `bash scripts/aws-probe.sh` — Lambda, SQS, DynamoDB and CloudFormation must read `LIBERADO` (allowed). If not, see §4.
4. `make build` — publishes the function into `build/function/` inside a .NET SDK container. It ends with `Built build/function (...)`.
5. `sam deploy --guided` — accept the defaults (they come from `samconfig.toml`: stack `fiap-games-notifications`, region `us-east-2`, `EmailProvider=console`, leave `ResendApiKey` empty); answer `y` to the IAM role creation and to `Deploy this changeset?`. It ends with `Successfully created/updated stack`.
6. `aws cloudformation describe-stacks --stack-name fiap-games-notifications --query "Stacks[0].Outputs" --output table` — note `QueueUrl`, `NotificationsTableName`, `BridgeUserName`, `ReaderUserName`.

Part 2 — two access keys (secrets: never paste them in chat, never commit them):

7. `aws iam create-access-key --user-name <BridgeUserName>` → for `sqs-bridge`.
8. `aws iam create-access-key --user-name <ReaderUserName>` → for `notifications-api`. The secret is shown once.

Part 3 — connect the cluster:

9. `cd ../orchestration`, then:
   ```bash
   helm upgrade fiap-games . --kubeconfig <kubeconfig> --reset-then-reuse-values \
     --set global.notifications.processor=lambda --set global.aws.region=us-east-2 \
     --set global.aws.queueUrl=<QueueUrl> \
     --set global.aws.notificationsTable=<NotificationsTableName> \
     --set aws.bridge.accessKeyId=<id> --set aws.bridge.secretAccessKey=<secret> \
     --set aws.reader.accessKeyId=<id> --set aws.reader.secretAccessKey=<secret>
   ```
10. `kubectl wait -n fiap-games --for=condition=ready pod --all --timeout=240s` — 15 pods, now including `sqs-bridge` and `notifications-api`.
11. `EXPECT_NOTIFICATIONS=lambda scripts/smoke.sh <gateway url>` — expect `23 passed, 0 failed`. To go back to the cluster processing notifications itself, `--set global.notifications.processor=local` (or `both` to compare); see `notes.md` 106.

## 4. What went wrong, and why

| Symptom | Cause | Fix |
|---|---|---|
| `explicit deny in a service control policy` for Lambda, SQS, DynamoDB, CloudFormation | the account is assigned to one region and the commands ran in another | use the assigned region (`us-east-2`); the repo's defaults now say so |
| `sam build` → `No dotnet cli executable found!` | `sam build` looks for a local .NET SDK, which this machine does not have | use `make build` (Docker) and then `sam deploy`; the template's `CodeUri` is `build/function` |
| `scripts/aws-probe.sh: Set AWS_PROFILE first` | the script refuses to guess which account to read | `export AWS_PROFILE=<profile>` |
| Probes failing with `no route to host` right after enabling AWS (k3s only) | Cloudflare WARP connected routes the pod network into its tunnel | `warp-cli disconnect` |

## 5. Where to see the Lambda run

All in region **us-east-2**:

- **Lambda console → the function → Monitor:** invocations, duration, errors (graphs lag by a minute or two), and *View CloudWatch logs*.
- **CloudWatch → Log groups → `/aws/lambda/<FunctionName>`:** one stream per execution. With `EmailProvider=console` the welcome and purchase e-mails are printed here instead of being sent.
- **DynamoDB → Explore items → the notifications table:** the rows the function recorded.
- From a terminal: `make logs` in `repos/notifications-function`.

## 6. Tear down and cost

`sam delete --stack-name fiap-games-notifications`, then delete the two access keys in IAM. Nothing else was created. The real cost was **not measured**.

## 7. Not verified

The real monthly cost; a message landing in the dead-letter queue; a real e-mail provider (`EmailProvider=resend`); and that the optional `terraform/` creates what the SAM template creates (it was never applied).
