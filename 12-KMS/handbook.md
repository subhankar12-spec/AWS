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