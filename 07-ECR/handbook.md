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