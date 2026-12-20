# Amazon Route 53 — Production Engineering Handbook

## 1. Purpose and mental model

authoritative DNS, domain registration and health-aware routing. The service boundary is important: understand which control-plane operations AWS manages and which data, identity, configuration and recovery responsibilities remain with the workload owner.

## 2. Request and data flow

`client resolver → recursive resolver cache → authoritative hosted zone → selected record target → application endpoint`

Trace a real request end to end. Identify the caller identity, DNS/network path, service API or protocol, resource policy, encryption dependency and downstream response. A successful control-plane configuration does not prove the data plane is healthy.

## 3. Architecture and core behavior

Public hosted zones answer internet DNS; private hosted zones answer within associated VPCs through Route 53 Resolver. Alias records integrate with supported AWS resources and can work at the zone apex. Routing policies include simple, weighted, latency-based, failover, geolocation, geoproximity and multivalue answer. Health checks evaluate configured endpoints or CloudWatch alarms; DNS failover is not instantaneous because resolver and client caches honor TTLs.

## 4. Security and identity

Use IAM least privilege for record changes, separate registrar and DNS administration, protect hosted-zone changes with change review, and use DNSSEC signing/validation where supported and required. Private hosted zones require correct VPC associations and resolver rules. Avoid exposing internal names in public zones.

Apply least privilege to humans, automation and workload identities separately. Prefer temporary credentials and resource-scoped permissions. Treat resource policies, identity policies, KMS key policies, organization guardrails and network controls as distinct layers. Log administrative changes and protect sensitive outputs.

## 5. Reliability, scaling and recovery

Design for the documented delivery, consistency, retry and failover semantics rather than assuming exactly-once behavior or instantaneous recovery. Set explicit RTO/RPO where data is involved. Use bounded retries with backoff, idempotency for side effects, capacity headroom and tested rollback/restore procedures. Review service quotas before launch and load-test realistic traffic patterns.

## 6. Observability and troubleshooting

Investigate from authoritative record outward: hosted zone, record type/value/alias, routing policy, health-check state, TTL, delegation/NS records, resolver cache and client DNS. Use dig/nslookup from multiple networks. CloudTrail records Route 53 API changes; query logging can aid private DNS investigations.

## 7. Common failure modes

Wrong delegation or stale registrar NS records; record exists in private zone but client uses public resolver; failover health check monitors the wrong path; TTL causes stale answers; weighted routing percentages are mistaken for per-request guarantees.

For an incident, establish impact, timestamp, recent change, principal, resource and request ID. Correlate CloudTrail with service metrics, logs, events and application telemetry. Avoid broad permissions or disabling controls as a first response.

## 8. Cost and capacity

Hosted zones, queries, health checks, domain registration and optional query logging. Query volume and health-check design affect cost. DNS health checks do not replace application monitoring or load-balancer health checks.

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

- [AWS documentation — Amazon Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
