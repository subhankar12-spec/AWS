# Amazon Elastic Kubernetes Service (EKS): Kubernetes Platform Engineering Textbook

> **Audience:** DevOps and platform engineers responsible for running production Kubernetes on AWS. This chapter connects Kubernetes concepts to AWS networking, IAM, compute, storage, security, operations and cost.

## 1. What EKS manages—and what it does not

Amazon EKS is a managed Kubernetes control plane. AWS operates the Kubernetes API server and etcd control-plane infrastructure across multiple Availability Zones. The customer remains responsible for worker compute, VPC networking, IAM integration, add-ons, workloads, policies, observability, upgrades and operational readiness.

A production EKS platform has several interacting layers:

1. AWS account, VPC, subnets, routes and security controls.
2. EKS cluster control plane and API endpoint.
3. Cluster authentication and Kubernetes authorization.
4. Worker compute: managed node groups, self-managed nodes, Fargate or supported alternatives.
5. Pod networking through the Amazon VPC CNI or another supported network implementation.
6. Core cluster add-ons: VPC CNI, CoreDNS and kube-proxy, plus EBS CSI and observability components as needed.
7. Workload identity and secrets integration.
8. Scheduling, autoscaling, ingress, storage and policy enforcement.
9. CI/CD, GitOps, backup, upgrade and incident response.

EKS does not remove Kubernetes complexity. It changes who operates the control plane and how AWS identity/networking services integrate with the cluster.

## 2. Kubernetes architecture refresher

### 2.1 Control plane

The Kubernetes API server is the entry point for cluster operations. It authenticates requests, invokes authorization, admission and validation, then persists desired state through the control-plane datastore. Controllers reconcile actual state toward desired state. The scheduler assigns unscheduled pods to nodes. Kubelet on each node ensures assigned pods run.

EKS hosts the managed control plane. Customers interact through the Kubernetes API endpoint and AWS EKS APIs. Control-plane logging can be enabled for API, audit, authenticator, controller manager and scheduler logs where supported.

### 2.2 Desired state and reconciliation

A Deployment declares the desired number and template of Pods. The Deployment controller manages ReplicaSets; the ReplicaSet controller creates or removes Pods. The scheduler assigns Pods to nodes. Kubelet and the container runtime start containers. Readiness probes determine when Pods should receive Service traffic.

This is asynchronous reconciliation, not a synchronous command that guarantees an application is immediately ready. A successful `kubectl apply` means the API accepted desired state, not that the application is healthy.

### 2.3 EKS control plane vs data plane

Control plane availability and node/pod availability are separate. A cluster can have a healthy API endpoint while all worker nodes are unavailable. Conversely, existing workloads may continue serving while the API endpoint is temporarily unreachable, depending on the workload and failure.

## 3. Cluster creation and endpoint access

An EKS cluster is associated with a VPC and subnets for control-plane network interfaces. The Kubernetes API endpoint can be public, private or both. Restrict public endpoint CIDRs where public access is enabled. Private endpoint access is generally preferred for internal platform operations, but requires network reachability from administrators and automation.

Plan:
- VPC CIDR and subnet layout.
- Control-plane subnet selection across AZs.
- Node subnet selection and IP capacity.
- API endpoint access mode and CIDR restrictions.
- Cluster security group and node security groups.
- Private endpoint access for CI, administrators and automation.
- VPC endpoints for required AWS APIs in private environments.

A private-only cluster endpoint is not accessible from a laptop on the public internet without VPN, Direct Connect, a bastion/management network or another approved path.

## 4. Authentication and authorization

### 4.1 AWS IAM authentication

IAM authenticates AWS identities to the EKS API. The AWS CLI can generate a token for a cluster using `aws eks get-token`. The identity must be recognised by the cluster's access configuration.

### 4.2 EKS access entries and legacy aws-auth

EKS access entries provide a modern way to associate IAM principals with cluster access and Kubernetes permissions. Depending on cluster authentication mode and migration state, the legacy `aws-auth` ConfigMap may also be relevant. Understand the cluster's configured authentication mode before changing access.

Do not blindly delete or rewrite `aws-auth` in an established cluster. A mistaken access change can lock operators out.

### 4.3 Kubernetes RBAC

