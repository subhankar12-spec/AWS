# Amazon S3 — Production Engineering Handbook

## 1. Object storage model

Amazon S3 is a regional object storage service. Data is stored as objects in buckets and addressed by keys. A key is a name in a flat namespace; apparent folders are usually prefixes. An object consists of data, metadata, key and version (when versioning is enabled). S3 is not a POSIX filesystem: applications should not assume filesystem rename, append or locking semantics.

Use S3 for durable object data, artifacts, backups, data lakes, static assets and event-driven workflows. Select a different service when you need low-latency block storage, shared POSIX file semantics or transactional relational queries.

## 2. Buckets, objects and naming

Bucket names are globally unique within an AWS partition namespace for general-purpose buckets and are not a security boundary. Keep names non-sensitive. Choose Region deliberately for latency, data residency, service availability and transfer cost.

Object keys are case-sensitive UTF-8 strings. Prefix layout affects listing and operational organization. Avoid encoding secrets or personal data in keys because keys appear in logs, metrics and operational tools.

Multipart upload improves large-object upload reliability and throughput. Incomplete multipart uploads can incur storage cost; configure lifecycle cleanup. Applications should handle retries and idempotency around multipart completion.

## 3. Consistency and request behavior

S3 provides strong read-after-write consistency for object PUT and DELETE operations and object metadata reads. Do not assume atomic transactions across multiple keys. Concurrent writers still need application-level coordination/version checks where required.

S3 request patterns should use SDK retry behavior and exponential backoff for transient failures. Distinguish 403 authorization errors from 404 missing-key/bucket outcomes, remembering that permissions and request context can affect what the caller observes.

## 4. Access control architecture

Access may involve:
- IAM identity policy.
- Bucket/access point policy.
- Object ownership and ACL behavior where enabled.
- S3 Block Public Access settings.
- VPC endpoint policy.
- AWS Organizations SCP or permissions boundary.
- KMS key policy and grants for SSE-KMS.

Prefer bucket-owner-enforced Object Ownership, which disables ACLs for most modern designs. Use policies rather than ACLs unless a legacy requirement is documented.

### Block Public Access
Enable account- and bucket-level Block Public Access unless public access is explicitly required and reviewed. These settings can override public ACL/policy exposure. Static website hosting and public content patterns require deliberate exceptions; a CloudFront origin access control is often preferable to making the bucket public.

### Policy scope
Separate bucket-level actions such as ListBucket from object-level actions such as GetObject and PutObject. Use exact bucket/object ARNs and prefix conditions. Do not grant s3:* to solve an access failure.

## 5. Encryption

S3 encrypts new objects at rest by default using server-side encryption. Common options:
- SSE-S3: S3-managed keys.
- SSE-KMS: AWS KMS key control, audit and key policy integration.
- DSSE-KMS: dual-layer server-side encryption for supported compliance requirements.
- SSE-C: customer-provided key per request; operationally sensitive and less common.

For SSE-KMS, the caller and key policy/grants must permit the required cryptographic operation. Upload, multipart upload, copy and download may require different KMS actions. Cross-account KMS access requires deliberate key policy and IAM configuration. Encryption context and service integration can affect authorization.

TLS protects data in transit. Bucket policies can enforce secure transport with a deny condition on insecure transport. Do not assume encryption at rest replaces TLS.

## 6. Versioning, delete protection and recovery

Versioning preserves multiple object versions and creates delete markers for ordinary deletes. It supports recovery from accidental overwrite/deletion, but increases storage and does not prevent all malicious actions. MFA Delete has special operational constraints and is not a general substitute for governance.

Use lifecycle rules to transition or expire noncurrent versions. Consider Object Lock for WORM retention requirements; governance and compliance modes have different bypass properties. Retention design must align with legal/compliance requirements and recovery objectives.

A robust backup design may include versioning, replication, Object Lock, separate backup accounts and tested restore. Cross-Region Replication (CRR) and Same-Region Replication (SRR) require versioning and configured permissions. Replication is asynchronous and should not be represented as instantaneous failover.

