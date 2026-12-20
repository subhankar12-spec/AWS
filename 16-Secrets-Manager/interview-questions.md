# Secrets Manager — Interview Questions and Answers

Use these prompts to show operational judgement. State assumptions, explain trade-offs and describe validation.

1. **What problem does the service solve?**
   Explain its responsibility and where it fits. Contrast it with the closest alternative.

2. **Describe control plane vs data plane.**
   Separate configuration APIs from the workload/request path. Control-plane success does not guarantee application success.

3. **How would you design for high availability?**
   Identify failure domains, replication/failover, health signals, client retries and remaining single points of failure.

4. **How do you secure it?**
   Cover workload identity, least privilege, resource policies, encryption/key policy, network exposure, audit and secret handling.

5. **How do you monitor it?**
   Name golden signals, saturation/throttling, service events, logs, alarms and customer-facing SLOs.

6. **How do you troubleshoot AccessDenied?**
   Check caller identity, identity/resource policies, SCP/boundary/session policy, KMS policy and explicit denies; correlate CloudTrail.

7. **How do you manage changes safely?**
   Terraform plan, peer review, staged rollout, immutable inputs, alarms, rollback and drift detection.

8. **What are the main cost drivers?**
   Estimate request/throughput, compute, storage, transfer, logs, replicas and idle resources; add budgets and cleanup.

9. **How do retries affect correctness?**
   Explain delivery semantics, idempotency keys, bounded exponential backoff with jitter, timeouts and poison handling.

10. **What quotas matter?**
   Identify account/region/service quotas, burst limits, concurrency/throughput ceilings and quota monitoring.

11. **How would you integrate with EKS?**
   Use workload identity, private network paths, scoped policies, SDK configuration, secret retrieval and observable failure handling.

12. **What belongs in Terraform?**
   Resource, IAM, encryption, network, logging, alarms and lifecycle; protect state and avoid plaintext secret material.

13. **How would you handle regional outage?**
   Use documented failover/restore, validate dependencies and consistency, communicate RTO/RPO and test failback.

14. **How do you prevent drift?**
   IaC ownership, policy guardrails, drift detection, Config/audit events and reviewed remediation.

15. **Describe a production incident.**
   Impact → evidence → hypothesis → safe mitigation → validation → root cause → prevention.

## Service-specific questions
16. **Explain Secret vs config data.** Define the mechanism, operational consequence, common failure and validation method.

17. **Explain IAM/resource/KMS policies.** Define the mechanism, operational consequence, common failure and validation method.

18. **Explain cross-account access.** Define the mechanism, operational consequence, common failure and validation method.

19. **Explain rotation Lambda and staging labels.** Define the mechanism, operational consequence, common failure and validation method.

20. **Explain AWSCURRENT/AWSPREVIOUS/AWSPENDING.** Define the mechanism, operational consequence, common failure and validation method.

21. **Explain SDK caching/retries.** Define the mechanism, operational consequence, common failure and validation method.

22. **Explain EKS/ECS/Lambda/EC2 integration.** Define the mechanism, operational consequence, common failure and validation method.

23. **Explain CloudTrail.** Define the mechanism, operational consequence, common failure and validation method.

24. **Explain replication/recovery/deletion windows.** Define the mechanism, operational consequence, common failure and validation method.

25. **Explain cost..** Define the mechanism, operational consequence, common failure and validation method.

## Senior-level prompts
- Design a secure, observable, multi-account architecture using this service and Tier 1 foundations.
- Explain how retries, caching or asynchronous behavior could amplify an incident.
- Identify a lab shortcut that would be unsafe in production.
- Prove the design meets its SLO, recovery objective and cost envelope.
