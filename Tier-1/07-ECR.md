# Amazon ECR — Container Artifact and Supply-Chain Handbook

> Standalone guide to image storage, authentication, promotion, security and runtime integration.



---

# Consolidated source 1

# Amazon ECR — Production Engineering Handbook

## 1. Purpose and architecture

Amazon Elastic Container Registry (ECR) is a managed container image registry. Private repositories store OCI/Docker images and artifacts, integrate with IAM, encryption, scanning, lifecycle policies and cross-Region/account replication.

A typical delivery flow:
**source → CI build/test → image digest → ECR → deployment manifest → EKS/ECS pull**

Build and deploy identities should be separate. CI needs push permissions; runtime nodes/tasks need pull permissions. Application containers should not inherit registry publishing permissions.

## 2. Repository and image identity

A repository contains image manifests and layers. Tags are human-readable references and can be mutable or immutable depending on repository configuration. A digest is content-addressed and identifies an exact image manifest. Production deployments should prefer digest pinning to avoid a mutable tag resolving to different content over time.

Use meaningful tags for traceability (commit SHA, release version, build ID) but do not treat tags as integrity guarantees. Sign/verify artifacts where your supply-chain standard requires it.

## 3. Authentication and IAM

Docker/OCI clients authenticate using an ECR authorization token obtained through AWS credentials. Tokens are temporary and scoped by the caller's permissions. Common actions:
- GetAuthorizationToken (resource wildcard requirement for this API).
- BatchCheckLayerAvailability.
- InitiateLayerUpload / UploadLayerPart / CompleteLayerUpload.
- PutImage.
- BatchGetImage / GetDownloadUrlForLayer.

Use least-privilege push and pull policies. Cross-account pulls require deliberate repository policy and caller permissions. EKS node role or Fargate execution role typically needs pull permissions depending on compute mode. Do not attach broad ECR permissions to application pod roles unless the pod itself must call ECR.

## 4. Image scanning and supply chain

ECR supports image scanning capabilities and integrations. Configure scanning according to current service options and organization policy. Understand scan-on-push and continuous scanning availability/behavior for the selected scanning mode and Region. Scan findings are inputs to risk decisions, not proof that an image is safe.

Build pipeline should:
1. Use trusted base images.
2. Pin dependencies and minimize packages.
3. Run tests and vulnerability scans.
4. Produce SBOM where required.
5. Sign image/artifacts according to supply-chain policy.
6. Push immutable digest.
7. Promote the same digest across environments.
8. Verify deployment uses approved digest.

Avoid rebuilding separately for production if reproducibility and promotion of tested artifact are required.

## 5. Encryption and network access

ECR encrypts stored images; repositories support KMS encryption configuration according to service capabilities. Protect keys and repository policies. For private clusters, provide network access to ECR API and registry endpoints and the relevant S3 layer-download path, commonly using interface endpoints for ECR API/DKR and an S3 gateway endpoint. Verify DNS, endpoint policies, route tables and SGs.

A private subnet without NAT can still pull images if all required endpoints and permissions are correctly configured. Missing one endpoint or S3 path can cause image pulls to hang/fail.

## 6. Lifecycle, replication and retention

Lifecycle policies expire or archive images based on rules such as tag status, count and age. Carefully protect release/production tags and rollback candidates. Rule priority and matching behavior must be reviewed; test policy previews where available.

Cross-Region and cross-account replication support distribution and disaster recovery. Configure registry permissions, destination policy and encryption compatibility. Replication is asynchronous; do not assume an image is instantly available in every Region.

## 7. EKS/ECS integration

EKS nodes pull images before container startup. ImagePullBackOff may be caused by wrong image reference, missing tag/digest, IAM auth, endpoint/DNS/network, repository policy, architecture mismatch or rate/quota issues. Fargate uses its execution role path for image pulls; verify compute-specific requirements.

ECS task execution role supports image pulls and log delivery; task role is for application API calls. Distinguish them.

## 8. Observability and troubleshooting

Use CloudTrail for repository/configuration API audit and image API events as configured. Monitor scan findings, replication status, lifecycle activity, pull failures, repository size and build pipeline outcomes.

