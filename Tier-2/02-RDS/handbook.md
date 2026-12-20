# Amazon RDS — Production Engineering Handbook

## 1. Purpose and mental model

managed relational databases with automated operations around supported database engines. The service boundary is important: understand which control-plane operations AWS manages and which data, identity, configuration and recovery responsibilities remain with the workload owner.

## 2. Request and data flow

`application in private subnet → DB security group → RDS endpoint → database engine → storage and backup layer`

Trace a real request end to end. Identify the caller identity, DNS/network path, service API or protocol, resource policy, encryption dependency and downstream response. A successful control-plane configuration does not prove the data plane is healthy.

## 3. Architecture and core behavior

RDS manages provisioning, patching options, backups and supported high-availability features, while customers still own schema, queries, credentials, connection management, parameter choices and recovery validation. Multi-AZ deployments provide availability through synchronous replication/failover behavior that varies by deployment type. Read replicas are primarily for read scaling and some DR patterns; they are not interchangeable with Multi-AZ standby. Automated backups support point-in-time recovery within the retention window.

## 4. Security and identity

Place databases in private DB subnets; permit the DB port only from application security groups. Use TLS, encryption at rest with KMS, IAM database authentication where appropriate, Secrets Manager rotation where supported, and separate administrative access. Do not expose a database publicly for convenience.

Apply least privilege to humans, automation and workload identities separately. Prefer temporary credentials and resource-scoped permissions. Treat resource policies, identity policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and protect sensitive outputs.

## 5. Reliability, scaling and recovery

Design for the documented delivery, consistency, retry and failover semantics rather than assuming exactly-once behavior or instantaneous recovery. Set explicit RTO/RPO where data is involved. Use bounded retries with backoff, idempotency for side effects, capacity headroom and tested rollback/restore procedures. Review service quotas before launch and load-test realistic traffic patterns.

## 6. Observability and troubleshooting

Monitor CPU, memory-related indicators, storage, connections, IOPS/latency, replica lag and engine-specific metrics. Review Performance Insights/Database Insights availability, slow query logs and events. During failover, applications must re-resolve endpoints, discard stale pooled connections and retry with backoff. Capacity planning includes connection limits and storage growth.

## 7. Common failure modes

Connection exhaustion, long-running locks, slow queries, storage full, replica lag, failed rotation due to custom connection logic, failover retry storms and backup retention mismatch.

For an incident, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Instance class, storage type/size, provisioned IOPS, backup beyond included allowance, data transfer, Multi-AZ, replicas and extended support. Right-size from measured workload; do not trade away recovery objectives for a small saving.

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

- [AWS documentation — Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
