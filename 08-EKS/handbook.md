# Amazon EKS — Production Engineering Handbook

## 1. EKS architecture

Amazon Elastic Kubernetes Service is a managed Kubernetes control plane integrated with AWS networking, identity, compute, load balancing and storage. AWS operates the control plane; customers remain responsible for worker compute, workload configuration, add-ons, networking choices, access, security and application reliability.

Core components:
- EKS control plane: API server, etcd and control-plane components managed by AWS.
- Data plane: managed node groups, self-managed nodes, Fargate or supported automated compute modes.
- VPC networking: ENIs, subnets, security groups and pod IP allocation.
- IAM integration: AWS API identity and EKS cluster access.
- Kubernetes RBAC: authorization for Kubernetes API operations.
- Add-ons/controllers: VPC CNI, CoreDNS, kube-proxy, EBS CSI, AWS Load Balancer Controller, metrics and observability.

A successful `eks:DescribeCluster` call does not imply permission to list pods. AWS API authorization and Kubernetes API authorization are distinct.

## 2. Cluster and node lifecycle

Choose Kubernetes version based on supported EKS versions, add-on compatibility, application readiness and upgrade windows. EKS control plane upgrades and node upgrades are separate operations. Plan add-on versions and deprecated API removal before upgrading.

Managed node groups simplify node lifecycle and integrate with ASG. Self-managed nodes provide control but increase operational burden. Fargate removes node management for supported pod profiles but has constraints and different networking/storage/daemonset behavior. Karpenter provisions nodes based on pod scheduling demand and instance flexibility; it requires careful disruption, limits and NodePool/NodeClass configuration.

## 3. Networking and VPC CNI

The Amazon VPC CNI assigns VPC IP addresses to pods on EC2 nodes using ENIs and secondary IPs/prefixes. Pod IP capacity is constrained by subnet free IPs, ENI/IP limits, instance type and CNI configuration. Cluster scale can fail due to IP exhaustion even when CPU/memory remain available.

Important topics:
- Pod IP allocation and warm pools.
- Prefix delegation where supported.
- Custom networking and secondary CIDRs.
- Security groups for pods where supported.
- Network policy implementation and enforcement.
- Node/pod subnet separation and route design.
- DNS through CoreDNS and VPC resolver.
- IPv4/IPv6 cluster planning.

Do not assume Kubernetes NetworkPolicy is enforced simply because a policy object exists; confirm an enforcing implementation is installed and configured.

## 4. IAM and cluster access

Use EKS access entries and access policies for modern cluster access where supported. Legacy aws-auth ConfigMap mappings may exist in older clusters or migration configurations. Map AWS identities to Kubernetes groups intentionally and bind least-privilege Kubernetes Roles/ClusterRoles.

For workload access to AWS services, use IRSA or EKS Pod Identity. Avoid relying on broad node-role permissions for all pods. Separate cluster admin, platform operator, deployer, read-only and workload identities.

## 5. Compute and scheduling

Kubernetes scheduler considers requests, node allocatable resources, taints/tolerations, affinity/anti-affinity, topology spread, volumes, architecture and constraints. Resource requests influence scheduling; limits constrain runtime resource consumption.

Design:
- Node pools by workload class/security boundary.
- Taints for specialized nodes.
- Labels and affinity for placement.
- Topology spread for AZ resilience.
- PodDisruptionBudgets for voluntary disruption protection.
- Priority classes for critical workloads.
- Requests/limits based on measured behavior.

A PDB does not prevent every disruption (for example, involuntary node failure). It influences supported voluntary eviction workflows.

## 6. Storage

EBS CSI provisions block volumes through StorageClasses and PVCs. EBS volumes are AZ-scoped; pod rescheduling across AZs may be constrained by volume topology. EFS CSI provides shared file storage where appropriate. Fargate and storage driver support must be checked for selected mode.

Understand PV/PVC lifecycle, reclaim policy, snapshots, volume expansion, access modes and application consistency. Kubernetes volume snapshot objects depend on snapshot controller/driver support. StatefulSet identity does not replace backup.

## 7. Ingress and load balancing

AWS Load Balancer Controller provisions ALBs for Ingress and NLBs for supported Service patterns. Choose instance target mode versus IP target mode based on networking and architecture. Configure subnet discovery, controller IAM, health checks, SGs, TLS certificates and target draining.

