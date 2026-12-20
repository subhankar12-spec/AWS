# AWS CodeDeploy — Production Engineering Handbook

## 1. Purpose and mental model

Deployment orchestration for supported compute targets. Understand which control-plane work AWS manages and which application, identity, configuration, data and recovery responsibilities remain with you.

## 2. Request flow

`Revision → deployment group → lifecycle hooks/agent or platform integration → traffic shift → health validation/rollback`

Trace caller identity, network/API path, resource policy, encryption dependency, service response and downstream side effect. A successful configuration change does not prove the data plane is healthy.

## 3. Core architecture and behavior

Deployment groups define targets and deployment behavior. EC2/on-premises deployments use agent and AppSpec hooks; ECS/Lambda use platform integrations and traffic-shifting configurations. Blue/green, canary and linear approaches reduce blast radius only when health signals and rollback are meaningful.

## 4. Security and identity

Separate CodeDeploy service role, EC2 instance profile and application role. Restrict deployment target scope and artifact access. Treat hooks/scripts as privileged supply-chain code; review and sign/trace revisions.

Keep human, automation and workload identities separate. Evaluate identity policy, resource policy, KMS key policy, organization guardrails and network controls as distinct layers. Log administrative changes and redact sensitive payloads.

## 5. Reliability and scaling

Design for documented delivery, retry, consistency and failover semantics. Do not assume exactly-once processing or instantaneous recovery. Use bounded retries/backoff, idempotency for side effects, capacity headroom and tested rollback/replay. Check service quotas before launch and load-test realistic traffic.

## 6. Operations and troubleshooting

Inspect deployment state, lifecycle event, target health, agent logs and hook output. Make hooks idempotent and validate application readiness. Keep database migrations backward-compatible with rollback.

## 7. Failure modes

Agent offline, AppSpec path/permissions wrong, hook timeout, target mismatch, health-check failure, incompatible release or irreversible schema change.

During incidents, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Service deployment orchestration may have no general EC2 deployment fee; target compute, load balancers, ECS/Lambda and artifacts cost extra.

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
- [AWS documentation — AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