Authentication identifies the user/group. Kubernetes RBAC determines which API operations that identity can perform through Roles, ClusterRoles, RoleBindings and ClusterRoleBindings.

Use namespace-scoped roles for application teams where possible. Cluster-admin should be rare, time-bounded and audited. AWS IAM permission to describe an EKS cluster is not the same as Kubernetes permission to list pods.

### 4.4 Access design

Separate:
- Platform administrators.
- Read-only cluster observers.
- Namespace/application operators.
- CI/CD deployment identities.
- Break-glass administrators.

Use IAM Identity Center or federation for humans, dedicated roles for automation and auditable access entries. Avoid mapping a broad IAM principal to Kubernetes system:masters for convenience.

## 5. Worker compute and node lifecycle

### 5.1 Managed node groups

Managed node groups use EC2 Auto Scaling infrastructure managed through EKS. AWS manages parts of node group lifecycle, but customers still choose AMIs, instance types, scaling bounds, subnets, labels, taints and update strategy.

Use managed node groups for common EC2-backed workloads when their lifecycle model fits. Keep node groups separated by workload requirements: general purpose, memory intensive, GPU, Spot, system-critical or isolated workloads.

### 5.2 Self-managed nodes

Self-managed nodes provide more control over launch and lifecycle but increase operational burden. The platform team owns more of the bootstrap, ASG, update and compatibility path.

### 5.3 Fargate

Fargate runs selected Pods on serverless compute without customer-managed worker nodes. It has profile, networking, storage, daemon and workload compatibility constraints. It is not a drop-in replacement for every DaemonSet-heavy or privileged workload.

### 5.4 Node bootstrap

Node bootstrap configures kubelet, cluster connectivity, networking and node registration. Common failures include incorrect bootstrap configuration, IAM permissions, API endpoint reachability, DNS, CNI startup, AMI/Kubernetes version mismatch and insufficient subnet IPs.

### 5.5 Node groups and disruption

Use PodDisruptionBudgets for availability-sensitive workloads, but understand their limits: they influence voluntary disruption and do not protect against every involuntary failure. Ensure sufficient spare capacity during rolling node updates. Drain nodes with awareness of local storage, DaemonSets, PDBs and long-running jobs.

## 6. Amazon VPC CNI and pod networking

### 6.1 How pod IP assignment works

The Amazon VPC CNI integrates Kubernetes pod networking with VPC ENIs and IP addresses. In common configurations, Pods receive VPC-routable addresses. This makes pod IP capacity a VPC subnet planning concern.

The CNI allocates secondary IPs or prefixes to node ENIs based on configuration and instance capabilities. Pod density is constrained by instance ENI/IP limits, subnet free addresses, CNI settings and kubelet limits.

### 6.2 Prefix delegation

Prefix delegation can allocate address prefixes to ENIs and improve IP assignment efficiency on supported instance types/configurations. It does not remove the need for adequate subnet CIDR capacity. Validate compatibility and rollout carefully.

### 6.3 Custom networking and secondary CIDRs

For large clusters, consider secondary VPC CIDRs, dedicated pod subnets or custom networking to separate pod address capacity from node addresses. This adds routing and security design complexity. Plan IP utilisation before the cluster reaches exhaustion.

### 6.4 CNI troubleshooting

When Pods remain in ContainerCreating or report IP allocation errors:
1. Inspect Pod events.
2. Inspect aws-node DaemonSet status and logs.
3. Check node IAM permissions and CNI version.
4. Check subnet free IP addresses.
5. Inspect ENI and prefix allocation.
6. Check instance type ENI/IP limits.
7. Review custom networking and warm IP target settings.
8. Confirm route and security group behaviour.

Do not scale nodes blindly if the real problem is subnet exhaustion.

## 7. Cluster add-ons

### 7.1 VPC CNI

Provides pod networking and IP allocation. Keep version compatibility aligned with the EKS/Kubernetes version and follow a tested upgrade sequence.

### 7.2 CoreDNS

Provides in-cluster DNS. Failures can cause service discovery and external name resolution problems even when pod networking appears healthy. Monitor replica count, resource pressure, scheduling and upstream resolver behaviour.

### 7.3 kube-proxy

Implements Kubernetes Service networking rules on nodes. Version and configuration must be compatible with the cluster version and chosen networking mode.

