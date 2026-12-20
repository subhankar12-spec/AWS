# AWS Secrets Manager — Production Engineering Handbook

## 1. Purpose and mental model

secure storage, retrieval, rotation and lifecycle management for application secrets. The service boundary is important: understand which control-plane operations AWS manages and which data, identity, configuration and recovery responsibilities remain with the workload owner.

## 2. Request and data flow

`workload IAM role → GetSecretValue → Secrets Manager endpoint/service → KMS decrypt authorization → secret value returned to workload`

Trace a real request end to end. Identify the caller identity, DNS/network path, service API or protocol, resource policy, encryption dependency and downstream response. A successful control-plane configuration does not prove the data plane is healthy.

## 3. Architecture and core behavior

Secrets are versioned with staging labels such as AWSCURRENT and AWSPREVIOUS. Rotation uses a Lambda function or supported managed rotation integration and commonly follows create-secret, set-secret, test-secret and finish-secret phases. Applications should cache values with bounded refresh and reconnect safely after rotation. Secret rotation is a coordinated distributed change, not just a timer.

## 4. Security and identity

Grant GetSecretValue only to the workload that needs a specific secret ARN. Restrict KMS key use and secret resource policies; validate cross-account access deliberately. Use private interface endpoints where appropriate, redact values from logs, and never put secret values in Terraform state, user data, build logs or source control.

Apply least privilege to humans, automation and workload identities separately. Prefer temporary credentials and resource-scoped permissions. Treat resource policies, identity policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and protect sensitive outputs.

## 5. Reliability, scaling and recovery

Design for the documented delivery, consistency, retry and failover semantics rather than assuming exactly-once behavior or instantaneous recovery. Set explicit RTO/RPO where data is involved. Use bounded retries with backoff, idempotency for side effects, capacity headroom and tested rollback/restore procedures. Review service quotas before launch and load-test realistic traffic patterns.

## 6. Observability and troubleshooting

Monitor rotation failures, access patterns and API errors. Test rotation against the actual engine/client behavior. Design connection pools to handle old and new credentials during transition. Prefer managed rotation where supported; custom rotation Lambda must be idempotent, observable and recoverable.

## 7. Common failure modes

Rotation succeeds in service but application keeps stale pooled connections; Lambda cannot reach database; resource policy or KMS key policy denies decrypt; secret JSON schema changes unexpectedly; excessive API calls from uncached retrieval.

For an incident, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Per-secret monthly charge and API calls, plus Lambda, KMS and networking costs where applicable. Cache secrets securely to reduce calls without allowing indefinite stale credentials.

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

- [AWS documentation — AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
