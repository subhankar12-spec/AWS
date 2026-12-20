# Amazon Elastic Container Registry (ECR): Image Supply-Chain Textbook

## 1. Role in a container platform

Amazon ECR is a managed container image registry. It stores OCI-compatible container images and related artefacts, controls access, supports image scanning, lifecycle policies and cross-Region/account replication. ECR is commonly used between CI build systems and runtime platforms such as ECS and EKS.

A container delivery path is:

1. Source code is checked out.
2. CI builds an image from a controlled build context.
3. Dependencies and base images are resolved.
4. The image is tested and scanned.
5. The image is tagged and pushed to ECR.
6. The deployment references an immutable digest.
7. The runtime authenticates and pulls the image.
8. Runtime policy, observability and rollback govern deployment.

A registry is not a build system and a successful image push does not prove the image is safe or deployable.

## 2. Image identity: tag and digest

A tag is a human-readable reference such as `release-2026.12.21`. Tags can be mutable unless repository settings prevent overwrites. A digest identifies the image content cryptographically and is immutable for that content.

Production deployments should use digests or enforce immutable release tags. Avoid deploying `latest` because it makes rollback and audit ambiguous.

## 3. Repositories and account strategy

Create repositories according to application ownership, trust boundary and retention needs. Separate production and non-production where policy and access boundaries justify it. Use repository policies for cross-account access and lifecycle policies for retention.

Do not create one repository per build number. Do not put unrelated applications into a shared repository if they need different permissions, retention or release controls.

## 4. Authentication and authorization

Docker clients authenticate to ECR using an authorization token obtained through AWS APIs. The token is temporary and scoped by the permissions of the principal. Use an IAM role for CI and workload identities for runtime.

Separate permissions:
- CI push role: authenticate and upload layers/manifests to approved repositories.
- Runtime pull role: retrieve images from approved repositories.
- Repository administrator: configure policies, scanning and lifecycle.
- Security auditor: inspect findings and image metadata.

Do not give runtime workloads permission to push images. Do not give build jobs broad account administration.

Typical push operations require ECR API actions such as obtaining an authorization token and repository upload/layer operations. Pull operations require image retrieval actions. Confirm exact permissions in the current ECR service authorization reference.

## 5. Image scanning and vulnerability management

ECR supports image scanning capabilities, including basic scanning and enhanced scanning integrations depending on configuration and Region. Scanning identifies known vulnerabilities in operating system and supported package components; it does not prove the image is secure.

A mature pipeline:
- Uses trusted minimal base images.
- Pins base images by digest where practical.
- Rebuilds regularly to consume security fixes.
- Scans at build/push and monitors registry findings as configured.
- Defines severity thresholds and exception expiry.
- Tracks provenance, SBOM and build metadata.
- Prevents unreviewed promotion to production.
- Re-scans or rebuilds when vulnerability intelligence changes.

Do not treat a scan with zero findings as a security certification. Application logic, secrets, malware, misconfiguration and runtime exposure require other controls.

## 6. Build security and provenance

Protect the build environment as a privileged system. A compromised CI runner can publish malicious images under trusted tags.

Controls include:
- Isolated ephemeral runners.
- Restricted OIDC role trust.
- Protected branches and reviewed workflow changes.
- Pinned actions and dependencies.
- Minimal build permissions.
- Secret isolation and short-lived credentials.
- SBOM generation and provenance attestations where supported.
- Image signing and verification in the deployment path.
- Digest-based promotion between environments.

Never bake credentials into image layers. Deleting a secret in a later Docker layer does not remove it from earlier layers. Use build secrets and rotate credentials if they were exposed.

## 7. Networking and encryption

ECR has API and Docker registry endpoints. Private workloads can use interface VPC endpoints for ECR API and Docker registry access, and commonly need an S3 gateway endpoint for image layer data retrieval. Private DNS, endpoint security groups and endpoint policies must be configured correctly.

ECR encrypts images at rest; repository encryption options and KMS key policy affect access. If using customer-managed KMS keys, ensure build and runtime principals and service integrations have the necessary cryptographic permissions.

## 8. Lifecycle and replication

Lifecycle policies expire images based on tags, age and count rules. Carefully protect release tags and rollback images. A lifecycle rule that deletes the last known-good image can make recovery impossible.

Cross-Region or cross-account replication supports distributed runtime environments and disaster recovery. Configure destination registry permissions and encryption deliberately. Replication is asynchronous; verify replication status and digest availability before deployment.

