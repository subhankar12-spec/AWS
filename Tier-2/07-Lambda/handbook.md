# AWS Lambda — Production Engineering Handbook

## 1. Purpose and mental model

Event-driven serverless compute. Understand which control-plane work AWS manages and which application, identity, configuration, data and recovery responsibilities remain with you.

## 2. Request flow

`Event source/API → invocation → execution environment → handler → downstream side effect → response/ack`

Trace caller identity, network/API path, resource policy, encryption dependency, service response and downstream side effect. A successful configuration change does not prove the data plane is healthy.

## 3. Core architecture and behavior

Cold starts include environment initialization. Warm reuse is not guaranteed. Concurrency controls parallel executions; reserved concurrency protects capacity/dependencies, provisioned concurrency pre-initializes environments at extra cost. Event source mappings poll supported sources and handle batches/checkpoints.

## 4. Security and identity

Use a dedicated least-privilege execution role and scoped invoke resource policy. Keep secrets in Secrets Manager/Parameter Store. VPC attachment requires deliberate subnet, SG, DNS and egress design; it does not automatically provide internet access.

Keep human, automation and workload identities separate. Evaluate identity policy, resource policy, KMS key policy, organization guardrails and network controls as distinct layers. Log administrative changes and redact sensitive payloads.

## 5. Reliability and scaling

Design for documented delivery, retry, consistency and failover semantics. Do not assume exactly-once processing or instantaneous recovery. Use bounded retries/backoff, idempotency for side effects, capacity headroom and tested rollback/replay. Check service quotas before launch and load-test realistic traffic.

## 6. Operations and troubleshooting

Monitor Errors, Duration, Throttles, ConcurrentExecutions and source-specific lag. Set realistic timeout/memory, use idempotency, understand sync/async retry semantics and configure DLQ/destinations/partial batch failure appropriately.

## 7. Failure modes

Timeouts, concurrency exhaustion, retry storms, poison batches, cold-start latency, VPC egress faults, package/runtime mismatch and duplicate side effects.

During incidents, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Requests, duration×memory, provisioned concurrency, ephemeral storage, transfer and supporting services.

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
- [AWS documentation — AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
