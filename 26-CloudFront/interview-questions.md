# CloudFront — Interview Questions and Answers

1. What problem does it solve? Contrast it with the closest alternative.
2. Control plane vs data plane? Explain why control-plane success does not prove application success.
3. How do you design high availability? Identify failure domains, failover semantics, health signals and retries.
4. How do you secure it? Workload identity, least privilege, resource policies, encryption, network exposure and audit.
5. How do you monitor it? Golden signals, saturation, service events, logs, alarms and customer SLOs.
6. How do you troubleshoot AccessDenied? Caller identity, identity/resource policies, SCP/boundary/session policy, KMS and explicit denies.
7. How do you manage changes? Terraform plan, review, staged rollout, alarms, rollback and drift detection.
8. What drives cost? Requests, compute, storage, transfer, logs, replicas and idle resources.
9. How do retries affect correctness? Delivery semantics, idempotency, backoff/jitter, timeouts and poison handling.
10. Which quotas matter? Account/region quotas, burst limits and throughput ceilings.
11. How would EKS integrate? Workload identity, private paths, scoped policies and secret retrieval.
12. What belongs in Terraform? Resource, IAM, encryption, network, logging, alarms and lifecycle.
13. How do you handle regional outage? Failover/restore, dependency validation, consistency and RTO/RPO.
14. How prevent drift? IaC, guardrails, drift detection, Config/audit and reviewed remediation.
15. Describe an incident: impact → evidence → hypothesis → safe mitigation → validation → root cause → prevention.

## Service-specific questions
16. Explain Distributions/origins/behaviors: mechanism, operational consequence, failure mode and validation.

17. Explain cache vs origin request policies: mechanism, operational consequence, failure mode and validation.

18. Explain TTL/invalidation/versioned assets: mechanism, operational consequence, failure mode and validation.

19. Explain S3 OAC/custom origins/ALB: mechanism, operational consequence, failure mode and validation.

20. Explain TLS/ACM: mechanism, operational consequence, failure mode and validation.

21. Explain signed URLs/cookies: mechanism, operational consequence, failure mode and validation.

22. Explain geo restrictions: mechanism, operational consequence, failure mode and validation.

23. Explain WAF/origin protection: mechanism, operational consequence, failure mode and validation.

24. Explain logs/hit ratio/cost.: mechanism, operational consequence, failure mode and validation.

## Senior-level prompts
- Design secure, observable, multi-account usage with Tier 1 foundations.
- Explain how retries, caching or asynchronous behavior can amplify incidents.
- Identify a lab shortcut unsafe in production.
- Prove the design meets SLO, recovery objective and cost envelope.