## 9. EKS/ECS integration

EKS nodes or Fargate execution identities need pull access to private images. Application pod permissions are not the same as image-pull permissions. For managed node groups, node role permissions and registry access are part of the node bootstrap/runtime path. ECS task execution roles are distinct from application task roles.

For multi-account EKS, grant the cluster's pull identity access to the source repository or replicate images into the target account. Prefer digest references in deployment manifests.

## 10. Observability and troubleshooting

### ImagePush failure

Check caller identity, ECR authorization token, repository existence, Region, push permissions, repository policy, KMS key access, image size and network connectivity.

### ImagePullBackOff in Kubernetes

Check exact image URI, tag/digest, repository Region/account, node or Fargate execution role, repository policy, VPC endpoint DNS/security groups, S3 endpoint path and KMS permissions. Inspect pod events and node logs. Do not assume the pod service account role is responsible for node-level image pull.

### Vulnerability finding not disappearing

A finding can persist until a new image is built and pushed with patched packages; changing a tag alone does not patch the image. Confirm the scanner's latest scan and image digest.

## 11. Console lab: private repository

1. Open ECR in a lab Region.
2. Create a private repository with image tag immutability enabled.
3. Enable the scanning mode supported by your account/Region and inspect scan settings.
4. Review encryption configuration.
5. Create a lifecycle policy in preview mode first.
6. Push a harmless test image from a disposable environment using a role with scoped push access.
7. Inspect the image digest and scan findings.
8. Pull the image using a separate runtime identity.
9. Confirm that the runtime identity cannot push.
10. Delete the test image and repository after verifying no workload depends on them.

## 12. CLI lab

```bash
aws ecr describe-repositories
aws ecr describe-images --repository-name app
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
docker build -t app:lab .
docker tag app:lab <account-id>.dkr.ecr.us-east-1.amazonaws.com/app:lab
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/app:lab
aws ecr describe-image-scan-findings --repository-name app --image-id imageTag=lab
```

Do not put registry passwords in shell history or logs. Use a temporary role session. Replace account, repository and tag placeholders. Use image digest from ECR as the release identity.

## 13. Terraform lab: hardened repository

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}
provider "aws" { region = "us-east-1" }

resource "aws_ecr_repository" "app" {
  name                 = "app-lab"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "AES256"
  }

  tags = { Environment = "lab", ManagedBy = "Terraform" }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Retain a bounded set of untagged images"
      selection = {
        tagStatus   = "untagged"
        countType   = "imageCountMoreThan"
        countNumber = 10
      }
      action = { type = "expire" }
    }]
  })
}

output "repository_url" { value = aws_ecr_repository.app.repository_url }
```

This example uses AES256 encryption and a deliberately conservative untagged-image rule. Review lifecycle preview and retention requirements before applying. For production, select KMS encryption if required, configure repository policies, replication, scanning and deployment digest verification. Validate the provider schema and plan.

## 14. Production controls

- Immutable release identity (digest).
- Separate push and pull roles.
- OIDC federation for CI.
- Protected build workflows and ephemeral runners.
- Trusted base image process and regular rebuilds.
- Vulnerability triage and exception expiry.
- SBOM/provenance/signature verification where adopted.
- Lifecycle rules that preserve rollback artefacts.
- Replication verified before cross-Region deployment.
- Private endpoint access where appropriate.
- Audit events and ownership metadata.

## 15. Interview questions

**Tag vs digest?** A tag is a mutable name; digest identifies immutable image content.

**Why can EKS fail to pull when the pod role has ECR permissions?** Image pull commonly uses node or Fargate execution identity before the application container starts; the pod role may not be involved.

**Why separate push and pull permissions?** It prevents runtime compromise from becoming a supply-chain publishing compromise.

**Does scanning prove security?** No. It detects known issues in supported components and must be combined with provenance, code review, runtime controls and patching.

**Why use immutable tags?** To prevent accidental or malicious replacement of a release reference; digest pinning is stronger for deployment identity.

## 16. Completion criteria

You can explain image push/pull identity, use immutable digests, troubleshoot EKS pull errors, design lifecycle/replication, and protect the build-to-runtime supply chain.

## 17. Official references

- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [ECR authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html)
- [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html)
- [PrivateLink for ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)
- [Terraform ECR resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository)
