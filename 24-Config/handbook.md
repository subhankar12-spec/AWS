# Config — Engineering Handbook

## 1. Purpose and operating model
Config records supported resource changes and evaluates rules. A finding is detective evidence, not a preventive control. Use IAM/SCP/deployment policy for prevention and Config for detection/remediation.

## 2. Core engineering topics
1. Recorder/delivery channel/config items
2. managed/custom rules
3. conformance packs
4. aggregators/delegated admin
5. remediation automation
6. S3/SNS/KMS permissions
7. resource coverage/exclusions
8. Config vs CloudTrail/Security Hub/SCP
9. cost.

## 3. Production reference design
- **Identity:** dedicated workload/service roles, short-lived credentials and least privilege. Separate deployer from runtime permissions.
- **Network:** explicit ingress/egress; private connectivity and VPC endpoints where supported. Document DNS, routes, security groups and dependencies.
- **Data/encryption:** classify data, define key ownership, retention/deletion and recovery; test encrypted-resource access.
- **Availability:** identify failure domains, quotas, retry behavior, timeouts, back-pressure and dependency limits. State RTO/RPO where relevant.
- **Observability:** service metrics, structured logs, audit events and actionable alarms. Alert on customer impact and saturation.
- **Change management:** IaC, peer review, staged rollout, immutable artifacts and tested rollback.

## 4. Security and access review
Review identity policies, resource policies, trust policies, KMS key policies, network controls and service-linked roles separately. Confirm who can create, read, mutate, delete and administer resources. Use CloudTrail for API attribution. Keep secrets out of source, build output, user data and command history.

## 5. Infrastructure as Code
Model resource and dependencies in Terraform: identity, network, configuration, encryption, logging, alarms and lifecycle. Pin provider versions, use remote state with locking, separate environments/accounts, review plans and protect destructive changes. Avoid embedding credentials in state. Import deliberately and detect drift.

## 6. CLI and console workflow
1. Confirm account/identity with `aws sts get-caller-identity`.
2. Describe/list target and dependencies; save a read-only baseline.
3. Apply a narrow change through reviewed IaC or approved CLI.
4. Re-read resource and inspect events, metrics and logs.
5. Validate from consumer path, not only control-plane status.
6. Record rollback and cleanup before billable labs.

Console is useful for discovery and incident inspection. Production changes should be reproducible and reviewed.

## 7. Monitoring and troubleshooting
Establish impact: users, regions, accounts, operations and time window. Correlate deployments/change timestamps with events. Check quotas, throttling, latency, errors, dependency health and policy changes. Separate control-plane success from data-plane success.

### Diagnostic sequence
Confirm account/region/resource/caller; inspect service events and changes; verify IAM/resource/KMS policies and network path; inspect metrics/logs/request IDs/dependency saturation; reproduce with least privilege; mitigate safely and add regression checks.

### Service-specific failure mode
Resource is absent from Config: verify recorder status, resource-type coverage, region, aggregator authorization, delivery channel/S3 permissions, org deployment and exclusions. No finding is not proof of compliance.

## 8. Cost and capacity
Estimate steady/peak requests, storage, transfer, logging, replication, backup and idle charges. Model burst behavior and quota headroom. Budgets are notifications, not spending caps. Include cleanup and retention in every lab.

## 9. Production vs lab
**Production:** multi-account separation, least privilege, encryption, monitored quotas, tested recovery, IaC, change control and operational ownership.

**Lab-only shortcuts:** wildcard permissions, public endpoints, plaintext values, single-AZ designs, disabled logging, unbounded retention or manual resources. Never promote unchanged.

## 10. Design review checklist
Which workload requirement drives the design? What are failure domains/dependency limits? Who owns security boundary and keys? How are changes deployed/observed/rolled back? How is recovery proven? What are cost drivers and retention? Which assumptions need quota/documentation validation?

## Official references
- [AWS documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
