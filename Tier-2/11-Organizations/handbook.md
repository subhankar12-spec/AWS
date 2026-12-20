# AWS Organizations — Production Engineering Handbook

## Purpose and mental model

Multi-account hierarchy, consolidated billing and policy guardrails. Understand which control-plane work AWS manages and which application, identity, configuration, data and recovery responsibilities remain with you.

## Request and data flow

`Management account → root → OUs → member accounts → inherited policies/delegated administration`

Trace caller identity, network/API path, resource policy, encryption dependency, service response and downstream side effect. A successful configuration change does not prove data-plane health.

## Core architecture and behavior

SCPs define the maximum permissions available to principals in member accounts; they do not grant permissions. Effective access still requires identity/resource grants and must satisfy explicit denies, boundaries and session controls. Delegated administration is available for supported services. Keep workloads out of the management account.

## Security and identity

Protect management account with strong MFA and minimal access. Use IAM Identity Center for workforce access, separate security/log archive accounts and restrict account creation, movement and policy attachment. Test SCPs in a sandbox OU and document break-glass paths.

Keep human, automation and workload identities separate. Evaluate identity policies, resource policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and redact sensitive payloads.

## Reliability, scaling and recovery

Design for documented delivery, consistency, retry and failover semantics. Do not assume exactly-once processing or instantaneous recovery. Use bounded retries/backoff, idempotency for side effects, capacity headroom and tested rollback/replay. Check quotas before launch and load-test realistic traffic.

## Operations and troubleshooting

Review OU hierarchy, attached policies, account state, delegated administrators, CloudTrail and billing. Roll out guardrails gradually and validate service-linked roles and emergency workflows.

## Common failure modes

SCP deny mistaken for missing identity permission; parent OU policy affects unexpected descendants; account moved to wrong OU; delegated admin not registered; management account used for workloads.

During incidents, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## Cost and capacity

Organizations itself generally has no separate per-account charge; member services, security tooling, logging, support and transfer drive spend.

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
- [AWS documentation — AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