Troubleshooting:
1. Confirm AWS caller and account/Region.
2. Verify registry/repository/image tag or digest.
3. Test ECR auth with approved role.
4. Inspect push/pull IAM actions and repository policy.
5. Check KMS policy if applicable.
6. Check ECR API/DKR and S3 endpoint/DNS/network paths.
7. Confirm node/task execution role and runtime.
8. Check image architecture and manifest format.
9. Inspect Kubernetes events and node/container runtime logs.
10. Validate replication completion and lifecycle deletion.

## 9. Production checklist and cost

- Separate push and pull roles.
- Immutable release tags and digest pinning.
- Scanning and exception workflow.
- SBOM/signature policy where required.
- Encryption and key governance.
- Private endpoint connectivity tested.
- Lifecycle protects active releases and rollback window.
- Replication monitored.
- CloudTrail audit and image pull troubleshooting runbook.
- Cost considers storage, transfer, scanning and replication.

## Official references
- [ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR IAM permissions](https://docs.aws.amazon.com/AmazonECR/latest/userguide/security_iam_id-based-policy-examples.html)
- [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html)
- [Private connectivity](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)


---

# Consolidated source 2

# Amazon ECR — Interview Questions and Answers

1. **What is ECR?** Managed registry for container images/artifacts integrated with IAM and AWS security services.
2. **Tag versus digest?** Tag is a mutable/immutable human reference; digest identifies exact manifest content.
3. **Why deploy by digest?** Ensures exact tested artifact is deployed and avoids tag movement.
4. **What does image immutability do?** Prevents overwriting tags according to repository settings; it does not replace digest verification.
5. **How does Docker authenticate to ECR?** Uses AWS credentials to obtain a temporary authorization token.
6. **Push versus pull permissions?** Push needs upload/put actions; pull needs image/layer read actions. Scope repository access.
7. **What is GetAuthorizationToken scope?** The action commonly requires Resource "*"; actual image actions can be scoped to repository ARN.
8. **How does EKS pull images?** Node/runtime uses the compute identity path (node role for common managed node groups; execution role for Fargate) with network access to ECR and S3 layer path.
9. **What is ImagePullBackOff?** Kubernetes retry/backoff state after image pull failure; inspect events for root cause.
10. **Why can private EKS nodes fail to pull images without NAT?** Missing ECR API/DKR endpoint, S3 endpoint, DNS, endpoint policy or IAM.
11. **Why is S3 needed for ECR pulls?** Image layers are delivered through S3-backed paths; network design must allow it.
12. **What is scan-on-push?** Scanning triggered when image is pushed, according to configured scanning mode.
13. **Does scan success guarantee safety?** No; findings, exploitability, provenance and policy still require evaluation.
14. **What is an SBOM?** Software bill of materials listing components/dependencies in an artifact.
15. **Why sign images?** Establish artifact provenance/integrity and enable verification against supply-chain policy.
16. **How do you promote images?** Build once, test digest, promote same digest across environments and deploy by digest.
17. **What is lifecycle policy?** Rules that expire images based on tag status/count/age; protect release rollback candidates.
18. **How do you replicate ECR?** Configure registry replication rules and destination permissions; replication is asynchronous.
19. **Cross-account pull design?** Caller identity policy plus repository policy in owning account, with exact repository scope.
20. **ECR versus Docker Hub?** ECR is AWS-integrated private registry; public registry may be used for public images but supply-chain and rate controls differ.
21. **How do you encrypt ECR?** Use repository encryption configuration and govern KMS key policy where customer-managed keys are used.
22. **Why does push fail after login?** Login success only authenticates; PutImage/upload actions, repo policy, KMS and account/Region may still deny.
23. **Why can one image work on x86 but fail on Arm?** Image manifest/platform does not include compatible architecture or binary dependencies.
24. **How do you reduce ECR cost?** Lifecycle cleanup, avoid duplicate layers/images, retention policies and replication review.
25. **How do you audit image deletion?** CloudTrail repository/image API events and controlled lifecycle policy changes.
26. **What is a multi-architecture manifest?** Manifest list/index referencing platform-specific image manifests.
27. **How to protect production tags?** Immutable tags, controlled push role, branch protection, approval and digest pinning.
28. **How to debug ECR pull from EKS?** Inspect pod events, node role, repository policy, endpoints/DNS, S3 path, KMS and image reference.
29. **Why separate build and deploy identities?** Limits blast radius; build can publish while deployment role only reads and updates deployment target.
30. **What is artifact promotion?** Moving the same validated artifact through environments instead of rebuilding each time.


---

# Consolidated source 3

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



---

# Deep engineering extension

## Image lifecycle and immutability

A container image is an immutable artifact identified by a digest, even when a mutable tag points to it. Production deployments should promote the same digest through environments rather than rebuild a nominally identical tag for each environment. Tags such as `latest` are convenient for experiments but unsafe as a deployment identity.

Use unique build tags (commit SHA/build ID), record the resulting digest, and deploy by digest. Define retention so deployed and rollback artifacts remain available while unreferenced images are cleaned up.

## Authentication and authorization

ECR has two distinct permission surfaces:
- Registry authentication for Docker/OCI clients, commonly via `aws ecr get-login-password`.
- IAM authorization for image operations such as layer upload/download and repository access.

For cross-account pulls, configure repository policy in the owning account and caller-side IAM permissions as required. For ECS/EKS, distinguish node/agent image-pull identity from application runtime identity. An application task role is not necessarily the identity used to pull its image.

## Build and supply-chain controls

A production image pipeline should:
1. Pin base images by digest where feasible.
2. Use minimal, maintained base images and multi-stage builds.
3. Avoid embedding credentials or build secrets in layers.
4. Generate SBOM/provenance where the toolchain supports it.
5. Scan images and define severity-based promotion gates.
6. Sign artifacts and verify signatures where the platform supports it.
7. Push once, record digest, promote the same digest.
8. Retain rollback versions and audit artifact access.

Scanning detects known vulnerabilities; it does not prove an image is safe. Define exception ownership, expiry and remediation SLAs.

## Repository design and lifecycle

Choose private/public repository scope deliberately. Configure image tag mutability, encryption, scanning settings and lifecycle policies. Lifecycle rules should preserve production and rollback digests; validate rule priority and count semantics before enabling deletion. Repository deletion is destructive and can break workloads that need to pull an old image during recovery.

## Runtime integration

- **ECS:** execution role commonly performs image pull and log setup; task role is for application AWS API calls.
- **EKS:** node or Fargate execution identity pulls images; Kubernetes workload identity controls application API access.
- **EC2:** Docker/container runtime needs registry credentials and a suitable role or credential helper.

Plan network access to ECR API and registry endpoints plus S3 layer delivery; private subnets may need NAT or interface/gateway endpoint architecture as supported. A login token alone does not fix missing repository permissions or network access.

## Troubleshooting runbook

1. Confirm AWS account and Region; ECR repositories are regional.
2. Verify repository URI and image tag/digest.
3. Run `aws sts get-caller-identity` from the actual builder/runtime.
4. Re-authenticate using the correct registry endpoint.
5. Distinguish authentication failure from authorization failure.
6. Inspect repository policy and caller IAM permissions.
7. For runtime pulls, identify execution/node role rather than application role.
8. Check DNS, endpoint security groups, route tables, NAT and S3 layer connectivity.
9. Confirm image architecture matches runtime architecture.
10. Check lifecycle deletion, tag immutability and whether the referenced digest still exists.

## Terraform engineering notes

Manage repositories, encryption, image scanning, tag mutability, lifecycle policies and repository policies explicitly. Keep lifecycle rules conservative and test them against representative image inventories. Avoid Terraform destroying repositories with production artifacts. Use separate repositories or clear naming/ownership boundaries for trust domains and environments.

## Production readiness checklist

- [ ] Deployments reference immutable digests, not mutable tags.
- [ ] Base images and build dependencies are pinned and maintained.
- [ ] No secrets are embedded in image layers or build args.
- [ ] Vulnerability scanning and promotion gates are defined.
- [ ] Artifact provenance/SBOM/signing are addressed in the supply-chain model.
- [ ] Repository policies and cross-account access are least-privilege.
- [ ] Runtime image-pull identity is distinct from app runtime identity.
- [ ] Private network path to registry and layer storage is tested.
- [ ] Lifecycle rules preserve active and rollback images.
- [ ] Image pull failures and scan findings are monitored.

## Official references

- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [ECR lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html)
- [ECR repository policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-policies.html)
- [ECR authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html)

