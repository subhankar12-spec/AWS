# AWS CodePipeline — Production Engineering Handbook

## 1. Purpose and mental model

Release workflow orchestration across source, build, test and deployment stages. Understand which control-plane work AWS manages and which application, identity, configuration, data and recovery responsibilities remain with you.

## 2. Request flow

`Source revision → pipeline execution → stages/actions → artifact store → deployment provider → release result`

Trace caller identity, network/API path, resource policy, encryption dependency, service response and downstream side effect. A successful configuration change does not prove the data plane is healthy.

## 3. Core architecture and behavior

Pipelines connect actions through artifacts. Execution modes govern concurrent execution behavior. Cross-account/Region actions require explicit roles, artifact stores and KMS permissions. Manual approval is a human gate, not a substitute for automated validation. Promote the exact tested artifact rather than rebuilding different bytes for production.

## 4. Security and identity

Use separate pipeline/action roles with narrow trust. Protect artifact buckets and KMS keys, restrict pipeline mutation and source connections, and prevent untrusted source from assuming production roles. Preserve immutable provenance.

Keep human, automation and workload identities separate. Evaluate identity policy, resource policy, KMS key policy, organization guardrails and network controls as distinct layers. Log administrative changes and redact sensitive payloads.

## 5. Reliability and scaling

Design for documented delivery, retry, consistency and failover semantics. Do not assume exactly-once processing or instantaneous recovery. Use bounded retries/backoff, idempotency for side effects, capacity headroom and tested rollback/replay. Check service quotas before launch and load-test realistic traffic.

## 6. Operations and troubleshooting

Inspect execution, stage/action output, artifact identity, source revision and CloudTrail changes. Define retries and rollback per stage. Green pipeline means configured actions passed, not that the application meets SLOs.

## 7. Failure modes

Role cannot assume target role, artifact decrypt denied, source connection/webhook failure, stale concurrent execution, approval delay or deployment of untested artifact.

During incidents, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Pipeline/action charges depend on pipeline type/provider; build minutes, storage, logs and target resources are additional.

Include supporting services, transfer, logs, KMS, network endpoints and idle resources. Validate current regional pricing and quotas before implementation.

## 9. Terraform and automation

Use reusable modules with explicit inputs/outputs, stable naming and tags. Pin provider/module versions, protect state, review plans for public exposure and destructive replacement, and test create/update/destroy. Keep secret values out of source, logs and plaintext state. Use drift detection and peer review for production.

## 10. Production readiness checklist

- Least-privilege roles and scoped resource policies.
- Encryption and key dependencies reviewed.
- Network exposure intentional and documented.
- Retry/failure semantics understood by callers.
- Metrics, logs, audit events and alarms cover failure modes.
- Quotas and scaling behavior validated.
- Recovery, rollback or replay tested.
- Cost model and operational owner documented.

## Official references
- [AWS documentation — AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
