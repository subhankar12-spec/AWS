# AWS Key Management Service — Cryptographic Key Engineering Handbook

> Standalone guide to KMS key architecture, authorization, envelope encryption, service integrations and key lifecycle operations.



---

# Consolidated source 1

# AWS Key Management Service — Production Engineering Handbook

## 1. Purpose and mental model

AWS Key Management Service (KMS) creates and controls cryptographic keys used to protect data across AWS services and applications. KMS is a key management and cryptographic operations service, not a general-purpose secret database. Secrets Manager and Parameter Store store secret/configuration values; KMS provides cryptographic key operations and key governance.

A key design has four dimensions:
1. Key material and cryptographic usage.
2. Authorization (key policy, IAM policy, grants).
3. Lifecycle (creation, rotation, disablement, deletion).
4. Context and audit (encryption context, CloudTrail, ownership).

## 2. Key types and concepts

KMS keys are logical resources with key material managed according to key type/origin and service features. Symmetric encryption keys are common for AWS service encryption. Asymmetric keys support public/private cryptographic operations; HMAC keys support MAC operations. Multi-Region keys support related key material across Regions for selected use cases but do not remove the need to design regional availability and policy.

A key ARN identifies key and Region/account. Alias is a friendly pointer and can be changed; it is not the cryptographic identity. Key ID and ARN are stable identifiers for policy and audit.

## 3. Envelope encryption

Many AWS services use envelope encryption:
1. KMS generates or decrypts a data key.
2. Application encrypts bulk data locally using data key.
3. Encrypted data key is stored alongside ciphertext.
4. To decrypt, application asks KMS to decrypt data key, then decrypts payload locally.

This avoids sending large payloads to KMS. Understand GenerateDataKey, Decrypt, Encrypt and ReEncrypt use cases. Do not store plaintext data keys in logs or persistent unprotected storage.

## 4. Authorization model

KMS authorization is distinct and often more nuanced than a normal IAM policy. Key policy is central. It may directly allow principals or enable IAM policies in the account to authorize key use. Grants can delegate specific cryptographic operations to principals/services. IAM policy alone may not be sufficient if key policy does not permit the path.

Evaluate:
- Key policy.
- IAM identity policy.
- Grants.
- SCP/permissions boundary/session policy.
- Encryption context conditions.
- ViaService conditions and service integration.
- Cross-account key policy and caller IAM policy.
- Key state and Region.

Separate key administrators from key users. Administrators manage key policy/lifecycle; application roles perform only required cryptographic operations. Avoid broad kms:*.

## 5. Encryption context

Encryption context is non-secret additional authenticated data supplied for symmetric cryptographic operations. It is cryptographically bound to ciphertext and must match for decrypt. It can also be used in policy conditions to constrain use to expected context values. Never place sensitive secrets in encryption context because it can appear in audit records.

## 6. Grants

Grants delegate specific permissions on a KMS key and are often used by AWS services for integrated workflows. Grants have grantee, operations, constraints and optional retiring principal. Understand grant creation/revocation and grant tokens. Do not delete grants without understanding dependent service behavior.

## 7. Rotation and lifecycle

Automatic rotation changes backing key material according to supported key type/configuration; it does not change the logical key ARN. Imported key material, custom key stores and asymmetric/HMAC keys have different rotation support. Verify current support and rotation behavior.

Disabling a key makes cryptographic operations fail. Scheduling deletion enters a waiting period and can be cancelled before deletion. Key deletion can make encrypted data unrecoverable. Use change control, dependency inventory, alarms and recovery review before disabling/deleting keys.

Aliases can be repointed, but changing an alias does not re-encrypt existing ciphertext or change which key encrypted it.

## 8. AWS service integration

Services such as EBS, S3, RDS, ECR, CloudWatch Logs and Secrets Manager integrate with KMS. The service may call KMS on behalf of the principal, requiring key policy conditions such as `kms:ViaService`, encryption context and service-specific grants.

For S3 SSE-KMS:
- Upload commonly needs GenerateDataKey.
- Download commonly needs Decrypt.
- Multipart/copy workflows may need additional operations.
- Bucket key can reduce KMS request volume for supported S3 patterns.
- Cross-account access requires compatible key and bucket/identity policies.

For EBS, KMS permissions are involved in volume/snapshot encryption and service workflows. Ensure the key remains enabled and accessible to required service principals/roles.

## 9. Cross-account and multi-Region

