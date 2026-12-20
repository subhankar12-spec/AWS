# Amazon DynamoDB — Production Engineering Handbook

## 1. Purpose and mental model

managed key-value and document database with predictable low-latency access at scale. The service boundary is important: understand which control-plane operations AWS manages and which data, identity, configuration and recovery responsibilities remain with the workload owner.

## 2. Request and data flow

`workload IAM identity → DynamoDB API → partition-key routing → item/partition storage → optional GSI, Streams or global table replication`

Trace a real request end to end. Identify the caller identity, DNS/network path, service API or protocol, resource policy, encryption dependency and downstream response. A successful control-plane configuration does not prove the data plane is healthy.

## 3. Architecture and core behavior

Data modeling starts from access patterns. A table's partition key distributes items; sort keys enable ordered/range access within a partition-key value. GSIs support alternate key access patterns and have their own capacity/consistency behavior; LSIs must be defined at table creation. Strongly consistent reads are supported for tables and LSIs in supported modes, but not GSIs or global secondary replicas. Transactions and conditional writes help enforce invariants.

## 4. Security and identity

Use IAM actions scoped to table/index resources and condition keys where practical. Encrypt at rest with AWS-owned, AWS-managed or customer-managed KMS keys. Use VPC endpoints where appropriate and avoid embedding long-lived credentials in applications. Protect backups, exports and streams as data-bearing resources.

Apply least privilege to humans, automation and workload identities separately. Prefer temporary credentials and resource-scoped permissions. Treat resource policies, identity policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and protect sensitive outputs.

## 5. Reliability, scaling and recovery

Design for the documented delivery, consistency, retry and failover semantics rather than assuming exactly-once behavior or instantaneous recovery. Set explicit RTO/RPO where data is involved. Use bounded retries with backoff, idempotency for side effects, capacity headroom and tested rollback/restore procedures. Review service quotas before launch and load-test realistic traffic patterns.

## 6. Observability and troubleshooting

Choose on-demand or provisioned capacity from traffic predictability. Monitor throttled requests, consumed capacity, latency, system errors, hot keys, GSI back-pressure and replication health. Use adaptive capacity as a resilience feature, not as a substitute for good partition-key design. TTL deletion is asynchronous; it is not an exact scheduler.

## 7. Common failure modes

Hot partition from low-cardinality keys, GSI throttling, scans in request paths, unhandled conditional-check failures, duplicate stream processing and global-table conflict assumptions.

For an incident, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Read/write request units or on-demand request pricing, storage, backups, exports, Streams and data transfer. Item size, indexes and access patterns influence cost; unnecessary GSIs multiply write/storage cost.

Estimate steady-state and peak costs. Include supporting services, data transfer, logs, backups, KMS, network endpoints and idle resources. Validate current regional pricing and quotas before implementation.

## 9. Terraform and automation standards

Use reusable modules with explicit inputs/outputs, predictable naming and tags. Pin provider/module versions, keep state protected, review plans for public exposure and destructive replacement, and test create/update/destroy paths. Do not place secret values in source control, user data, pipeline logs or plaintext state. Prefer drift detection and peer review for production changes.

## 10. Production readiness checklist

- Workload and service roles use least privilege.
- Resource policies and encryption dependencies are reviewed.
- Network exposure is intentional and documented.
- Availability and retry semantics are understood by callers.
- Metrics, logs, audit events and alarms cover failure modes.
- Quotas, capacity and scaling behavior are validated.
- Backup, rollback or replay is tested where applicable.
- Cost model and ownership are documented.
- IaC plan is reviewed and cleanup is verified in labs.

## Official references

- [AWS documentation — Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
