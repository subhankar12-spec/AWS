# AWS Key Management Service (KMS): Cryptographic Key Engineering Textbook

## 1. Cryptography and key management

AWS KMS is a managed service for creating and controlling cryptographic keys used to protect data across AWS services and applications. KMS centralises key policy, cryptographic operations, audit and lifecycle. It does not remove the need for application-level cryptographic design, data classification, access governance or recovery planning.

The central operational question is not merely “is the data encrypted?” It is:
- Which key protects the data?
- Who can use the key and for which operations?
- Who can administer the key policy?
- Can the key be recovered or retained for the required period?
- What happens if the key is disabled, deleted or inaccessible?
- Are cryptographic calls and policy changes audited?

## 2. KMS key concepts

A KMS key is a logical resource with key material and metadata. Key types include symmetric encryption keys, asymmetric keys and HMAC keys. AWS KMS keys can be AWS owned, AWS managed or customer managed.

- **AWS owned keys:** controlled by AWS and not visible/manageable in the customer's account like ordinary KMS keys.
- **AWS managed keys:** created and managed by AWS services in the account with limited customer control.
- **Customer managed keys:** created or imported/managed by the customer with configurable key policies, aliases, grants, rotation and lifecycle controls.

A KMS key ARN identifies the key. An alias is a human-readable name that points to a key and can be changed to point elsewhere. Do not use aliases as proof of immutable key identity during an investigation; record the resolved key ARN and key ID.

## 3. Envelope encryption

KMS is not designed to encrypt arbitrarily large application files directly in a single API call. Envelope encryption is the common pattern:

1. The application requests a data key from KMS.
2. KMS generates a plaintext data key and an encrypted copy protected by the KMS key.
3. The application uses the plaintext data key locally to encrypt data.
4. The application stores ciphertext and the encrypted data key together.
5. When decrypting, the application sends the encrypted data key to KMS.
6. KMS returns the plaintext data key if authorization succeeds.
7. The application decrypts the data and securely discards plaintext key material.

This limits KMS calls and keeps the master key material within KMS boundaries. Use supported AWS Encryption SDK or service integrations where appropriate instead of inventing a custom envelope format.

## 4. Authorization model

KMS authorization is intentionally nuanced. A request may be governed by:
- Key policy.
- IAM identity policy, when the key policy enables IAM delegation.
- KMS grants.
- Grants and policies in cross-account scenarios.
- SCPs, permissions boundaries and session policies.
- VPC endpoint policies where the request uses an endpoint.
- Service-specific integration and encryption context requirements.

The key policy is the primary resource policy for a KMS key. A key policy that does not enable IAM policies for the account can prevent an IAM allow from being sufficient. Conversely, a broad key policy can unintentionally delegate key use.

Separate key administrators from key users. An administrator who can modify key policy can often grant themselves or others cryptographic access; protect that administrative path.

## 5. Encryption context

Encryption context is additional authenticated data supplied as key-value pairs during supported symmetric cryptographic operations. It is not secret and may appear in logs. It must match during decryption. It can bind ciphertext to application context such as tenant, record type or environment.

Example conceptual context:
```json
{
  "Application": "payments",
  "Environment": "production",
  "RecordType": "settlement"
}
```

Do not place passwords, tokens or confidential personal data in encryption context. Design stable context values because changing them can make old ciphertext undecryptable unless the original context is retained.

## 6. Grants

A grant delegates specific KMS permissions to a grantee principal and can include constraints. Grants are commonly used by AWS services for integrated encryption workflows. They are distinct from key policies and identity policies.

When investigating access, inspect grants as well as policies. Grant creation and retirement are security-sensitive operations. Avoid manually deleting service-managed grants without understanding the dependent service.

## 7. Key rotation

Automatic rotation is supported for eligible customer-managed symmetric encryption keys. Rotation changes key material while preserving the logical key identity; KMS retains older material so existing ciphertext can still be decrypted. Rotation does not re-encrypt all existing data.

Imported key material, asymmetric keys and HMAC keys have different rotation capabilities. For key types that cannot use automatic rotation, design an application-level re-encryption and key migration plan.

## 8. Key lifecycle and deletion

A key can be enabled, disabled, scheduled for deletion or pending deletion. Disabling a key can immediately break applications that need encrypt/decrypt operations. Deletion is irreversible after the waiting period completes and can permanently make data unrecoverable.

Production controls:
- Never schedule deletion without identifying every dependent resource and retained backup.
- Use change approval and a waiting period.
- Monitor pending deletion and disable events.
- Maintain recovery procedures for accidental disablement.
- Keep key administrators separate from application deployers.
- Retain key metadata and dependency inventory.

KMS key deletion is not an ordinary cleanup action. It is a data-loss event if ciphertext still depends on the key.

## 9. AWS service integrations

Services such as S3, EBS, RDS, ECR, CloudWatch Logs, Secrets Manager and others can use KMS for encryption. Each integration has its own service principal, grants, encryption context and key policy requirements.

A service failing to encrypt/decrypt may be caused by:
- Caller lacks KMS permission.
- Key policy does not allow the caller or service.
- Required grant is absent.
- Key is disabled or pending deletion.
- Wrong Region/key ARN.
- Encryption context mismatch.
- Cross-account policy missing.
- Service-linked role or service principal integration issue.