## 7. Storage classes and lifecycle

S3 storage classes trade access cost, retrieval cost, minimum duration, availability and retrieval latency. Choose using access patterns and recovery objectives, not only storage price. Archive classes may require restore operations and incur retrieval delays/fees.

Lifecycle policies can transition objects, expire current/noncurrent versions, abort incomplete multipart uploads and clean delete markers. Test prefix/tag filters and version behavior carefully. Lifecycle changes can have large financial effects.

## 8. Performance and data transfer

S3 scales across request patterns; applications should use modern SDKs and sensible concurrency. Multipart upload supports large objects. Use byte-range GET for partial retrieval and transfer acceleration only when justified by geography and measured results.

Understand cross-Region and internet data transfer charges. VPC gateway endpoints can avoid public internet routing for S3 traffic and reduce NAT processing dependence. CloudFront can cache frequently accessed content and provide controlled global delivery.

## 9. Events and integrations

S3 event notifications can target Lambda, SQS and SNS. Delivery is at-least-once and ordering is not guaranteed in general; design idempotent consumers and deduplication. EventBridge provides additional routing/filtering and integration patterns.

S3 can integrate with CloudTrail data events, server access logs, inventory, Storage Lens, analytics, replication, Batch Operations and data lake tooling. Data events can be high-volume and incur charges; scope them to important buckets/prefixes and use appropriate retention.

## 10. Observability and troubleshooting

Investigate:
- CloudTrail management events for bucket/policy/config changes.
- S3 data events when enabled for object-level API audit.
- Server access logs where appropriate.
- CloudWatch request metrics and Storage Lens.
- KMS CloudTrail events for encryption failures.
- Request IDs and SDK error details.

Troubleshooting:
1. Confirm caller via STS GetCallerIdentity.
2. Confirm Region, bucket name, key and operation.
3. Distinguish bucket action from object action.
4. Inspect identity, bucket/access-point and endpoint policies.
5. Check Block Public Access and Object Ownership.
6. Check SCP/boundary/session controls.
7. For SSE-KMS, inspect key policy, grants, KMS action and encryption context.
8. Check network/DNS/endpoint path separately from authorization.
9. Use CloudTrail evidence and request IDs.
10. Test minimal policy correction in non-production.

## 11. Data protection and governance

- Enforce encryption and TLS.
- Block public access by default.
- Enable versioning for important mutable data.
- Use Object Lock when WORM is required.
- Separate backup account and permissions.
- Use lifecycle policies with cost/recovery review.
- Restrict delete and policy-change permissions.
- Use access points for complex shared access where helpful.
- Use inventory and access analysis for governance.
- Test restore and replication failure modes.

## 12. Terraform design

Use separate resources for bucket, versioning, encryption, public access block, ownership controls, lifecycle, logging, replication and policy. Avoid relying on defaults for security-critical settings. Use explicit dependencies where needed and ensure bucket policy does not accidentally conflict with access point or replication roles.

Review bucket names, Region, KMS key lifecycle, lifecycle filters, replication role, destination ownership and state protection. Prevent accidental deletion with lifecycle controls where appropriate; understand that Terraform destroy can still remove data if configuration permits.

## 13. Cost and production checklist

Cost drivers include storage class, object count, requests, retrieval, replication, data transfer, inventory/analytics, data events and incomplete multipart uploads. Lifecycle policies reduce cost only when transitions and minimum-duration/retrieval charges are understood.

Checklist:
- Public access blocked by default.
- Object ownership is deliberate; ACLs disabled where possible.
- Default encryption and TLS enforced.
- Bucket and object permissions are narrowly scoped.
- KMS policy and cross-account behavior are tested.
- Versioning/replication/retention match RPO/RTO.
- Lifecycle handles noncurrent versions and incomplete uploads.
- Event consumers are idempotent.
- Audit and monitoring cover sensitive buckets.
- Restore is tested.

## Official references
- [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)
- [Security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [S3 encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html)
- [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)