Cross-account use requires key policy in owning account and caller-side IAM permission in consuming account, with service-specific constraints. Avoid wildcard principals and broad operations. Multi-Region keys can support selected cross-Region cryptographic workflows but do not imply automatic application failover or eliminate replication design.

## 10. Audit and monitoring

CloudTrail records KMS API activity. Monitor key policy/grant changes, disablement, deletion scheduling, unusual decrypt volume and unexpected principals. Protect audit logs. CloudWatch metrics/alarms can support usage and operational monitoring where available.

## 11. Troubleshooting

1. Confirm caller identity and account.
2. Confirm exact key ARN, Region and key state.
3. Identify operation (Encrypt, Decrypt, GenerateDataKey, ReEncrypt, Sign, Verify).
4. Inspect key policy and IAM policy.
5. Inspect grants and constraints.
6. Check encryption context exactly.
7. Check ViaService/service integration conditions.
8. Check SCP/boundary/session policies.
9. Inspect CloudTrail KMS event and error context.
10. Test a minimal change in non-production.

Common errors include disabled/pending-deletion key, wrong Region, invalid ciphertext/context, missing grant or policy, and service principal mismatch.

## 12. Security and cost

Use least privilege, separate admin/user roles, protect key policies, enable rotation where supported/required, monitor usage and restrict deletion. KMS has key storage and request pricing depending on key type/features/Region; service integrations and high request rates can affect cost. Evaluate S3 Bucket Keys and caching/envelope encryption where supported without weakening security.

## 13. Production checklist

- Key ownership and purpose documented.
- Key policy reviewed and least privilege.
- Admin and usage roles separated.
- Grants inventoried and constrained.
- Encryption context used appropriately and contains no secrets.
- Rotation support/requirements verified.
- Deletion protected by change control and alarms.
- Cross-account/service integration tested.
- CloudTrail monitoring and audit retention enabled.
- Recovery dependencies and key availability tested.

