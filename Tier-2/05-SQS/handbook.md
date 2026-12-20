# Amazon SQS — Production Engineering Handbook

## 1. Purpose and mental model

durable message buffering that decouples producers from consumers. The service boundary is important: understand which control-plane operations AWS manages and which data, identity, configuration and recovery responsibilities remain with the workload owner.

## 2. Request and data flow

`producer SendMessage → queue retention → consumer ReceiveMessage → visibility timeout → DeleteMessage after successful processing`

Trace a real request end to end. Identify the caller identity, DNS/network path, service API or protocol, resource policy, encryption dependency and downstream response. A successful control-plane configuration does not prove the data plane is healthy.

## 3. Architecture and core behavior

Standard queues provide high throughput and at-least-once delivery with best-effort ordering. FIFO queues provide ordering within message groups and deduplication features with throughput constraints. A received message remains in the queue but becomes invisible for the visibility timeout. Consumers must delete only after durable success. DLQs isolate messages that repeatedly fail; redrive policy and replay process must be intentional.

## 4. Security and identity

Use queue resource policies and IAM permissions scoped to SendMessage, ReceiveMessage, DeleteMessage and required attributes. Encrypt with SQS-managed or KMS keys according to requirements. For SNS-to-SQS, authorize the topic principal in the queue policy and constrain by source ARN/account.

Apply least privilege to humans, automation and workload identities separately. Prefer temporary credentials and resource-scoped permissions. Treat resource policies, identity policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and protect sensitive outputs.

## 5. Reliability, scaling and recovery

Design for the documented delivery, consistency, retry and failover semantics rather than assuming exactly-once behavior or instantaneous recovery. Set explicit RTO/RPO where data is involved. Use bounded retries with backoff, idempotency for side effects, capacity headroom and tested rollback/restore procedures. Review service quotas before launch and load-test realistic traffic patterns.

## 6. Observability and troubleshooting

Monitor ApproximateNumberOfMessagesVisible, NotVisible, Delayed and ApproximateAgeOfOldestMessage. Set visibility timeout above realistic processing time and extend it for long jobs where needed. Set retention and DLQ maxReceiveCount deliberately. Consumers need bounded concurrency, backoff and idempotency.

## 7. Common failure modes

Visibility timeout too short causes concurrent duplicate processing; too long delays retries; poison messages cycle; consumer deletes before side effect commits; FIFO message group blocks later messages; queue age grows due to downstream bottleneck.

For an incident, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Requests, payload size/chunking, FIFO features, KMS requests and data transfer. Long polling reduces empty receives. Batch APIs can reduce request count but require per-message failure handling.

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

- [AWS documentation — Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