### 7.4 EBS CSI driver

Provides dynamic EBS volume provisioning and attachment. It needs appropriate IAM permissions and compatible storage classes. EBS volumes are AZ-scoped, so a Pod may be constrained to the AZ where its volume exists.

Manage add-ons deliberately: choose EKS-managed add-ons or a controlled platform deployment approach, avoid unmanaged version drift and verify health after upgrades.

## 8. Scheduling and workload reliability

The scheduler considers resource requests, node allocatable capacity, taints/tolerations, affinity/anti-affinity, topology spread, volume constraints and other scheduling rules.

Important concepts:
- **Requests:** scheduler reservation and resource accounting.
- **Limits:** runtime ceilings; CPU limits can throttle and memory limits can cause OOM kills.
- **Readiness probe:** whether a Pod should receive traffic.
- **Liveness probe:** whether the container should be restarted.
- **Startup probe:** protects slow-starting applications from premature liveness failure.
- **PDB:** limits voluntary disruption.
- **Topology spread:** distributes replicas across failure domains.
- **Taints/tolerations:** reserve or repel nodes for specific workloads.

A Pending Pod is a scheduling symptom. Inspect `kubectl describe pod` events before changing node count. Common causes include insufficient CPU/memory, taints, node selectors, affinity, PVC binding, IP constraints and quota.

## 9. Workload identity: IRSA and EKS Pod Identity

Do not grant every Pod the node IAM role. Use workload-specific identities.

### 9.1 IRSA

IAM Roles for Service Accounts uses the cluster's OIDC issuer and a Kubernetes service account to assume an IAM role through web identity. The role trust policy should restrict the OIDC provider, audience and exact service-account subject.

### 9.2 EKS Pod Identity

EKS Pod Identity uses an agent on nodes and an association between a Kubernetes namespace/service account and an IAM role. It provides a different operational model from IRSA and has version/region/service support considerations.

### 9.3 Choosing and securing workload identity

Choose the mechanism based on cluster compatibility, operational preference and service support. Keep roles narrow, separate environments, prevent service-account reuse across trust boundaries and monitor role assumptions. Never put static AWS keys in Kubernetes Secrets as a default identity solution.

## 10. Secrets and encryption

Kubernetes Secrets are base64-encoded objects, not encrypted merely because they are base64. Enable EKS envelope encryption with KMS where appropriate and restrict API access. Consider Secrets Manager or Parameter Store integration for external secret lifecycle and rotation.

Protect:
- KMS key policy and grants.
- Kubernetes RBAC on Secrets.
- External secret controller permissions.
- Secret delivery to pods.
- Rotation and application reload behaviour.
- Audit logging and accidental exposure through environment dumps.

Do not print secret values in CI logs, pod logs or diagnostic bundles.

## 11. Storage

EBS CSI provides block volumes for workloads that need persistent block storage. EFS can provide shared file storage across instances/AZs depending on architecture. FSx options serve specialised file-system requirements.

Storage design:
- Choose access mode and performance requirements.
- Understand AZ affinity of EBS volumes.
- Define StorageClasses and reclaim policies.
- Use snapshots and tested restore processes.
- Protect PVC/PV lifecycle during Helm/GitOps changes.
- Monitor volume capacity, IOPS and throughput.

A PVC being Bound does not prove the application can mount or use the filesystem correctly.

## 12. Ingress and service exposure

Kubernetes Service types and Ingress/Gateway resources have different roles. AWS Load Balancer Controller can provision ALBs for Ingress and NLBs for supported Service patterns. Controller identity, subnet tags, security groups, target type and health checks must be configured.

For production:
- Use private/internal load balancers for internal services.
- Use TLS and certificate management.
- Restrict target ingress.
- Set health checks to readiness endpoints.
- Manage DNS and external-dns permissions carefully.
- Use WAF/rate limits where appropriate.
- Avoid exposing NodePorts or cluster endpoints unnecessarily.

## 13. Autoscaling layers

