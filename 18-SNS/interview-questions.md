# SNS — Interview Questions and Answers

1. **What problem does it solve?** Explain its responsibility and contrast it with the closest alternative.
2. **Control plane vs data plane?** Separate configuration APIs from workload/request behavior; control-plane success does not prove application success.
3. **How do you design high availability?** Identify failure domains, failover semantics, health signals, retries and residual single points of failure.
4. **How do you secure it?** Workload identity, least privilege, resource policies, encryption/key policy, network exposure and audit.
5. **How do you monitor it?** Golden signals, saturation/throttling, service events, logs, alarms and customer SLOs.
6. **How do you troubleshoot AccessDenied?** Caller identity, identity/resource policies, SCP/boundary/session policy, KMS policy and explicit denies; correlate CloudTrail.
7. **How do you manage changes?** Terraform plan, peer review, staged rollout, immutable inputs, alarms, rollback and drift detection.
8. **What drives cost?** Requests/throughput, compute, storage, transfer, logs, replicas and idle resources.
9. **How do retries affect correctness?** Delivery semantics, idempotency, bounded exponential backoff with jitter, timeouts and poison handling.
10. **Which quotas matter?** Account/region quotas, burst limits and throughput/concurrency ceilings.
11. **How would EKS consume it?** Workload identity, private paths, scoped policies, SDK configuration and secret retrieval.
12. **What belongs in Terraform?** Resource, IAM, encryption, network, logging, alarms and lifecycle; protect state and avoid plaintext secrets.
13. **How do you handle regional outage?** Documented failover/restore, dependency validation, consistency, RTO/RPO and tested failback.
14. **How prevent drift?** IaC ownership, guardrails, drift detection, Config/audit events and reviewed remediation.
15. **Describe a production incident.** Impact → evidence → hypothesis → safe mitigation → validation → root cause → prevention.

## Service-specific questions
16. **Explain Standard/FIFO topics.** Define the mechanism, operational consequence, common failure and validation method.

17. **Explain SQS/Lambda/HTTPS/email endpoints.** Define the mechanism, operational consequence, common failure and validation method.

18. **Explain filter policies.** Define the mechanism, operational consequence, common failure and validation method.

19. **Explain raw delivery.** Define the mechanism, operational consequence, common failure and validation method.

20. **Explain topic/subscription policies.** Define the mechanism, operational consequence, common failure and validation method.

21. **Explain cross-account publish.** Define the mechanism, operational consequence, common failure and validation method.

22. **Explain retries and DLQs.** Define the mechanism, operational consequence, common failure and validation method.

23. **Explain SNS-to-SQS permissions.** Define the mechanism, operational consequence, common failure and validation method.

24. **Explain message attributes/limits.** Define the mechanism, operational consequence, common failure and validation method.

25. **Explain delivery metrics and cost..** Define the mechanism, operational consequence, common failure and validation method.

## Senior-level prompts
- Design secure, observable, multi-account usage alongside Tier 1 foundations.
- Explain how retries, caching or asynchronous behavior can amplify an incident.
- Identify a lab shortcut that would be unsafe in production.
- Prove the design meets its SLO, recovery objective and cost envelope.
