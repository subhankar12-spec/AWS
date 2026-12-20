# AWS Secrets Manager — Interview Questions and Answers

1. What problem does Secrets Manager solve? — Centralized secret storage, access control, versioning and rotation.
2. Secret vs parameter? — Secrets Manager is purpose-built for secrets and rotation; Parameter Store serves broader configuration/parameter use cases with different pricing/features.
3. What is AWSCURRENT? — Staging label identifying the current secret version.
4. What is AWSPREVIOUS? — Label for the prior version, useful during rotation/recovery workflows.
5. How does rotation work? — A rotation workflow creates, applies, tests and promotes a new credential version.
6. Why cache secrets? — Reduce API calls and latency while using bounded refresh and safe stale-value handling.
7. What permission retrieves a secret? — secretsmanager:GetSecretValue plus KMS decrypt permission when customer-managed key requires it.
8. Does secret policy replace IAM? — No; identity, resource and KMS policies all participate in authorization.
9. How secure secret values in logs? — Never print them; redact request payloads and exceptions.
10. What is cross-account secret access? — Resource policy, caller IAM and KMS key policy must all allow the intended access.
11. Why use VPC endpoints? — Private service access without general internet egress for supported paths.
12. What breaks rotation? — Network, Lambda execution role, DB permissions, secret schema or application connection assumptions.
13. How handle DB connection pools? — Refresh credentials and recycle connections safely during rotation.
14. Can rotation be instant for all consumers? — No; consumers may cache credentials and need refresh coordination.
15. What is a rotation Lambda? — Function orchestrating credential change for supported/custom targets.
16. How detect access anomalies? — CloudTrail, alarms and security monitoring for secret retrieval and policy changes.
17. How avoid secret in Terraform state? — Do not pass secret material as managed plaintext; create secret container and inject value via controlled secure workflow.
18. What is KMS envelope encryption? — Data is encrypted with a data key, which is protected by a KMS key.
19. What is a resource policy? — Policy attached to secret controlling principals that may access it.
20. How scope access? — Specific secret ARN, required actions and conditions; avoid wildcard secrets access.
21. What if KMS key is disabled? — Decryption fails even if GetSecretValue IAM permission exists.
22. What is replica secret? — A replicated secret copy in another Region with lifecycle/rotation considerations.
23. How test rotation? — Test in non-production, verify new login, old credential invalidation and app reconnection.
24. What is the cost model? — Per-secret storage and API calls, plus KMS/Lambda/networking costs.
25. When is Parameter Store enough? — For configuration and simpler secret needs where advanced rotation/lifecycle features are not required.

## Senior-level discussion

Explain the request flow, identity, network path, encryption, availability model, quotas, failure semantics, observability and cost. Defend at least one alternative design and describe how you would validate it in a sandbox.