Kubernetes has multiple scaling mechanisms:
- **Horizontal Pod Autoscaler (HPA):** adjusts Pod replica count based on metrics.
- **Vertical Pod Autoscaler (VPA):** recommends or adjusts resource requests depending on mode.
- **Cluster Autoscaler:** adjusts node group capacity based on unschedulable Pods and supported ASG/node group configuration.
- **Karpenter:** provisions and consolidates compute based on workload demand with its own provider and version-specific model.

HPA does not create node capacity. Cluster Autoscaler does not fix incorrect resource requests or impossible scheduling constraints. Karpenter and Cluster Autoscaler should not be deployed to manage the same capacity pools without a deliberate coexistence design.

Scaling needs metrics-server or another metrics source, realistic requests and sufficient subnet IPs. Watch for scale-up delays, node bootstrap, image pull latency and scale-down disruption.

## 14. Security architecture

A production cluster should implement:
- Private API endpoint or tightly restricted public endpoint.
- Least-privilege IAM and Kubernetes RBAC.
- Dedicated workload identities.
- Restricted node role and IMDS access.
- Network policies where supported by the chosen CNI/configuration.
- Pod Security Standards or admission controls.
- Image provenance, scanning and digest pinning.
- Secrets encryption and restricted access.
- Audit/control-plane logging.
- Node patching and supported AMIs.
- Runtime detection and incident response.
- Namespace/resource quotas and limit ranges.

Security is layered. Kubernetes NetworkPolicy does not replace AWS security groups, route tables or IAM.

## 15. Observability

Monitor at four levels:

1. **AWS control plane:** EKS API availability, audit/authenticator logs, cluster changes.
2. **Nodes:** CPU/memory/disk pressure, kubelet, container runtime, node readiness.
3. **Kubernetes objects:** deployments, replicas, Pending Pods, restarts, events, PVCs and PDBs.
4. **Applications:** request rate, latency, errors, saturation, traces and business metrics.

CloudWatch Container Insights, Prometheus-compatible monitoring, Fluent Bit/log pipelines and OpenTelemetry are common options. Avoid collecting every high-cardinality label without a cost and retention plan.

## 16. Upgrades and lifecycle management

EKS upgrades involve Kubernetes version, control plane, node AMIs, add-ons and deprecated APIs. Upgrade in a supported sequence:
1. Review EKS version support and release notes.
2. Scan manifests and charts for removed APIs.
3. Upgrade control plane in a non-production cluster.
4. Upgrade add-ons to compatible versions.
5. Roll node groups with capacity and PDB planning.
6. Validate networking, DNS, storage and ingress.
7. Run application smoke tests.
8. Observe errors and rollback/mitigate where possible.

Control plane and data plane versions may temporarily differ within supported skew rules. Do not assume a node AMI upgrade automatically upgrades Kubernetes components or add-ons.

## 17. Backup and disaster recovery

Back up application data and cluster configuration separately. Kubernetes manifests can be recreated from GitOps, but persistent data needs a storage-aware backup. EBS snapshots, EFS backup and application-consistent backup procedures serve different needs.

A recovery plan should specify:
- Cluster recreation automation.
- VPC/IAM prerequisites.
- Add-on and node bootstrap order.
- Secret recovery and KMS access.
- Persistent volume restore.
- DNS and ingress cutover.
- RTO/RPO targets and regular restore exercises.

A cluster snapshot or manifest export alone is not a complete disaster recovery strategy.

## 18. Console lab: inspect an EKS cluster

This lab is observational and avoids creating billable infrastructure.

1. Open EKS Console and select a lab cluster.
2. Inspect Kubernetes version, endpoint access and VPC/subnet configuration.
3. Inspect cluster access entries and authentication mode.
4. Inspect managed node groups, instance types, subnets and scaling bounds.
5. Inspect add-on versions and health.
6. Inspect control-plane logging configuration.
7. In an authorised terminal, run `kubectl get nodes -o wide`, `kubectl get pods -A` and `kubectl get events -A --sort-by=.lastTimestamp`.
8. Inspect VPC CNI and CoreDNS DaemonSets/Deployments.
9. Review node and pod subnet IP availability.
10. Do not change production access entries, versions or node capacity during this exercise.

## 19. CLI troubleshooting lab

