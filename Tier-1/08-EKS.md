# Amazon EKS — Kubernetes Platform Engineering Handbook

> Standalone guide to EKS architecture, identity, networking, compute, storage, upgrades and production operations.



---

# Consolidated source 1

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


---

# Consolidated source 2

# Amazon EKS — Interview Questions and Answers

1. **What does EKS manage?** AWS manages Kubernetes control plane availability and lifecycle; customers manage data plane/workloads and configuration.
2. **Managed node group versus self-managed?** Managed node groups automate node group lifecycle/ASG integration; self-managed nodes require more customer operations.
3. **When use Fargate?** Supported pod workloads where node management is undesirable and constraints fit; not a universal replacement for EC2 nodes.
4. **What is Karpenter?** Kubernetes node provisioning controller that selects capacity based on pending pod requirements and configured constraints.
5. **What is VPC CNI?** Plugin assigning VPC IP addresses to pod network interfaces on EC2 nodes.
6. **Why can pods fail to schedule despite free CPU?** IP exhaustion, taints, affinity, PVC topology, quota, architecture or resource requests.
7. **How do you mitigate IP exhaustion?** Plan subnet CIDRs, monitor free IPs, prefix delegation, custom networking and instance type limits.
8. **What is IRSA?** IAM Roles for Service Accounts, using OIDC web identity to map a service account to an IAM role.
9. **What is EKS Pod Identity?** EKS integration associating a service account with an IAM role using the Pod Identity Agent.
10. **Why not use node role for app access?** All workloads on node may gain broad shared permissions; workload roles isolate blast radius.
11. **IAM versus Kubernetes RBAC?** IAM authenticates AWS identities and authorizes AWS APIs/EKS access; Kubernetes RBAC authorizes Kubernetes API operations.
12. **What are EKS access entries?** Modern mechanism to associate IAM principals with cluster access and Kubernetes permissions/policies.
13. **What is aws-auth?** Legacy ConfigMap mapping IAM identities to Kubernetes users/groups in older access configurations.
14. **What is HPA?** Scales pod replicas based on resource/custom/external metrics.
15. **Cluster Autoscaler versus Karpenter?** Cluster Autoscaler adjusts configured node groups; Karpenter provisions flexible nodes from pod constraints and cloud offerings.
16. **What is a PDB?** Limits voluntary disruptions to selected pods; does not prevent involuntary failures.
17. **What is topology spread?** Scheduling constraints distribute pods across topology domains such as AZs/nodes.
18. **What is a taint/toleration?** Taint repels pods unless they tolerate it; affinity attracts/constrains placement.
19. **EBS versus EFS in EKS?** EBS is block storage typically AZ-scoped; EFS is shared file storage for supported multi-node access patterns.
20. **Why is PVC Pending?** StorageClass/provisioner, CSI IAM, topology, quota or capacity issue.
21. **What creates ALB for Ingress?** A compatible controller such as AWS Load Balancer Controller; Ingress resource alone is not a controller.
22. **Instance versus IP target mode?** Instance mode routes to node/NodePort; IP mode registers pod IPs directly where supported.
23. **How to debug ImagePullBackOff?** Pod events, image ref, node role, ECR policy, endpoint/S3 path, DNS and architecture.
24. **How to debug CrashLoopBackOff?** Previous container logs, exit code, probes, OOM, config/secret and dependency readiness.
25. **How to debug CoreDNS?** Pod readiness/logs, configmap, upstream resolver, service endpoints, network policies and VPC DNS.
26. **What are EKS control plane logs?** Optional API, audit, authenticator, controller manager and scheduler logs to CloudWatch.
27. **How do you upgrade EKS?** Review version support/deprecations, upgrade control plane, compatible add-ons and node groups in tested stages.
28. **What is secret encryption?** EKS supports envelope encryption integration; Kubernetes Secret base64 is not encryption.
29. **How do you secure pods?** Least privilege, restricted security context, admission controls, network policy, image trust and secrets governance.
30. **How do you make EKS production-ready?** Multi-AZ/IP capacity, access/RBAC, workload identity, add-on lifecycle, autoscaling, ingress, storage backup, observability, upgrades and cost controls.


---

# Consolidated source 3

# EKS — Production Scenarios and Hands-on Labs

