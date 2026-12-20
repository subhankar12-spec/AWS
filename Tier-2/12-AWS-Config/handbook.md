# AWS Config — Production Engineering Handbook

## Purpose and mental model

Resource inventory, configuration history and compliance evaluation. Understand which control-plane work AWS manages and which application, identity, configuration, data and recovery responsibilities remain with you.

## Request and data flow

`Resource change → configuration item/history → recorder/delivery → rule evaluation → compliance/remediation`

Trace caller identity, network/API path, resource policy, encryption dependency, service response and downstream side effect. A successful configuration change does not prove data-plane health.

## Core architecture and behavior

The configuration recorder captures supported resource configuration. Configuration items and history show changes. Managed/custom rules evaluate desired state; conformance packs group rules and remediation. Aggregators centralize visibility. Config is detective, not preventive: pair with SCPs, IAM and resource policies.

## Security and identity

Use dedicated recorder roles, protected S3 delivery bucket and SNS topic policies. Centralize aggregation into a security account. Protect history from modification. Custom rule Lambda roles should have only required read permissions.

Keep human, automation and workload identities separate. Evaluate identity policies, resource policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and redact sensitive payloads.

## Reliability, scaling and recovery

Design for documented delivery, consistency, retry and failover semantics. Do not assume exactly-once processing or instantaneous recovery. Use bounded retries/backoff, idempotency for side effects, capacity headroom and tested rollback/replay. Check quotas before launch and load-test realistic traffic.

## Operations and troubleshooting

Check recorder status, resource coverage, delivery channel, rule evaluation status, aggregator authorization and Region scope. Distinguish NON_COMPLIANT from NOT_APPLICABLE and evaluation errors. Auto-remediation must be idempotent and safe.

## Common failure modes

Recorder stopped; resource type not recorded; delivery bucket policy denies writes; rule evaluation delayed; aggregator authorization missing; remediation loop/destructive correction.

During incidents, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## Cost and capacity

Configuration items, rule evaluations, conformance packs and optional advanced features. Scope recording to compliance needs and verify account/Region coverage.

Include supporting services, transfer, logs, KMS, network endpoints and idle resources. Validate current regional pricing and quotas.

## Terraform and automation standards

Use reusable modules with explicit inputs/outputs, stable naming and tags. Pin provider/module versions, protect state, review plans for public exposure and destructive replacement, and test create/update/destroy. Keep secret values out of source, logs and plaintext state. Use drift detection and peer review for production.

## Production readiness

- Least-privilege roles and scoped resource policies.
- Encryption and key dependencies reviewed.
- Network exposure intentional and documented.
- Retry/failure semantics understood by callers.
- Metrics, logs, audit events and alarms cover failure modes.
- Quotas and scaling behavior validated.
- Recovery, rollback or replay tested.
- Cost model and owner documented.

## Official references
- [AWS documentation — AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
