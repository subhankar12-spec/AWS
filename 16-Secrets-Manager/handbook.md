# Secrets Manager — Engineering Handbook

## 1. Purpose and operating model
Secrets Manager encrypts secret values and controls access with IAM/resource policies and KMS. Applications retrieve secrets at runtime using workload identity and cache safely; never bake secrets into source, images or user data.

## 2. Core engineering topics
1. Secret vs config data
2. IAM/resource/KMS policies
3. cross-account access
4. rotation Lambda and staging labels
5. AWSCURRENT/AWSPREVIOUS/AWSPENDING
6. SDK caching/retries
7. EKS/ECS/Lambda/EC2 integration
8. CloudTrail
9. replication/recovery/deletion windows
10. cost.

## 3. Production reference design
- **Identity:** dedicated workload/service roles, short-lived credentials and least-privilege actions. Separate deployer permissions from runtime permissions.
- **Network:** explicit ingress/egress; private connectivity and VPC endpoints where supported. Document DNS, routes, security groups and dependencies.
- **Data and encryption:** classify data, define key ownership, retention/deletion and recovery; test access to encrypted resources.
- **Availability:** identify failure domains, quotas, retry behavior, timeouts, back-pressure and dependency limits. State RTO/RPO where relevant.
- **Observability:** service metrics, structured logs, audit events and actionable alarms. Alert on customer impact and saturation.
- **Change management:** IaC, peer review, staged rollout, immutable artifacts and tested rollback.

## 4. Security and access review
Review identity policies, resource policies, trust policies, KMS key policies, network controls and service-linked roles as distinct layers. Confirm who can create, read, mutate, delete and administer resources. Use CloudTrail for API attribution. Keep secrets out of source, build output, user data and command history.

## 5. Infrastructure as Code
Model the service and dependencies in Terraform: identity, network attachment, configuration, encryption, logging, alarms and lifecycle. Pin provider versions, use remote state with locking, separate environments/accounts, review plans and protect destructive changes. Avoid embedding credentials in variables or state. Import existing resources deliberately and detect drift.

## 6. CLI and console workflow
1. Confirm account and identity with `aws sts get-caller-identity`.
2. Describe/list the target and dependencies; save a read-only baseline.
3. Apply a narrow change through reviewed IaC or an approved CLI command.
4. Re-read the resource and inspect service events, metrics and logs.
5. Validate from the consumer path, not only control-plane status.
6. Record rollback and cleanup before creating billable lab resources.

Console is useful for discovery and incident inspection. Production changes should be reproducible and reviewed.

## 7. Monitoring and troubleshooting
Establish impact: users, regions, accounts, operations and time window. Correlate deployment/change timestamps with service events. Check quotas, throttling, latency, error rates, dependency health and policy changes. Separate control-plane success from data-plane success.

### Diagnostic sequence
1. Confirm account, region, resource identifier and caller identity.
2. Check service health/events and recent changes.
3. Verify IAM/resource/KMS policy evaluation and network path.
4. Inspect metrics, logs, request IDs and dependency saturation.
5. Reproduce with a least-privilege test identity or isolated request.
6. Mitigate safely, then add a regression check.

### Service-specific failure mode
Authentication fails after rotation. Check version stages, rotation Lambda logs, actual database credentials, application cache TTL, IAM/KMS permissions and overlapping-credential support. Treat rotation as a coordinated state transition.

## 8. Cost and capacity
Estimate steady-state and peak usage, request volume, storage, transfer, logging, replication, backup and idle-resource charges. Model burst behavior and quota headroom. Budgets are notifications, not hard spending caps. Include cleanup and retention decisions in every lab.

## 9. Production vs lab
**Production:** multi-account separation, least privilege, encryption, monitored quotas, tested recovery, IaC, change control, operational ownership and documented objectives.

**Lab-only shortcuts:** broad wildcard permissions, public endpoints, plaintext test values, single-AZ designs, disabled logging, unbounded retention or manual resources. Never promote these unchanged.

## 10. Design review checklist
- Which access pattern/workload requirement drives the design?
- What are the failure domains and dependency limits?
- Who owns the security boundary and encryption keys?
- How are changes deployed, observed and rolled back?
- How is recovery proven rather than assumed?
- What are the cost drivers and retention policy?
- Which assumptions require quota/documentation validation?

## Official references
- [AWS documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
