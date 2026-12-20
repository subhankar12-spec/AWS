# Tier 2 — Cross-Service Production Architecture Patterns

## 1. Global web application

**Request path:** Route 53 alias → CloudFront distribution → origin (ALB, S3 or API endpoint) → application → data service.

- Route 53 owns authoritative DNS and health/failover routing decisions; CloudFront provides edge caching and TLS termination.
- Use an origin access control (OAC) for private S3 origins. Do not make an origin bucket public merely to serve CloudFront.
- Restrict direct access to an ALB origin where feasible, and validate host headers, TLS, origin paths and health checks.
- Cache static assets aggressively with versioned names. Treat authenticated or personalized responses as uncacheable unless cache keys and authorization are designed carefully.
- Observe DNS health, CloudFront cache hit ratio, origin latency/errors, ALB target health and application SLOs as separate layers.

## 2. Relational application data

Application tasks access RDS through private subnets and narrowly scoped security groups. Credentials are retrieved from Secrets Manager using workload IAM roles. Use Multi-AZ for availability, automated backups and point-in-time recovery for recovery, and read replicas only for read scaling or supported DR patterns. A read replica is not a backup. Test failover, connection retry behavior, DNS re-resolution and connection-pool recovery.

## 3. High-throughput key-value workloads

Use DynamoDB partition keys that distribute traffic and align with access patterns. Define GSIs for alternate query patterns before launch; avoid table scans in latency-sensitive paths. Use conditional writes for concurrency, TTL for eventual expiry, Streams for change-driven workflows and on-demand or provisioned capacity based on workload predictability. Monitor throttling, consumed capacity, hot keys and replication lag for global tables.

## 4. Reliable asynchronous processing

Producer → SNS topic (fan-out) → SQS queues per consumer → Lambda/worker → idempotent side effect.

- Queue buffering absorbs bursts; visibility timeout must exceed realistic processing duration.
- Configure DLQs/redrive, retention, encryption, least-privilege queue policies and alarms on age/depth.
- SNS delivery and SQS processing are at-least-once in common configurations: consumers must tolerate duplicates.
- Use an idempotency key and durable deduplication record for non-idempotent business operations.
- Define poison-message handling, replay approval and operational ownership.

## 5. CI/CD with managed AWS stages

CodePipeline orchestrates source, build, test, approval and deployment stages. CodeBuild executes isolated builds; CodeDeploy coordinates supported deployment targets and strategies. Separate service roles by stage, protect artifact buckets, encrypt artifacts, pin dependencies and retain immutable build provenance. Promotion should use the same tested artifact, not rebuild different bytes for production.

## 6. Multi-account governance

AWS Organizations provides account hierarchy, consolidated billing and policy guardrails. SCPs limit maximum permissions but do not grant permissions. AWS Config records configuration state and evaluates rules; aggregate findings centrally. Keep security/log archive accounts protected, separate deployment roles, and test policy changes in a sandbox OU before broad rollout.

## 7. Recovery and data protection

AWS Backup centralizes backup plans, selections, vaults, lifecycle and cross-account/cross-Region copies for supported resources. Protect vaults with appropriate access controls and Vault Lock where compliance requires it. A successful backup job is not proof of recoverability: test restores, measure RTO/RPO, validate application consistency and document restore ownership.

## 8. Incident method

For a failed request or pipeline, identify the failing layer, request ID, principal, resource, timestamp and recent changes. Correlate service metrics, logs, CloudTrail and application telemetry. Change one control at a time, use reversible mitigations, preserve evidence and add a regression check. Do not solve an access problem by granting administrator permissions or a delivery problem by disabling validation.