## Scenarios
1. **Pods Pending with IP allocation failure:** Inspect VPC CNI, subnet free IPs, ENI limits, prefix delegation and node instance type.
2. **Pod can describe AWS resource but cannot list Kubernetes pods:** Separate AWS IAM permissions from EKS cluster access and Kubernetes RBAC.
3. **ImagePullBackOff in private subnet:** Check ECR API/DKR and S3 endpoints, DNS, endpoint policies, node/task identity and image digest.
4. **Service has no endpoints:** Check selectors, pod readiness, labels, ports and EndpointSlice.
5. **ALB exists but targets unhealthy:** Check target type, pod/node SG, health path/port, controller annotations and readiness.
6. **PVC stuck Pending:** Check StorageClass, EBS CSI controller IAM, topology, volume quota and node AZ.
7. **Node NotReady after AMI update:** Inspect kubelet, CNI, bootstrap, add-on compatibility, instance health and node logs.
8. **Karpenter removes too much capacity:** Review disruption budgets, consolidation policy, PDBs, node expiry and workload criticality.
9. **Upgrade breaks workloads:** Check removed APIs, add-on versions, PDB, admission webhooks, node compatibility and rollback/recovery plan.
10. **NAT bill spikes:** Inspect pod egress, image pulls, AWS API calls and missing VPC endpoints; balance endpoint hourly cost with NAT data processing.

## Labs
EKS incurs control-plane, EC2, EBS, NAT, load-balancer, public IPv4 and logging costs. For a tight budget, use local kind for Kubernetes mechanics and study AWS-specific architecture/CLI. Do not create an EKS cluster just to run every exercise.

### Lab A — Inspect cluster access
```bash
aws eks describe-cluster --name "$CLUSTER" --region "$AWS_REGION"
aws eks list-access-entries --cluster-name "$CLUSTER" --region "$AWS_REGION"
kubectl auth can-i get pods --all-namespaces
kubectl get nodes -o wide
```
Explain which commands use AWS IAM and which are Kubernetes API calls.

### Lab B — Pod scheduling diagnosis
Deploy a small pod with deliberately unrealistic requests in a local kind cluster. Inspect events and scheduler reason. Then adjust requests. Do not use production cluster for fault injection.

### Lab C — Workload identity design
Draw service account → IRSA/Pod Identity → STS/credential delivery → AWS API. Write a role policy for reading one secret. Identify trust and permissions as separate documents.

### Lab D — Storage/ingress design
Draw PVC → StorageClass → EBS CSI → AZ-bound volume and Ingress → controller → ALB → target group → pod. Mark IAM, subnet tags, SG and health-check dependencies.

### Lab E — Upgrade rehearsal
Review deprecated APIs, add-on versions, PDB and node capacity. Create a staged upgrade plan and rollback criteria without upgrading a production cluster.

Completion: explain EKS architecture, IAM/RBAC, CNI/IP, scheduling, storage, ingress, autoscaling, observability and upgrades.



---

# Deep engineering extension

## EKS request and control-plane model

An EKS cluster combines an AWS-managed Kubernetes control plane with worker capacity and AWS networking/identity integrations. A `kubectl` request is authenticated through the configured AWS/Kubernetes identity integration, authorized by Kubernetes RBAC or EKS access policies, admitted by API server controls, persisted in etcd and reconciled by controllers. AWS IAM permission to call EKS APIs (for example, describe a cluster) is not equivalent to Kubernetes permission to list pods.

Separate the control plane, node/compute, networking, workload identity, add-ons and application layers during diagnosis.

## Cluster access and authorization

Use EKS access entries and associated access policies where supported by the cluster authentication mode. Understand legacy `aws-auth` ConfigMap behavior in existing clusters. Map human and automation identities to Kubernetes groups with least privilege. Avoid giving every engineer cluster-admin.

Troubleshoot in order:
1. Confirm AWS identity using `aws sts get-caller-identity`.
2. Confirm kubeconfig cluster endpoint and Region.
3. Confirm authentication mode and access entry/mapping.
4. Inspect EKS access policy association or Kubernetes group mapping.
5. Inspect RoleBinding/ClusterRoleBinding and namespace scope.
6. Distinguish authentication failure from Kubernetes RBAC forbidden response.

## Node lifecycle and scheduling

Nodes must register, become Ready and provide allocatable CPU/memory/pods. A workload may remain Pending because of insufficient resources, taints/tolerations, node selectors, affinity, topology spread, PVC constraints, unavailable AZ capacity or IP exhaustion.

Managed node groups, self-managed nodes and Fargate have different lifecycle and customization trade-offs. Karpenter adds dynamic provisioning and requires careful NodePool/EC2NodeClass constraints, IAM, subnet/security-group discovery and disruption budgets. Do not assume all clusters use the same node lifecycle.

## VPC CNI and IP capacity

The Amazon VPC CNI allocates VPC IP addresses to pods using ENIs and secondary IP/prefix mechanisms depending on configuration and instance support. Pod density is therefore constrained by networking configuration, instance ENI/IP limits, subnet free addresses and CNI settings—not only CPU and memory.

