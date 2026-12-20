# ECR — Production Scenarios and Hands-on Labs

## Scenarios
1. **EKS ImagePullBackOff:** Check exact image URI/tag/digest, node/Fargate execution role, repository policy, ECR endpoints, S3 route, DNS and architecture.
2. **Push succeeds in dev but fails in prod:** Compare account/Region, role permissions, repository policy, KMS key and immutable-tag collision.
3. **Production digest differs from tested build:** Trace CI artifact metadata and deployment manifest; enforce digest promotion and provenance.
4. **Lifecycle deletes rollback image:** Review rule priority/tag matching/untagged retention and protect release tags; restore from replica/backup if available.
5. **Private subnet pull times out:** Verify ECR API/DKR interface endpoints, S3 gateway endpoint, private DNS, SG and endpoint policy.
6. **Vulnerability scan finding blocks release:** Assess severity, exploitability, base image fix, exception owner/expiry and rebuild; do not silently suppress.
7. **Cross-account image pull denied:** Validate caller IAM and source repository policy in owning account.

## Labs
Cost is generally driven by image storage, scanning and transfer. Use small images, disposable repositories and lifecycle cleanup.

### Lab A — Inspect repository
```bash
aws ecr describe-repositories
aws ecr describe-images --repository-name "$REPOSITORY"
aws ecr get-lifecycle-policy --repository-name "$REPOSITORY"
aws ecr describe-image-scan-findings --repository-name "$REPOSITORY" --image-id imageTag="$TAG"
```

### Lab B — Digest pinning
Build a small sample image, push with commit tag, retrieve digest, and write deployment reference using @sha256 digest. Verify digest remains the same across promotion.

### Lab C — IAM separation
Write two policy documents: CI push and runtime pull. Identify which actions can be repository-scoped and which token action needs wildcard resource. Do not grant application containers registry admin.

### Lab D — Private pull path diagram
Draw node → ECR API endpoint, registry endpoint and S3 layer path. Mark DNS, endpoint SG, endpoint policy, IAM and route-table controls.

### Completion
- Explain ECR push/pull identity.
- Debug ImagePullBackOff.
- Explain scanning, SBOM, signing and digest promotion.
- Design lifecycle/replication without deleting rollback artifacts.