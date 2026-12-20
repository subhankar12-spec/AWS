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



---

# Advanced engineering deep dive — cryptographic authorization, key lifecycle and recovery

## 14. KMS mental model: key material, cryptographic operations and authorization

AWS KMS is a managed key service that controls cryptographic operations and key access. It is not a general-purpose password vault or a place to store application secrets directly. Services such as EBS, S3, RDS and Secrets Manager integrate with KMS to encrypt data keys or data according to their service-specific encryption design.

Distinguish:
- KMS key: logical resource and policy/lifecycle boundary.
- Key material: cryptographic material used by the key, managed by AWS or imported depending on key type.
- Data key: plaintext and encrypted data key used for envelope encryption.
- Grant: delegated permission mechanism often used by integrated AWS services.
- Key policy: primary resource policy that controls access to a KMS key.
- Alias: friendly name that points to a key; it is not the key itself.
- Encryption context: non-secret authenticated additional context bound to supported cryptographic operations.

KMS does not expose plaintext key material for ordinary symmetric KMS keys. Applications commonly use envelope encryption: KMS protects a data key, while the application or integrated service encrypts bulk data using that data key.

## 15. Key policy and IAM policy interaction

Every KMS key has a key policy. IAM policies alone do not automatically grant access unless the key policy enables IAM policy delegation for the account or otherwise grants the principal. This is a frequent source of AccessDenied errors.

For an operation to succeed, check:
1. The caller's IAM identity policy.
2. The key policy and any delegation it allows.
3. KMS grants where applicable.
4. Explicit Deny from SCP, boundary, session or other applicable control.
5. The exact key ARN and Region.
6. Encryption context conditions.
7. Whether the service integration uses a service principal or a forward access session.

A key policy that grants account-root permission to delegate through IAM is not the same as granting every IAM principal every cryptographic action. The principal still needs an applicable IAM permission.

## 16. Envelope encryption and data keys

For envelope encryption, an application requests a data key from KMS. KMS returns a plaintext data key and an encrypted copy protected by the KMS key. The application encrypts data locally using the plaintext data key, stores the encrypted data key alongside ciphertext, then discards plaintext key material from memory when safe. During decryption, the application sends the encrypted data key to KMS and receives the plaintext data key for local decryption.

This avoids sending large payloads through KMS and reduces cryptographic API calls. It creates application responsibilities:
- Protect plaintext data keys in memory.
- Store encrypted data keys with ciphertext.
- Preserve the KMS key and permissions needed for recovery.
- Use unique and appropriate encryption context.
- Handle retries and KMS throttling.
- Avoid logging plaintext keys or sensitive context.

AWS Encryption SDK can provide higher-level envelope-encryption patterns and message formats; use a maintained library rather than inventing cryptographic framing.

## 17. Key types and selection

KMS supports symmetric and asymmetric keys and HMAC keys for different use cases. Symmetric encryption keys are common for AWS service encryption and envelope encryption. Asymmetric keys support encryption/decryption or signing/verification use cases with public/private key operations. HMAC keys support message authentication.

Key origin and key store choices affect operational control:
- AWS-generated key material is managed by KMS.
- Imported key material has customer-controlled import lifecycle and expiration considerations.
- Custom key stores change the key-material custody and availability model and add operational dependencies.
- Multi-Region keys support related cryptographic operations across Regions but do not automatically replicate encrypted application data or create DR.

Choose key type, usage and origin based on service integration, compliance, performance, availability and lifecycle needs. Not every key type is supported by every AWS service.

## 18. Rotation, aliases and key replacement

Automatic rotation changes backing key material for supported key types while preserving the logical KMS key ID and ARN. Rotation does not automatically re-encrypt every existing ciphertext under a new logical key. KMS can continue decrypting ciphertext created under prior backing material for the same key.

Changing an alias to point to a new key is a different operation from rotating a key. Alias changes affect future operations that resolve the alias; they do not rewrite existing ciphertext metadata. Plan migration by inventorying encrypted data, updating writers, validating readers and retaining old keys until all data and backups are recoverable.

Never schedule key deletion as routine cleanup without proving that no active data, snapshots, backups, logs or archived objects require the key. Key deletion can make retained ciphertext permanently unrecoverable.

## 19. Grants and service integrations