## Official references
- [KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)
- [Envelope encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping)
- [Key rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [Encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/encrypt_context.html)


---

# Consolidated source 2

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


---

# Consolidated source 3

# KMS — Production Scenarios and Hands-on Labs

## Scenarios
1. **S3 SSE-KMS GetObject denied:** Confirm caller, key ARN/Region, kms:Decrypt, key policy, grant, encryption context and S3 service conditions.
2. **Service cannot create encrypted volume:** Check key state, key policy, grants, service-linked role and caller permissions.
3. **Key scheduled for deletion:** Identify owner/dependencies, cancel deletion during waiting period if authorized, preserve evidence and assess affected ciphertext.
4. **Cross-account decrypt fails:** Check owning key policy and consuming account IAM policy, plus service-specific conditions.
5. **Automatic rotation not available:** Verify key type, origin, custom key store and current rotation support; design manual rotation/re-encryption if needed.
6. **Grant removal breaks AWS service:** Restore only after verifying dependency; document grant owner and service lifecycle.
7. **KMS request costs spike:** Identify high-volume clients, data-key caching/envelope pattern and S3 Bucket Keys suitability; do not weaken authorization.

## Labs
KMS key storage and API requests can incur charges. Do not create keys casually in a persistent account. Use an authorized sandbox, inspect pricing, schedule deletion only for lab-owned keys and never use real data.

### Lab A — Inspect keys and aliases
```bash
aws kms list-keys
aws kms list-aliases
aws kms describe-key --key-id "$KEY_ID"
aws kms get-key-policy --key-id "$KEY_ID" --policy-name default
aws kms list-grants --key-id "$KEY_ID"
```

### Lab B — Authorization design
Draw key admin versus key user roles. Create a policy review matrix for Encrypt, Decrypt, GenerateDataKey and DescribeKey. Identify key policy, IAM policy and grant roles.

### Lab C — Encryption context
Use a disposable test key and non-sensitive test plaintext to understand that decrypt must use matching encryption context. Never publish ciphertext/key material or secrets in notes.

### Lab D — Service integration
Review S3 SSE-KMS or EBS encryption integration. Identify service principal, ViaService condition, encryption context and KMS actions. No need to create billable resources to complete design.

Completion: explain envelope encryption, key policy, grants, context, rotation and safe deletion.



---

# Deep engineering extension

## Envelope encryption mental model

AWS KMS protects cryptographic keys and performs or authorizes cryptographic operations. For many services and applications, envelope encryption is used:
1. KMS generates or decrypts a data key under a KMS key.
2. The application/service uses the plaintext data key for local data encryption/decryption.
3. The encrypted data key is stored with the ciphertext.
4. Plaintext data key is removed from memory as soon as practical.
5. On decrypt, the encrypted data key is sent to KMS and the returned plaintext key is used to decrypt data.

This avoids sending large datasets through KMS and supports scalable encryption. Protect the encrypted data key and associated encryption context as part of the data format.

## Key policy, IAM policy and grants

A KMS key policy is the primary authorization policy for a KMS key. It can directly authorize principals or enable IAM policies in the account to authorize key use. Grants provide delegated, often service-integrated permissions. IAM permissions alone do not guarantee KMS access if the key policy does not enable the required authorization path.

Separate key administration from key usage. Administrators should manage lifecycle/policy, while application roles receive only cryptographic operations needed by the workload. Avoid broad `kms:*` grants to application roles.

## Key types and lifecycle

Understand AWS owned keys, AWS managed keys and customer managed keys. Customer managed keys provide more control over policy, rotation settings, aliases, grants and lifecycle, but require operational ownership and can introduce cost/availability dependencies.

Key rotation creates new backing key material while the logical KMS key ARN remains stable for supported symmetric key types. Rotation does not re-encrypt all existing ciphertext immediately; KMS retains prior backing material to decrypt older ciphertext. Confirm rotation support and behavior for each key type and imported material.

Disabling, scheduling deletion or losing access to a key can make dependent data unavailable. Deletion has a waiting period, but recovery options are limited; use change control and alarms for key lifecycle actions.

## Encryption context

Encryption context is non-secret additional authenticated data for supported symmetric encryption operations. It is cryptographically bound to ciphertext and must match during decrypt. Use stable, non-sensitive context attributes such as application and environment identifiers. Do not put secrets or personal data into context because it may appear in audit logs.

## Multi-Region keys and cross-account use

Multi-Region keys support related key material and coordinated use across selected Regions, but do not remove the need to design replication, application routing, policy and recovery. They are not a substitute for data replication or backup.

Cross-account use requires deliberate key policy/grant configuration in the key-owning account and IAM permissions in the caller account. Validate service integration behavior, key Region and encryption context. A bucket policy allowing S3 access cannot independently grant KMS decrypt.

## Service integration patterns

For S3 SSE-KMS, understand which principal performs GenerateDataKey/Decrypt and how bucket keys change request patterns. For EBS, the service uses KMS permissions through the relevant grant/service-linked integration. For CloudWatch Logs, RDS, ECR and other integrations, follow the service-specific key policy requirements and ensure the service can use the key.

Do not copy a generic key policy between services without checking required service principal, encryption context and ViaService conditions.

## Operational troubleshooting runbook

1. Identify caller identity and exact KMS API operation.
2. Confirm key ARN, account and Region.
3. Inspect key state: enabled, pending deletion, imported material state and key type.
4. Inspect key policy and IAM policy authorization path.
5. Inspect grants and grant constraints.
6. Check SCP, boundary, session policy and resource policy interactions.
7. Validate encryption context exactly matches original encryption.
8. Check ViaService and source ARN conditions.
9. Inspect CloudTrail KMS events and request IDs.
10. Correct the narrowest policy or lifecycle issue; never enable broad key access as a shortcut.

## Terraform engineering notes

Manage KMS keys, aliases, key policies, grants and rotation explicitly. Be cautious with policy replacement: a malformed key policy can lock out administrators. Use a recovery statement appropriate to the account's security model and test changes in a sandbox. Protect key resources from accidental deletion and understand deletion waiting periods. Avoid storing plaintext data keys or sensitive payloads in Terraform state.

## Production readiness checklist

- [ ] Key ownership, administrators and usage principals are separated.
- [ ] Key policy has a tested recovery/admin path.
- [ ] Application roles have only required cryptographic actions.
- [ ] Rotation is enabled where supported and required.
- [ ] Key deletion/disable actions are protected and alerted.
- [ ] Encryption context is stable, non-sensitive and documented.
- [ ] Cross-account and service integration paths are tested.
- [ ] Grants are inventoried and periodically reviewed.
- [ ] Multi-Region behavior is not confused with data replication/backup.
- [ ] CloudTrail KMS events are available for investigations.
- [ ] Dependent services have tested recovery if key access is unavailable.
- [ ] Terraform policy changes are reviewed with lockout prevention.

## Official references

- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Envelope encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping)
- [Key rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [Encryption context](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#encrypt_context)
- [KMS grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)