```bash
aws eks describe-cluster --name <cluster-name>
aws eks list-access-entries --cluster-name <cluster-name>
aws eks list-nodegroups --cluster-name <cluster-name>
aws eks describe-addon --cluster-name <cluster-name> --addon-name vpc-cni

kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl describe pod <pod-name> -n <namespace>
kubectl describe node <node-name>
kubectl logs -n kube-system daemonset/aws-node
kubectl logs -n kube-system deployment/coredns
```

Use the correct resource names and namespace. Do not dump secret objects or credentials into terminal logs.

## 20. Terraform lab: managed EKS cluster

A full EKS cluster creates billable control-plane and worker resources. This example illustrates a common module interface, not a zero-cost lab. Pin the module version, provider versions and dependency lock file. Check the module's current inputs and outputs before use.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.59, < 7.0" }
  }
}
provider "aws" { region = "us-east-1" }

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "21.30.2"

  name               = "platform-lab"
  kubernetes_version = "1.37"

  endpoint_public_access  = true
  endpoint_private_access = true
  enable_cluster_creator_admin_permissions = true

  vpc_id     = var.vpc_id
  subnet_ids = var.private_subnet_ids

  eks_managed_node_groups = {
    general = {
      instance_types = ["t3.medium"]
      min_size       = 1
      max_size       = 2
      desired_size   = 1
    }
  }

  enable_irsa = true

  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}

variable "vpc_id" { type = string }
variable "private_subnet_ids" { type = list(string) }
```

This example uses the current EKS-supported Kubernetes 1.37 version and terraform-aws-modules/eks 21.30.2 with AWS provider >= 6.59. Confirm version availability and module requirements in your target Region before applying. Public endpoint access is enabled here only to simplify a disposable lab; production should prefer private access or restrict public CIDRs. This code is not a complete production cluster module: it omits full logging, KMS, access-entry, add-on, security, network and cost controls.

Before applying, inspect module documentation, format, validate and plan. Budget for EKS control plane, EC2, EBS, load balancers, NAT, endpoints, data transfer and logging. Destroy all lab resources after the exercise.

## 21. Production readiness checklist

- Supported Kubernetes version and upgrade calendar.
- Private/restricted API endpoint.
- Access entries and RBAC reviewed.
- Node groups span required AZs.
- VPC CIDR and pod IP capacity modelled.
- CNI/CoreDNS/kube-proxy/CSI versions managed.
- Workload identity implemented.
- Pod requests/limits and disruption policies defined.
- Ingress TLS and security group boundaries reviewed.
- Secrets and KMS policy protected.
- Image digests and supply-chain controls enforced.
- Logs, metrics, traces and alerts operational.
- Backup and restore tested.
- Node refresh and cluster upgrade rehearsed.
- Autoscaling and quotas validated.
- Cost allocation and idle capacity monitored.

## 22. Interview and design questions

**What does EKS manage?** The Kubernetes control plane; customers still manage data-plane compute, networking configuration, IAM integration, add-ons and workloads.

**Why can a Pod be Pending?** Insufficient resources, taints, affinity, PVC constraints, IP capacity, quotas or scheduling rules. Inspect events first.

**Why is a node Ready but Pods cannot get IPs?** VPC CNI, subnet exhaustion, ENI/IP limits or prefix delegation may be failing.

**IRSA vs Pod Identity?** Both provide workload-specific IAM roles but use different AWS integrations and operational prerequisites. Select based on supported versions and platform design.

**Why can ECR pulls fail before the app starts?** Image pulling uses node/Fargate execution identity and network path, not necessarily the application pod's role.

**What is the difference between HPA and Cluster Autoscaler?** HPA changes Pod replicas; Cluster Autoscaler changes node capacity to fit unschedulable Pods.

**How do you upgrade safely?** Review API deprecations, upgrade control plane, add-ons and nodes in a tested sequence, preserve capacity and validate applications.

**Does a PDB guarantee availability?** No. It constrains voluntary disruption and cannot prevent all failures.

## 23. Completion criteria

You can explain the EKS control/data plane split, diagnose access and networking failures, design workload identity, reason about scheduling and IP capacity, operate add-ons, upgrade clusters and build a safe recovery plan.

## 24. Official references

- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [EKS cluster access](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)
- [Amazon VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)
- [EKS workload identity](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html)
- [EKS best practices](https://aws.github.io/aws-eks-best-practices/)
- [Terraform EKS module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)
