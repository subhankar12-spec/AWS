# AWS Tier 1 — Cross-Service Production Architecture Patterns

This document connects the individual service handbooks. Interviewers often care more about how services work together than isolated feature recall.

## 1. Production EKS platform

**Request path:** Route 53 → ALB → target group → EKS pods.

**Platform path:** GitHub Actions OIDC → STS → deployment role → ECR image → GitOps controller → EKS API.

**Workload path:** Pod service account → IRSA/Pod Identity → temporary AWS credentials → Secrets Manager/S3/KMS.

**Infrastructure:** VPC spans multiple AZs; public edge subnets host internet-facing load balancer nodes; private subnets host worker/pod capacity; VPC endpoints provide private access to ECR, S3 and required AWS APIs. EKS control plane is managed; node groups/Karpenter provide data-plane compute.

**Operations:** CloudWatch metrics/logs, CloudTrail audit, Systems Manager for node access/patching, KMS for encryption.

Interview discussion:
- Explain pod IP allocation and subnet sizing.
- Separate AWS IAM authentication from Kubernetes RBAC.
- Explain image pull identity versus pod application identity.
- Explain ALB target health versus Kubernetes readiness.
- Plan multi-AZ node/pod spread and disruption.
- Explain cluster upgrade, add-on compatibility and rollback.
- Estimate EKS, EC2, NAT, LB, EBS, logs and public IPv4 costs.

## 2. Highly available EC2 application

**Path:** Route 53 → ALB → multi-AZ target group → EC2 Auto Scaling Group.

- VPC public subnets host ALB; private subnets host instances.
- Launch template pins hardened AMI, instance type, EBS, instance profile and IMDSv2.
- ASG maintains capacity and replaces unhealthy nodes.
- Health checks reflect application readiness.
- EBS stores only appropriate persistent state; shared data uses managed storage.
- CloudWatch tracks golden signals and host saturation.
- Systems Manager handles session access and patching.
- CloudTrail audits changes; KMS encrypts volumes/logs.

Discuss AZ failure headroom, target draining, instance refresh, rollback and externalized state.

## 3. Secure S3 artifact and backup platform

- CI role pushes artifacts to private S3 or ECR.
- Bucket Block Public Access enabled; Object Ownership is bucket-owner-enforced.
- TLS and encryption enforced; SSE-KMS used when key control/audit requirements justify it.
- Versioning and lifecycle preserve recovery window.
- Replication/backup account and Object Lock used where required.
- IAM and bucket policies scope prefixes and principals.
- VPC gateway endpoint provides private S3 path where appropriate.
- CloudTrail data events are enabled for sensitive object access.
- KMS key policy and grants are reviewed separately.

Discuss lifecycle minimum duration, noncurrent version retention, asynchronous replication and tested restores.

## 4. Secure CI/CD with GitHub Actions

1. Workflow obtains GitHub OIDC token.
2. AWS STS validates provider, audience and subject.
3. CI role gets temporary credentials.
4. Build/test/scan image.
5. Push image to ECR using push-only role.
6. Capture digest and provenance.
7. Promotion workflow updates deployment config with digest.
8. Deployment role updates target environment; production protected by approval and trust claims.
9. EKS/GitOps reconciles declarative state.

Do not store long-lived AWS access keys in GitHub secrets. Separate build, artifact-promotion and environment deployment permissions where useful. Pin actions to reviewed versions/SHAs and protect branches/environments.

## 5. Centralized audit and observability

- Organization CloudTrail sends management and selected data events to protected log archive account.
- S3 archive bucket uses encryption, restrictive bucket policy, retention and immutability where required.
- CloudWatch receives application/platform metrics and operational logs.
- EventBridge/alarms route high-risk security events.
- Security role has read-only investigation access; trail administration is separated.
- KMS protects log data; key deletion and policy changes are monitored.

CloudTrail answers “which AWS API action occurred?” CloudWatch answers “how is the system behaving?” Application logs/traces answer “what happened inside the request?”

## 6. Private workload egress

Private EC2/EKS workloads may need:
- S3/DynamoDB gateway endpoints.
- Interface endpoints for ECR API/DKR, SSM, CloudWatch Logs, KMS or other supported services.
- NAT for general IPv4 internet destinations.
- Controlled egress proxy/inspection for compliance.

Do not add NAT automatically. Map actual dependencies, DNS, route tables, endpoint policies and SGs. Interface endpoints have recurring hourly/data charges; NAT has hourly/data processing charges. Compare based on traffic and availability needs.

## 7. Cross-account multi-environment model

- Separate accounts for production, non-production, security/log archive and shared services.
- IAM Identity Center for workforce access.
- Dedicated deployment roles with narrow trust.
- SCPs as guardrails, not grants.
- Central CloudTrail and security visibility.
- Cross-account KMS/S3 access designed explicitly.
- VPC connectivity through TGW/peering/VPN/Direct Connect according to topology.
- Terraform remote state and CI role boundaries.

Explain account isolation, role trust, organization guardrails, routing segmentation and audit ownership.

## 8. Universal incident investigation method

For any AWS failure, answer in this order:

1. **Impact:** Which users/workloads/Regions/accounts are affected?
2. **Time:** When did it start? What changed?
3. **Identity:** Which principal or service identity made the request?
4. **Request:** What API/protocol/action, resource and context?
5. **Path:** What network, DNS, routing and service path is used?
6. **Policy:** Which identity/resource/organization/service control applies?
7. **Health:** Which dependency is saturated, unavailable or misconfigured?
8. **Evidence:** CloudTrail, CloudWatch, service events, logs, metrics and traces.
9. **Mitigation:** Smallest reversible action that reduces user impact.
10. **Prevention:** Tests, alarms, runbooks, guardrails and ownership.

Avoid broad permission grants, disabling security controls or changing multiple layers simultaneously. Preserve evidence and validate the fix.

## 9. Architecture review prompts

- What is the failure domain?
- What happens if one AZ is unavailable?
- What is the RTO/RPO?
- What is the steady-state and peak cost?
- What is the identity of each actor?
- Where are secrets and encryption keys?
- How is access audited?
- How are deployments rolled back?
- What is the capacity limit?
- How do we test restore and disaster recovery?
- What are the operational ownership boundaries?

## References
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS EKS Best Practices](https://aws.github.io/aws-eks-best-practices/)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)