Grants delegate specific KMS permissions to AWS services or principals and are often created as part of service integrations. A grant is not a replacement for understanding the key policy. Inspect grantee principal, operations, constraints, retiring principal and grant token behavior where relevant.

For EBS, RDS, S3 replication and other services, the service may need to use the key on behalf of the caller. The caller's permission and the service's grant/key-policy path can both matter. Use the service documentation for the exact integration rather than applying a generic key policy template.

## 20. Encryption context

Encryption context is non-secret authenticated additional data associated with supported cryptographic operations. It can bind ciphertext to application identifiers or resource context and can be used in policy conditions. It is not encrypted and may appear in logs, so never place passwords, tokens or sensitive personal data in it.

If a decrypt request uses a different encryption context from the encrypt request, authentication fails. Treat context construction as part of the data format contract and version it carefully.

## 21. Multi-Region keys and disaster recovery

Multi-Region KMS keys are related keys in different Regions with shared key material properties for supported cryptographic use cases. They can simplify cross-Region decrypt scenarios, but they do not replicate S3 objects, EBS snapshots, databases or application state. Each Region still has independent policy, grants, aliases and operational dependencies.

DR planning must include:
- Replication or backup of encrypted data.
- Availability of the destination Region key.
- Key policy and grant configuration in the destination.
- IAM and service roles.
- Alias mapping and application configuration.
- Recovery access during identity-provider or account incidents.
- Tested decrypt and restore procedures.

## 22. KMS quotas, latency and cost

KMS cryptographic API requests are subject to quotas and can be throttled. High-volume applications that call KMS for every record may create latency and cost pressure. Envelope encryption and data-key caching can reduce calls, but caching introduces a security trade-off around plaintext key lifetime and memory exposure.

Monitor request count, throttling, latency and key usage. Use exponential backoff with jitter for retryable throttling, while avoiding retry storms. Review key count, request volume, cross-Region use and custom key store cost.

## 23. Operational runbooks

### Runbook — S3 SSE-KMS request returns AccessDenied
1. Identify the actual caller and exact object/key ARN.
2. Confirm the object encryption key and Region.
3. Check caller IAM permissions for required KMS operation.
4. Check key policy and grants.
5. Check bucket policy, endpoint policy and organization controls.
6. Check encryption context and service integration path.
7. Inspect CloudTrail KMS events and S3 request ID.
8. Test a narrow permission change in non-production.

### Runbook — EBS volume cannot attach or decrypt
1. Confirm the volume and KMS key are in the correct Region.
2. Check key state: enabled, not pending deletion and available.
3. Check key policy and grants for the EC2/EBS integration and caller.
4. Inspect CloudTrail KMS events and EC2 error details.
5. Confirm snapshot and volume encryption lineage.
6. Restore through an approved path; do not delete or replace the source snapshot before validating recovery.

### Runbook — application cannot decrypt historical data after key migration
1. Identify the key ARN recorded with the ciphertext or encrypted data key.
2. Confirm the old key is enabled and not pending deletion.
3. Check decrypt permissions and encryption context.
4. Check whether alias now points to a different key.
5. Test decryption with the original key in a controlled environment.
6. Re-encrypt data through a versioned migration if required.
7. Retain the old key until all backups and archives are verified.

### Runbook — KMS throttling increases
1. Inspect CloudWatch KMS request and throttling metrics.
2. Identify the application/service and key responsible.
3. Determine whether request volume spiked or retry behavior amplified traffic.
4. Use envelope encryption or safe data-key caching where appropriate.
5. Add bounded exponential backoff with jitter.
6. Evaluate quota increase if justified and available.
7. Load-test the revised design and monitor latency.

## 24. Terraform and CLI lab acceptance criteria

A safe lab creates a customer-managed symmetric KMS key with a narrowly scoped key policy, alias, rotation configuration where supported and a test workload that encrypts/decrypts a non-sensitive value. Demonstrate a denied request from an unauthorized role and a successful request from the approved role. If integrating S3 or EBS, test the full service path rather than only direct KMS API calls.

Terraform should model key, alias, policy, rotation and service integration separately. Protect the key from accidental deletion, document deletion-window implications and never place plaintext secrets in Terraform variables or state. Verify policy behavior, CloudTrail events and successful recovery before cleanup. Do not schedule key deletion until all dependent ciphertext is intentionally disposable.