When pods cannot start or become network reachable, inspect CNI daemonset health, IPAMD logs, ENI/IP allocation, subnet address availability, prefix delegation settings and security groups for pods where used. Plan subnet CIDRs for peak pod density, node surge and AZ failure.

## Service networking and ingress

Kubernetes Services provide stable virtual service discovery and routing. ClusterIP is internal service abstraction; NodePort exposes a port on nodes; LoadBalancer integrates with cloud load balancing. In EKS, AWS Load Balancer Controller commonly provisions ALBs for Ingress and NLBs for supported Service patterns.

Validate controller IAM, subnet discovery tags, target type, health checks, security group management and annotation behavior. Treat controller-managed resources as declarative outputs of Kubernetes manifests/GitOps; avoid unmanaged console edits.

## Workload identity

Use IRSA or EKS Pod Identity to provide pod-specific AWS permissions. Avoid granting broad application permissions to the node role. Verify service account name/namespace, role trust or association, Pod Identity Agent where required, SDK credential chain and CloudTrail caller identity from the workload.

## Storage and stateful workloads

EBS CSI provisions zonal block volumes; a volume's AZ constrains pod placement. EFS supports shared filesystem access patterns with different performance and cost characteristics. Understand StorageClass, PVC, PV, access modes, reclaim policy, snapshots and CSI driver IAM. StatefulSet does not automatically provide database backup or application consistency.

## Upgrade and add-on strategy

Plan control plane, node AMI, kubelet, add-on and workload compatibility. Read Kubernetes and EKS version-skew policies. Upgrade one environment/canary first, verify API deprecations and add-on compatibility, then roll node capacity safely. Preserve spare capacity and rollback/replace strategy. A cluster version upgrade and node replacement are related but distinct operations.

## Observability and incident response

Use control-plane logging appropriate to the security/operational requirement. Monitor API server/authentication issues, node readiness, pod restarts, Pending pods, DNS, CNI/IP allocation, ingress target health and resource saturation. Container Insights and Prometheus-based telemetry have different collection and cost characteristics.

Common diagnosis:
- **Pending:** scheduler events, requests/limits, taints, affinity, PVC, quotas and IP capacity.
- **CrashLoopBackOff:** container logs, previous logs, probes, config/secrets and OOM kills.
- **ImagePullBackOff:** ECR URI/digest, node execution identity, repository policy and network.
- **DNS failure:** CoreDNS pods, service endpoints, VPC DNS, network policy and upstream resolver.
- **Pod cannot reach AWS API:** workload identity, endpoint/NAT, DNS and IAM.
- **Service unreachable:** selectors/endpoints, target ports, security groups, CNI and load balancer health.
- **Node NotReady:** kubelet, disk/memory pressure, CNI, EC2 status and instance role.

## Terraform and GitOps boundaries

Terraform should own cluster infrastructure, IAM roles, networking, node groups and carefully selected add-ons. GitOps should own application manifests and platform configuration that are continuously reconciled. Avoid two controllers managing the same object. Use remote state, explicit provider configuration and dependency ordering; bootstrap the Kubernetes provider only after cluster endpoint and authentication are available.

## Production readiness checklist

- [ ] Cluster endpoint exposure and access authentication mode are intentional.
- [ ] Human and automation access use least privilege, not universal cluster-admin.
- [ ] Node groups/compute span AZs and have surge capacity.
- [ ] CNI IP capacity is sized for pods, nodes and AZ failure.
- [ ] Workloads use requests/limits, probes and disruption budgets appropriately.
- [ ] Workload AWS access uses IRSA/Pod Identity, not broad node role.
- [ ] Ingress controller IAM, subnet discovery and target health are monitored.
- [ ] CSI drivers, storage classes, snapshots and restore are tested.
- [ ] Control-plane, workload, node and network telemetry are available.
- [ ] Upgrade process includes compatibility, canary and rollback.
- [ ] GitOps and Terraform ownership boundaries are explicit.
- [ ] Cluster cost includes control plane, compute, EBS, load balancers, NAT, IPs and telemetry.

## Official references

- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [EKS cluster authentication](https://docs.aws.amazon.com/eks/latest/userguide/cluster-auth.html)
- [EKS access entries](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)
- [Amazon VPC CNI](https://docs.aws.amazon.com/eks/latest/userguide/managing-vpc-cni.html)
- [EKS networking](https://docs.aws.amazon.com/eks/latest/userguide/eks-networking.html)
- [EKS best practices](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html)
- [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/aws-load-balancer-controller.html)