Do not add `kms:*` to an application role as a generic fix. Identify the exact operation and principal.

## 10. Cross-account and multi-Region keys

Cross-account use generally requires both an appropriate key policy in the key-owning account and IAM permissions in the caller's account. The caller also needs permissions to perform the intended cryptographic operation.

Multi-Region keys have related key material and key IDs across Regions, but each regional replica is a regional KMS resource with its own policy and lifecycle controls. They can simplify some multi-Region cryptographic workflows but do not automatically replicate encrypted application data or remove regional service dependencies.

## 11. Audit and monitoring

CloudTrail records KMS API activity, including cryptographic operations and key administration events according to service logging behaviour. Monitor:
- Key policy changes.
- Grants created/revoked.
- Key disable/enable.
- Rotation configuration changes.
- Deletion scheduling/cancellation.
- Unexpected Decrypt/GenerateDataKey activity.
- AccessDenied spikes and unusual principal use.

Use CloudWatch metrics and alarms for operational signals where available. Correlate KMS events with S3/RDS/EBS/Secrets Manager activity to identify the application or service affected.

## 12. Troubleshooting KMS failures

**AccessDenied on Decrypt:** Verify key ARN/Region, caller identity, key policy, IAM policy, grant, encryption context and cross-account configuration.

**S3 GetObject fails for SSE-KMS:** Confirm S3 object permission and KMS decrypt permission. Inspect key policy and bucket policy conditions. Verify the key is enabled and in the correct Region.

**Service cannot create encrypted resource:** Check the service's documented KMS integration principal/grant path, caller's permissions to use the key and key policy conditions.

**Data unavailable after key disable:** Re-enable the key if authorised and safe; investigate why it was disabled. Do not create a new key and expect it to decrypt ciphertext protected by the old key.

**Rotation did not change old ciphertext:** Expected. Rotation changes active key material for future operations while old key material remains available for decrypt.

## 13. Console lab: customer-managed key

1. Open KMS in a disposable account and Region.
2. Create a symmetric encryption key for a lab purpose.
3. Choose key administrators separately from key users.
4. Create an alias such as `alias/lab-app-data`.
5. Inspect the key policy and rotation settings.
6. Use the key with a disposable test resource or a controlled encrypt/decrypt exercise.
7. Review CloudTrail for key administration and cryptographic events.
8. Do not disable or schedule deletion of a key protecting real data.

**Cleanup:** Identify all encrypted resources first. Remove lab dependencies and data, then schedule key deletion only when it is confirmed safe. Never practise key deletion on a production key.

## 14. CLI lab

```bash
aws kms list-keys
aws kms describe-key --key-id alias/lab-app-data
aws kms get-key-policy --key-id alias/lab-app-data --policy-name default
aws kms get-key-rotation-status --key-id alias/lab-app-data
aws kms list-grants --key-id alias/lab-app-data
```

For cryptographic testing, use harmless lab plaintext and avoid printing sensitive data. Treat ciphertext blobs and key metadata according to organisational data-handling rules.

## 15. Terraform lab: customer-managed key and alias

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}
provider "aws" { region = "us-east-1" }

resource "aws_kms_key" "app" {
  description             = "Disposable application data key"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  tags = { Purpose = "lab", ManagedBy = "Terraform" }
}

resource "aws_kms_alias" "app" {
  name          = "alias/lab-app-data"
  target_key_id = aws_kms_key.app.key_id
}

output "key_arn" { value = aws_kms_key.app.arn }
```

This uses the provider's default key policy behaviour; production must explicitly design key administrators, key users, service principals, cross-account access and break-glass. Review the plan carefully. Terraform destroy may schedule key deletion rather than immediately remove it; never run destroy against a key protecting retained data.

## 16. Production key architecture

- Separate key administration from key usage.
- Define a key per security boundary or data classification where justified.
- Use aliases for operational references but track immutable key ARNs.
- Scope cryptographic permissions to exact keys and operations.
- Use encryption context where it adds meaningful binding.
- Review grants and service integrations.
- Monitor policy changes and cryptographic usage.
- Plan rotation, migration, backup and key deletion.
- Document dependencies before decommissioning.
- Test recovery and access denial scenarios.

## 17. Interview questions

**What is envelope encryption?** Data is encrypted with a data key; KMS protects the data key so large data need not be sent through KMS.

**Does key rotation re-encrypt old data?** No. KMS retains prior key material to decrypt old ciphertext.

**Key policy vs IAM policy?** Key policy is the resource policy and primary authorization mechanism for KMS; IAM policies grant permissions when key policy enables delegation.

**Why can S3 GetObject fail with s3:GetObject allowed?** SSE-KMS requires a separate KMS authorization path.

**What is encryption context?** Non-secret authenticated context that must match for decrypt and can constrain use.

**Why is key deletion dangerous?** Ciphertext that depends on the deleted key material may become permanently unrecoverable.

## 18. Completion criteria

You can explain envelope encryption, distinguish key policy/IAM/grants, design cross-account use, investigate KMS AccessDenied, manage rotation and explain why deletion must be treated as a data-loss operation.

## 19. Official references

- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Key policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [Envelope encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping)
- [Key rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [Grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)
- [Multi-Region keys](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html)
- [Terraform KMS resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kms_key)