## 25. Senior-level design questions

- Explain envelope encryption and why services use data keys.
- Why can an IAM policy allow kms:Decrypt while the real call still fails?
- What is the difference between key rotation and alias replacement?
- Why can deleting a KMS key destroy recoverability of old backups?
- What is the purpose of encryption context and why must it not contain secrets?
- How do grants differ from key policies?
- What do Multi-Region keys solve and what do they not solve?
- How do you reduce KMS request pressure without creating unacceptable key-caching risk?
- How would you migrate encrypted data to a new key without downtime?


## 26. Guided AWS Console lab — create and test a customer-managed KMS key

**Objective:** Create a symmetric encryption key, configure a deliberate alias and rotation setting where supported, test encrypt/decrypt authorization and observe audit events.

**Cost and safety:** Customer-managed KMS keys have ongoing charges and API request charges. Use a dedicated lab key and non-sensitive plaintext. Do not use this key for production data.

### Console procedure
1. Open **Key Management Service → Customer managed keys → Create key**. Select Symmetric and Encrypt and decrypt. Select the Region and key material origin appropriate for the lab; AWS KMS is the simplest managed option.
2. Add an alias such as alias/tier1-lab-key and tags identifying owner, environment and purpose.
3. On the key administrators page, select only the lab administrator role. On key users, select a separate test role that will perform encryption/decryption. Do not give every account user key administration.
4. Review the generated key policy before finishing. Understand which permissions are granted directly and whether IAM delegation is enabled for the account.
5. Open the key details and enable automatic rotation if supported for the selected key type. Record the key ARN and key state.
6. Use the CLI or an approved test client to encrypt a harmless short value and decrypt the returned ciphertext using the intended test role. Then switch to a role without permission and confirm the operation is denied.
7. Open **CloudTrail → Event history** and inspect the KMS API events. Verify the principal, operation, Region and key identifier.
8. Review grants and aliases. Confirm that the alias points to the intended key and that an alias is not itself a cryptographic key.

### Validation
- Key state is Enabled and the alias resolves to the intended key ARN.
- Authorized role can encrypt/decrypt the test value.
- Unauthorized role is denied.
- CloudTrail records the cryptographic operations.
- Rotation configuration is visible and appropriate for the key type.

### Cleanup
Delete test ciphertext and any dependent lab resources. Schedule key deletion only after confirming that no bucket, volume, snapshot, log group or backup depends on the key. Understand the mandatory waiting period and irreversibility before confirming deletion.


## 27. Terraform lab — customer-managed symmetric KMS key

This example creates a symmetric KMS key, alias and rotation configuration. The key policy enables the owning account to delegate key use through IAM; it does not itself grant every principal cryptographic permissions. Add explicit IAM permissions to the workload role separately.

~~~hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
provider "aws" {
  region = var.region
}
variable "region" {
  type    = string
  default = "us-east-1"
}
data "aws_caller_identity" "current" {}
resource "aws_kms_key" "lab" {
  description             = "Tier 1 KMS learning key"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid      = "EnableAccountIAMDelegation"
      Effect   = "Allow"
      Principal = {
        AWS = format("arn:aws:iam::%s:root", data.aws_caller_identity.current.account_id)
      }
      Action   = "kms:*"
      Resource = "*"
    }]
  })
  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}
resource "aws_kms_alias" "lab" {
  name          = "alias/tier1-learning-key"
  target_key_id = aws_kms_key.lab.key_id
}
output "key_arn" {
  value = aws_kms_key.lab.arn
}
output "alias_name" {
  value = aws_kms_alias.lab.name
}
~~~

### Apply and verify

~~~bash
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
aws kms describe-key --key-id "$(terraform output -raw key_arn)"
aws kms get-key-rotation-status --key-id "$(terraform output -raw key_arn)"
~~~

Attach a narrowly scoped IAM policy to a separate test role for Encrypt/Decrypt and verify that a role without permission is denied. Do not use the key for real data. This example has not been executed and its key policy is a learning baseline; production key policies should be reviewed against the service integration and organizational key-administration model.

### Destroy
Destroying the Terraform resource schedules key deletion with a waiting period. Do not confirm deletion until every dependent ciphertext, backup, snapshot and log is intentionally disposable. The deletion is not a normal reversible cleanup.
