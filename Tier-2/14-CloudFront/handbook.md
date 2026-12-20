# Amazon CloudFront — Production Engineering Handbook

## Purpose and mental model

Global CDN and edge security/performance layer. Understand which control-plane work AWS manages and which application, identity, configuration, data and recovery responsibilities remain with you.

## Request and data flow

`Viewer DNS/TLS → edge location → cache lookup → cache hit or origin request → origin response → cached delivery`

Trace caller identity, network/API path, resource policy, encryption dependency, service response and downstream side effect. A successful configuration change does not prove data-plane health.

## Core architecture and behavior

A distribution maps behaviors to origins. Cache policies define cache keys/TTLs; origin request policies define forwarded values. Incorrect cache keys can leak personalized content. OAC secures private S3 origins. Origin failover, signed URLs/cookies and edge functions support specialized patterns.

## Security and identity

Use ACM certificate in us-east-1 for CloudFront viewer TLS, modern TLS policy, WAF as appropriate, OAC for private S3 and origin access restrictions. Forward only required headers/cookies/query strings. Protect distribution changes and logging destinations.

Keep human, automation and workload identities separate. Evaluate identity policies, resource policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and redact sensitive payloads.

## Reliability, scaling and recovery

Design for documented delivery, consistency, retry and failover semantics. Do not assume exactly-once processing or instantaneous recovery. Use bounded retries/backoff, idempotency for side effects, capacity headroom and tested rollback/replay. Check quotas before launch and load-test realistic traffic.

## Operations and troubleshooting

Inspect cache hit ratio, origin latency, 4xx/5xx, bytes, requests and logs. Debug DNS, TLS/SNI, behavior precedence, cache key, origin request, permissions, origin health and invalidation. Invalidations do not repair wrong cache policy.

## Common failure modes

S3 OAC/bucket policy causes 403; origin connectivity/TLS causes 502/504; stale content from TTL/cache key; behavior precedence; certificate/alternate domain mismatch; cache poisoning.

During incidents, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## Cost and capacity

Requests by edge location, transfer, invalidations beyond allowance, logs, WAF and edge compute. Caching reduces origin load but must preserve correctness/privacy.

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
- [AWS documentation — Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
