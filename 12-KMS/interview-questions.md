# AWS KMS — Interview Questions and Answers

1. **What is KMS?** Managed cryptographic key service for creating, controlling and using keys.
2. **KMS versus Secrets Manager?** KMS performs key operations and governance; Secrets Manager stores/manages secret values and rotation workflows.
3. **What is envelope encryption?** Encrypt bulk data with a data key and protect that key using a KMS key.
4. **What does GenerateDataKey return?** Plaintext data key and encrypted data key; protect plaintext and store ciphertext.
5. **Key policy versus IAM policy?** Key policy is central to key access; IAM policies can authorize use when key policy enables that model.
6. **Why can IAM Allow still fail for KMS?** Key policy, grant, encryption context, key state or other guardrail may deny.
7. **What is a KMS grant?** Delegation of specified key operations to a grantee with optional constraints.
8. **What is encryption context?** Non-secret authenticated additional data bound to symmetric ciphertext and usable in policy conditions.
9. **Can encryption context contain passwords?** No; it may be visible in logs/audit and is not secret.
10. **What is key rotation?** Changing backing key material while retaining logical key identity where supported.
11. **Does rotation change key ARN?** No, automatic rotation retains logical key identity.
12. **Can every key type rotate automatically?** No; support differs by key type/origin/custom key store. Verify current service support.
13. **What happens when key is disabled?** Cryptographic operations requiring it fail.
14. **What happens when key is deleted?** Ciphertext protected only by that key may become unrecoverable.
15. **What is an alias?** Friendly mutable name pointing to a KMS key; not the cryptographic key itself.
16. **What is a multi-Region key?** Related keys across Regions for supported use cases; does not automatically provide app failover.
17. **How does S3 SSE-KMS work?** S3 integrates with KMS for data-key operations; caller/service needs correct key policy/grant and IAM permissions.
18. **Why does S3 upload fail with SSE-KMS?** Missing GenerateDataKey, key policy, ViaService condition or encryption context.
19. **Why does S3 download fail?** Missing Decrypt, key state/Region or context mismatch.
20. **What is kms:ViaService?** Condition key restricting key use through a specified AWS service path.
21. **What is a key administrator?** Principal allowed to manage key policy/lifecycle, ideally separate from application cryptographic users.
22. **What is a key user?** Principal allowed to perform required cryptographic operations.
23. **How do you grant cross-account use?** Owning key policy permits external account principal and caller-side IAM policy permits specific operations.
24. **How do you audit KMS?** CloudTrail events for cryptographic operations and key/grant/policy changes.
25. **How to debug AccessDenied?** Confirm caller/key/Region/state, operation, key policy, IAM, grant, context, ViaService and SCP/boundary.
26. **What is ReEncrypt?** KMS operation to re-encrypt ciphertext under another key without exposing plaintext to caller.
27. **What is a custom key store?** KMS integration with supported external/HSM-backed key material architecture; operational trade-offs differ.
28. **Why use S3 Bucket Keys?** Reduce KMS request volume for supported SSE-KMS workloads and potentially lower request costs.
29. **How do you protect against accidental key deletion?** Restrict scheduling permissions, alarms, change control and dependency inventory; deletion waiting period is not a backup.
30. **Design key governance.** Separate admins/users, purpose-specific keys, key policy standards, rotation, audit, grants review, cross-account controls and recovery testing.