Ingress is an API abstraction; the controller implements it. An Ingress object alone does not create an ALB unless a compatible controller is installed and healthy.

## 8. Autoscaling

- HPA scales pod replicas based on resource/custom metrics.
- Cluster Autoscaler adjusts node groups based on unschedulable pods and node group configuration.
- Karpenter provisions capacity based on scheduling constraints and available offerings.
- VPA recommendations/adjustments affect resource requests depending on mode and policy.

Do not scale nodes and pods without considering request sizing, disruption, startup time, quota and downstream capacity. Avoid running Cluster Autoscaler and Karpenter against overlapping node capacity in an uncontrolled way.

## 9. Add-ons and platform management

Manage CoreDNS, kube-proxy, VPC CNI, EBS CSI and observability components with version compatibility and ownership clear. EKS managed add-ons simplify lifecycle but still require configuration and version planning. Avoid unmanaged manual edits that conflict with add-on management.

Use GitOps for declarative application/platform configuration. Separate cluster bootstrap from in-cluster workload reconciliation. Protect production from accidental prune or deletion; review sync waves, health checks, secrets and promotion strategy.

## 10. Security

- Private API endpoint or restricted public endpoint as appropriate.
- Least-privilege cluster access and IAM roles.
- IRSA/Pod Identity for workload access.
- Network policies with verified enforcement.
- Pod security standards/admission controls.
- Non-root, read-only root filesystem and dropped capabilities where compatible.
- Image scanning/signing and digest pinning.
- Secrets encryption and external secret management.
- Audit logs and workload observability.
- Node patching and supported AMI lifecycle.
- Restrict metadata access and hostPath/privileged workloads.

Kubernetes secrets are base64-encoded objects, not inherently encrypted by base64. Enable EKS secret encryption configuration where required and manage key policy/rotation.

## 11. Observability and troubleshooting

Collect control-plane logs as needed (API, audit, authenticator, controller manager, scheduler), node/system logs, pod logs, metrics and traces. Correlate Kubernetes events with AWS service events.

Troubleshooting map:
- Pending: requests, taints, affinity, quota, node capacity, PVC topology.
- ImagePullBackOff: image ref, ECR IAM, network endpoints, DNS, architecture.
- CrashLoopBackOff: process exit, probes, config, secrets, OOM, dependencies.
- Service unreachable: endpoints, selectors, kube-proxy/CNI, SG/NetworkPolicy, target health.
- DNS failure: CoreDNS pods/config, upstream resolver, network policy and VPC DNS.
- PVC Pending: StorageClass, CSI driver, IAM, AZ topology, quota.
- Node NotReady: kubelet, CNI, disk/memory pressure, IAM, network and instance health.
- Pod IP exhaustion: subnet, ENI, prefix delegation and instance limits.

## 12. Upgrade and disaster recovery

Upgrade control plane, add-ons and nodes in a supported sequence. Review deprecated APIs, PDBs, capacity, custom controllers and CNI compatibility. Use canary node groups or staged Karpenter migration where appropriate.

Back up cluster state and persistent data according to recovery objectives. Rebuilding a cluster from GitOps is not a backup of stateful application data. Test restore of volumes, databases, secrets and external dependencies. Define control-plane/Region recovery strategy.

## 13. Cost engineering

EKS control plane charges, EC2/Fargate compute, EBS, NAT, load balancers, public IPv4, logs, data transfer and support tooling all contribute. NAT and load balancers can dominate small clusters. Use right-sized node pools, Karpenter consolidation with disruption budgets, spot for fault-tolerant work, endpoint strategy and log retention. Avoid leaving idle clusters running.

## 14. Production checklist

- Supported Kubernetes version and tested upgrade path.
- Multi-AZ capacity and pod IP headroom.
- Private/restricted API endpoint.
- IAM access entries and RBAC least privilege.
- IRSA/Pod Identity workload roles.
- Managed add-ons pinned/managed.
- CNI/CoreDNS health and capacity monitoring.
- Requests/limits, PDBs and topology spread.
- Storage backups and tested restores.
- Ingress health, TLS and target SGs.
- GitOps with protected promotion/prune controls.
- Audit, metrics, logs and alerting.
- Node and image security lifecycle.
- Cost budgets and cleanup.

## Official references
- [EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [EKS best practices](https://aws.github.io/aws-eks-best-practices/)
- [VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [EKS access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)
- [EKS upgrades](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)