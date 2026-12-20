# Tier 2 — Interview Preparation Framework

## Senior-level answer structure

For each service, answer in this order:

1. Business problem and service boundary.
2. Control plane, data plane and request/data flow.
3. Integration with identity, network, encryption and observability.
4. Availability model and failure domains.
5. Capacity, quotas, throttling and scaling behavior.
6. Security model and least-privilege permissions.
7. Backup, rollback, replay or recovery mechanism.
8. Cost drivers and design alternatives.
9. Operational signals, commands and incident runbook.

Avoid claiming that a managed service eliminates operations. It changes which layers AWS operates and which configuration, data, application and recovery responsibilities remain yours.

## High-value scenario prompts

- DNS resolves correctly but users receive stale content after a deployment. Separate DNS TTL, resolver caching and CloudFront object caching.
- RDS failover completed but the application remains unavailable. Investigate connection pools, DNS caching, retry storms, security groups and database recovery.
- DynamoDB throttles despite adequate table capacity. Investigate hot partition keys, uneven access patterns, GSI capacity and burst behavior.
- SQS queue age increases while consumers are healthy. Inspect visibility timeout, poison messages, concurrency, downstream throttling and batch failures.
- Lambda times out intermittently. Separate cold starts, initialization, downstream latency, concurrency limits, VPC networking and retry amplification.
- CodePipeline succeeds in build but deployment fails. Trace artifact identity, action role, target permissions, deployment health and rollback.
- A developer can create resources but an SCP blocks an API call. Explain the difference between an identity grant and an organization-level maximum-permission guardrail.
- A backup job succeeded but restore misses the RTO. Review restore throughput, dependency ordering, KMS access, network setup and application validation.

## Practical CLI investigation set

Use an authorized profile and region; replace placeholders.

```bash
aws sts get-caller-identity
aws route53 list-hosted-zones
aws rds describe-db-instances
aws dynamodb describe-table --table-name "$TABLE"
aws secretsmanager describe-secret --secret-id "$SECRET_ID"
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names All
aws sns get-topic-attributes --topic-arn "$TOPIC_ARN"
aws lambda get-function-configuration --function-name "$FUNCTION"
aws codepipeline get-pipeline-state --name "$PIPELINE"
aws organizations describe-organization
aws configservice describe-configuration-recorders
aws backup list-backup-plans
aws cloudfront get-distribution-config --id "$DISTRIBUTION_ID"
```

## Four-week revision plan

| Week | Focus | Output |
|---|---|---|
| 1 | Route 53, CloudFront, RDS | Draw request path and explain failover/restore |
| 2 | DynamoDB, Secrets Manager | Model access patterns and secret rotation |
| 3 | SQS, SNS, Lambda | Design idempotent event processing |
| 4 | Code services, Organizations, Config, Backup | Explain secure pipeline, guardrails and tested recovery |

## Readiness scorecard

Score each service 0–2 for architecture, security, failure diagnosis, observability, cost and hands-on implementation. A score of 2 means you can explain and defend a design, not merely recite a definition. Target at least 9/12 and be able to work through one incident without notes.
