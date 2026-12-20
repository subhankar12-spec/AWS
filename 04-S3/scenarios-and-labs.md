# S3 — Production Scenarios and Hands-on Labs

## Scenarios

1. **GetObject returns AccessDenied:** Confirm caller, key ARN, identity/bucket/endpoint policy, SCP/boundary and KMS decrypt path.
2. **ListBucket denied but known key downloads:** Add bucket-level ListBucket only if listing is required; constrain s3:prefix.
3. **Objects are unexpectedly public:** Review Block Public Access, bucket/access-point policy, ACL/object ownership, CloudFront OAC and Access Analyzer. Contain exposure and preserve evidence.
4. **Replication is delayed:** Check versioning, replication role, destination policy/KMS, object filters, Region status and replication metrics; asynchronous replication is not a synchronous backup.
5. **Lifecycle unexpectedly deletes old versions:** Inspect rule filters, noncurrent expiration, versioning and retention requirements. Pause/adjust through change control; validate with test prefix.
6. **Event consumer processes duplicates:** Implement idempotency keyed by bucket/key/version or application event ID; tolerate retries and out-of-order events.
7. **SSE-KMS upload fails:** Check kms:GenerateDataKey and key policy/grants, encryption context and caller; multipart/copy workflows may need additional actions.
8. **Storage bill increases:** Analyze storage class, noncurrent versions, incomplete multipart uploads, replication, retrieval, request and data-transfer costs.

## Labs

**Safety:** Use a disposable bucket with non-sensitive data. S3 requests, storage, replication and KMS may incur charges. Do not enable cross-Region replication or Object Lock in a casual lab without reviewing consequences.

### Lab A — Inspect bucket posture
```bash
aws s3api get-public-access-block --bucket "$BUCKET"
aws s3api get-bucket-ownership-controls --bucket "$BUCKET"
aws s3api get-bucket-versioning --bucket "$BUCKET"
aws s3api get-bucket-encryption --bucket "$BUCKET"
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET"
```
Some APIs return errors when optional configurations are absent. Interpret absence rather than treating every error as a service outage.

### Lab B — Prefix-scoped access
Create a test role policy that reads one prefix. Test GetObject and ListBucket independently. Confirm that listing is restricted by s3:prefix and unrelated prefixes remain inaccessible.

### Lab C — Version recovery
Enable versioning on a disposable bucket, upload two versions of a test object, delete it, inspect versions/delete marker and restore the previous version. Clean up versions explicitly.

### Lab D — Encryption review
Enable default SSE-KMS on a lab bucket only if a suitable key already exists and cost is understood. Test authorized and unauthorized role access. Never expose KMS keys or credentials.

### Lab E — Event consumer design
Draw S3 → SQS/Lambda/EventBridge. Design duplicate-safe processing, retries, dead-letter handling and replay. A diagram is sufficient; avoid creating billable integrations unless needed.

## Completion
- Explain S3 access evaluation and object/bucket ARN split.
- Explain encryption and KMS authorization.
- Design versioning, lifecycle, replication and immutable backup.
- Explain event delivery guarantees and idempotency.
- Diagnose public access and AccessDenied safely.