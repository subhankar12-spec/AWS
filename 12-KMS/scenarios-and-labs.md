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