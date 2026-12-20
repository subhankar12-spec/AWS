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



---

# Advanced engineering deep dive — Kubernetes control plane, networking, identity and production operations

This section is intended as an operations and architecture chapter, not a Kubernetes command reference. EKS is a managed Kubernetes control plane integrated with AWS networking, IAM, storage, load balancing and observability. Understanding Kubernetes objects alone is insufficient to operate EKS reliably.

## 14. Control plane and worker-plane responsibilities

An EKS cluster has an AWS-managed Kubernetes control plane and customer-managed data-plane capacity. AWS operates the control-plane infrastructure, API server availability and managed control-plane components, but the customer remains responsible for workload configuration, node capacity, add-ons, networking choices, access, upgrades and application reliability.

Core components:
- API server: receives Kubernetes API requests and performs authentication/authorization admission processing.
- etcd: stores Kubernetes cluster state; managed by AWS for EKS control plane.
- Scheduler: assigns unscheduled pods to nodes based on resource requests, constraints and policies.
- Controller manager: reconciles desired state for Kubernetes resources.
- Kubelet: node agent that manages pods and reports node status.
- Container runtime: runs containers through the Kubernetes CRI.
- kube-proxy or replacement dataplane: implements Service networking behavior depending on cluster configuration.
- VPC CNI: provides pod networking using VPC addresses/ENIs by default.

Managed control plane does not mean managed application platform. Node OS, node groups, add-ons, workloads, IAM, CNI capacity, ingress and upgrades still require engineering ownership.

## 15. Kubernetes reconciliation and workload lifecycle

Kubernetes is declarative. A controller continuously compares desired state with observed state and attempts reconciliation. A Deployment creates/updates ReplicaSets; ReplicaSets maintain pod replicas; the scheduler places pods; kubelet and runtime start containers; readiness gates determine whether pods receive Service traffic.

Understand the difference:
- Deployment desired replicas versus available replicas.
- Pod phase versus container readiness.
- Liveness probe versus readiness probe versus startup probe.
- Requests versus limits.
- RollingUpdate maxSurge and maxUnavailable.
- PodDisruptionBudget versus Deployment rollout settings.
- Node readiness versus pod readiness.

A Running pod is not necessarily Ready. A Ready pod is not necessarily meeting the business SLO. Readiness should represent the ability to serve new traffic; liveness should detect a process that must restart; startup probes protect slow-starting applications from premature liveness failures.

## 16. EKS authentication and authorization layers

EKS access has multiple distinct layers:
1. AWS IAM authenticates the caller to the EKS API.
2. EKS access configuration maps or grants cluster access to IAM principals.
3. Kubernetes authorization evaluates the request through access policies and/or Kubernetes RBAC depending on the configured model.
4. Admission controllers and policy engines may further constrain object creation.
5. AWS service calls made by a pod use a separate workload identity mechanism.

Do not confuse permission to call DescribeCluster with permission to create Kubernetes Deployments. Do not confuse permission to authenticate to the cluster with Kubernetes authorization to read Secrets or modify RBAC.

Modern EKS access entries provide a managed way to associate IAM principals with cluster access and optionally Kubernetes groups or EKS access policies. Older clusters may use the aws-auth ConfigMap. Know which authentication mode the cluster uses and plan migrations carefully. Do not assume the aws-auth ConfigMap is the universal current mechanism.

Kubernetes RBAC should follow least privilege. Avoid binding broad cluster-admin to normal developer identities. Separate platform administrators, namespace operators, deployers and read-only observability roles. Treat Kubernetes Secrets as sensitive data and remember that RBAC permission to read them is highly privileged.

## 17. Node groups, capacity and scheduling

Managed node groups simplify EC2 node lifecycle integration but do not remove responsibility for instance selection, scaling, AMI updates, labels, taints, subnet capacity and workload disruption. Self-managed nodes offer more control but increase operational burden. Fargate removes node management for supported pod workloads but has different networking, storage, daemon and scheduling constraints.

Scheduling depends on:
- CPU and memory requests/limits.
- Node labels and node selectors.
- Taints and tolerations.
- Affinity and anti-affinity.
- Topology spread constraints.
- Persistent volume topology.
- PodDisruptionBudgets.
- Available pod IPs and max-pod settings.
- Node architecture and extended resources.

A pod in Pending state may be unschedulable due to insufficient CPU, memory, taints, affinity, PVC topology, pod IP limits or quota. Increasing node count blindly may not fix a topology or IP allocation constraint.

Plan node pools by workload class where necessary: system components, general application, memory-intensive, compute-intensive, GPU, spot-tolerant and isolated workloads. Avoid excessive fragmentation into many tiny node groups that complicate bin-packing and operations.

## 18. VPC CNI and pod networking

The Amazon VPC CNI allocates VPC IP addresses to pods through ENIs attached to nodes. This allows pod IPs to be routable within the VPC network, but creates a direct dependency on subnet IP capacity, instance ENI/IP limits and CNI configuration.

Understand:
- Primary ENI and secondary ENIs.
- Warm IP target and minimum IP target behavior.
- Prefix delegation and its prerequisites.
- Custom networking and ENIConfig.
- Security Groups for Pods and their constraints.
- Pod density and max-pods calculations.
- Subnet fragmentation and free IP capacity.
- CNI metrics and IPAMD logs.

Prefix delegation can improve address allocation efficiency by assigning prefixes, but subnet CIDR fragmentation and supported instance/network configuration matter. Custom networking can separate pod address pools from node addresses but adds subnet and routing complexity. Do not treat either feature as a magic fix for poor CIDR planning.

When pods cannot obtain IPs, inspect aws-node logs, CNI metrics, EC2 API errors, subnet available addresses, ENI limits and prefix allocation. Node CPU/memory can be healthy while the cluster is unable to schedule new pods because IP capacity is exhausted.

## 19. Service networking, DNS and ingress

Kubernetes Service types provide stable service discovery and traffic abstraction:
- ClusterIP: internal cluster virtual IP.
- NodePort: exposes a port on nodes.
- LoadBalancer: requests external/internal load balancer integration according to controller and annotations.
- ExternalName: DNS alias behavior, not a proxy.

CoreDNS provides cluster DNS. Diagnose DNS separately from routing and NetworkPolicy. A pod may resolve a service name but fail to connect due to endpoint readiness, security groups, routing or policy.

AWS Load Balancer Controller commonly provisions ALB for Ingress and NLB for Service resources according to configuration. Understand controller ownership, subnet discovery tags, IAM permissions, target type (instance or IP), security groups, health checks, certificates, listener rules and deletion behavior. Kubernetes Ingress is an API abstraction; it does not itself implement the load balancer.

Use Gateway API only where the chosen controller and platform support it and the team understands the API maturity and controller-specific behavior.

## 20. Storage: EBS CSI, EFS CSI and persistent data

EBS CSI provisions block volumes and integrates Kubernetes PersistentVolumes/Claims with EBS. EBS volumes are AZ-scoped and commonly support ReadWriteOnce semantics for a node attachment pattern; they are not a general shared filesystem. Pod scheduling must align with volume topology.

EFS CSI provides shared network file storage with different latency, throughput, POSIX and access-point considerations. Choose based on application filesystem semantics, performance, concurrency and cost.

Understand:
- StorageClass provisioner and parameters.
- PVC/PV binding.
- Access modes versus actual storage guarantees.
- Reclaim policy (Delete or Retain).
- Volume expansion support and filesystem growth.
- Snapshot controller and CSI snapshot integration.
- KMS encryption and IAM permissions.
- Backup/restore and application consistency.

A PVC in Pending may be caused by StorageClass, CSI controller permissions, AZ topology, quota or provisioner failure. A bound PVC does not prove the application can mount or write to it.

## 21. Workload identity: IRSA and EKS Pod Identity

Pods should not inherit broad node-role permissions. Use workload identity to grant each application the AWS permissions it needs.

IRSA uses a cluster OIDC provider and a role trust policy constrained to the service account subject and audience. EKS Pod Identity uses the Pod Identity Agent and an association between service account and IAM role. Both require correct service account configuration, role trust, permissions and node/network dependencies, but their setup and credential paths differ.

Test from inside the workload container using the AWS SDK and GetCallerIdentity. Check environment variables and credential provider precedence; static credentials in the container can override intended workload identity. Avoid broad node role permissions that let every pod access the same AWS APIs.

## 22. Cluster upgrades and add-on lifecycle

EKS version upgrades are not just changing the control-plane version. Review Kubernetes API removals, deprecated APIs, add-on compatibility, node AMI versions, CNI/CoreDNS/kube-proxy compatibility, admission webhooks, CRDs and controllers.

A safe upgrade process:
1. Inventory current cluster version, node groups, add-ons, controllers and deprecated APIs.
2. Review EKS version support and upgrade insights.
3. Test workloads and manifests against the target version.
4. Upgrade control plane according to supported version sequencing.
5. Upgrade managed add-ons and external controllers in a tested order.
6. Roll node groups using a managed rollout or blue/green node pool.
7. Validate critical workloads, DNS, networking, storage, ingress and autoscaling.
8. Monitor error budgets and roll back application changes if required; Kubernetes control-plane version rollback is not generally a simple reverse operation.
9. Remove deprecated manifests and document the next upgrade window.

Pin Helm chart and controller versions. A chart upgrade can change CRDs, admission behavior or AWS resources even when the Kubernetes manifest looks similar.

## 23. Cluster autoscaling: Cluster Autoscaler and Karpenter

Cluster Autoscaler scales node groups based on unschedulable pods and node utilization behavior. It depends on node group configuration, ASG discovery and correct resource requests. It cannot solve every scheduling constraint.

Karpenter provisions nodes based on pending pod requirements and NodePool/NodeClass configuration. It can improve flexibility and instance selection, but introduces its own API resources, disruption controls, IAM, subnet/security group discovery and upgrade requirements. Understand the installed version and API schema; examples from older Karpenter releases may be incompatible.

Do not run multiple node provisioning systems without a clear division of responsibility. Ensure disruption budgets and consolidation policies cannot evict too much capacity during peak load. Spot and consolidation require application disruption tolerance.

## 24. Observability and troubleshooting model

Collect control-plane audit/authenticator logs as required, node and container logs, CNI logs/metrics, CoreDNS metrics, kube-state metrics, application metrics and AWS service metrics. EKS control-plane logging is configurable and can incur log ingestion/storage costs.

Start incidents by classifying the layer:
- API authentication or authorization.
- Scheduling and capacity.
- Container image pull.
- CNI/IP allocation and routing.
- Service discovery/DNS.
- Ingress/load balancer.
- Storage provisioning or mount.
- Application readiness or dependency.
- Node/AMI/runtime.
- Control-plane/add-on version skew.

### Runbook — Pod remains Pending
1. Describe the pod and inspect Events.
2. Check requests/limits, node allocatable capacity and quotas.
3. Check taints/tolerations, affinity and topology spread.
4. Check PVC status and volume topology.
5. Check node group/Karpenter/Cluster Autoscaler events.
6. Check subnet free IPs and CNI allocation.
7. Verify architecture and extended resource requirements.
8. Correct the actual scheduling constraint; do not blindly raise replica or node count.

### Runbook — ImagePullBackOff
1. Inspect pod events and exact registry error.
2. Confirm image URI, digest/tag and architecture.
3. Confirm node/Fargate execution role permissions.
4. Check ECR repository policy and cross-account trust.
5. Check ECR API, registry and S3 endpoint/NAT connectivity.
6. Check DNS and endpoint security groups.
7. Confirm image manifest contains the platform architecture.

### Runbook — Service works inside pod but not through ALB
1. Check Ingress/Service events and controller logs.
2. Inspect target group target type and health.
3. Check subnet discovery tags and available IPs.
4. Verify target security groups and health-check port/path.
5. Check pod readiness and endpoint slices.
6. Confirm controller IAM permissions and listener rules.
7. Correlate ALB access logs with application logs.

### Runbook — Pods cannot obtain AWS credentials
1. Run GetCallerIdentity inside the pod.
2. Inspect service account and workload identity association.
3. Verify IRSA trust subject/audience or Pod Identity association/agent.
4. Check role permission policy and session context.
5. Check credential provider precedence for static environment credentials.
6. Inspect node and pod network access to required identity endpoints.
7. Confirm the pod is using the intended service account after rollout.

### Runbook — Node NotReady or pod network outage
1. Inspect node conditions, kubelet and container runtime.
2. Check node disk, memory and PID pressure.
3. Inspect aws-node/CNI and kube-proxy or dataplane logs.
4. Check ENI/IP capacity and subnet address availability.
5. Verify route tables, SGs and NACLs.
6. Compare affected and healthy AZ/node groups.
7. Drain/replace nodes only after understanding workload disruption and storage attachments.

## 25. Security architecture and multi-tenancy

Treat the cluster as a shared security boundary. Namespace separation alone is not strong isolation for hostile tenants. Combine IAM workload identity, Kubernetes RBAC, admission policy, network policy where supported, pod security controls, node isolation, secrets management, image provenance and runtime monitoring.

Baseline controls:
- No privileged containers unless explicitly justified.
- Drop Linux capabilities and use seccomp profiles where compatible.
- Run as non-root and use read-only root filesystem where feasible.
- Set resource requests/limits and quotas.
- Restrict hostPath, hostNetwork, hostPID and hostIPC.
- Use namespace-scoped RBAC and tightly control RoleBinding/ClusterRoleBinding.
- Keep Kubernetes Secrets encrypted at rest and tightly restricted.
- Use separate node pools or clusters for stronger isolation needs.
- Protect cluster endpoint access and audit control-plane activity.
- Restrict egress and metadata access from pods.

A cluster-admin binding is equivalent to broad control over cluster resources and may expose secrets and workload identity paths. Treat it as a privileged role, not a convenience for developers.

## 26. Terraform and GitOps engineering acceptance criteria

A complete EKS Terraform project should explicitly model:
- VPC/subnets and subnet tagging.
- EKS cluster IAM role and control-plane logging.
- Cluster endpoint access model and security groups.
- Managed node groups or a clearly selected alternative.
- Node IAM roles and scoped permissions.
- Cluster add-ons with version compatibility.
- OIDC provider if using IRSA.
- EKS Pod Identity Agent/associations if using Pod Identity.
- EBS/EFS CSI drivers and KMS permissions where required.
- AWS Load Balancer Controller identity and installation.
- Cluster autoscaler or Karpenter, not an unexplained mixture.
- Outputs for cluster name, endpoint, certificate authority data and node group identifiers without exposing secrets.

Use Terraform for infrastructure foundations and a controlled Helm/GitOps workflow for in-cluster application resources where that separation fits the platform. Avoid one giant state file with every application release and cluster resource. Plan for bootstrap dependencies: the cluster must exist before Kubernetes/Helm providers can reliably connect.

Validation should include terraform fmt/validate/plan, cluster API access, node readiness, CNI health, DNS, image pulls, workload identity, PVC provisioning, ingress health, autoscaler behavior and a rolling deployment. A successful cluster creation is only the first milestone.

## 27. Cost and capacity engineering

EKS cost includes cluster control-plane charges where applicable, EC2/Fargate compute, EBS, load balancers, NAT, data transfer, CloudWatch logs/metrics, public IPv4, endpoints and support/observability tools. Idle node capacity is often a major cost driver.

Use requests based on measured workload behavior, bin-packing, right-sized node families, Spot for tolerant workloads and scale-down controls. Do not set requests unrealistically low just to increase density; that creates node contention and noisy-neighbor incidents. Monitor pending pods, CPU/memory saturation, pod IP availability and per-namespace consumption.

## 28. Senior-level EKS design questions

- Explain the full path from kubectl apply to a pod receiving traffic.
- Why can a pod be Pending even when the cluster has free CPU?
- Explain VPC CNI IP allocation and why subnet planning is an EKS capacity decision.
- Compare managed node groups, self-managed nodes and Fargate.
- Compare IRSA and EKS Pod Identity.
- Explain IAM authentication versus Kubernetes RBAC authorization.
- How would you upgrade a production cluster with strict availability requirements?
- How do Cluster Autoscaler and Karpenter differ?
- How would you isolate workloads from different trust levels?
- Why can an ALB target be unhealthy while a pod is Ready?
- Explain EBS versus EFS for Kubernetes stateful workloads.
- How would you diagnose intermittent DNS failures in a cluster?

## 29. Production EKS readiness checklist

- Cluster access mode and IAM-to-Kubernetes authorization are documented.
- Developer and platform RBAC are least-privilege.
- Workloads use dedicated IAM identities rather than node-role inheritance.
- CNI, subnet IPs, pod density and AZ capacity are planned.
- Requests/limits, disruption budgets and topology spread are configured.
- Ingress controller, target type and health checks are understood.
- Storage classes, CSI permissions, encryption and backup are tested.
- Control-plane, node, CNI, DNS and application observability is enabled.
- Upgrade sequence and version skew are documented and tested.
- Autoscaling and disruption policies have safe boundaries.
- Admission and pod security controls match the threat model.
- Cost ownership and cleanup of unused resources are defined.


## 30. Guided AWS Console lab — inspect an EKS cluster and node group

**Objective:** Understand cluster configuration, endpoint access, add-ons and managed node group lifecycle. This lab creates billable resources; use a short-lived disposable cluster.

**Cost warning:** EKS cluster, EC2 nodes, EBS, load balancers, NAT, public IPv4 and CloudWatch logs can all incur charges. A cluster can cost money while idle. Set a reminder to delete it after the exercise.

### Console procedure
1. Open **EKS → Clusters → Add cluster → Create**. Choose a unique lab name and supported Kubernetes version. Select a cluster IAM role with the required EKS control-plane permissions.
2. Configure VPC and subnets in at least two AZs. Review cluster endpoint public/private access. For a learning account, restrict public endpoint CIDRs to a trusted source; production should prefer private access or controlled network paths.
3. Configure control-plane logging for the required log types and understand the ingestion/retention cost.
4. Create the cluster and wait until Active. Inspect cluster networking, endpoint, certificate authority and access configuration.
5. Open the cluster **Compute** tab and create a managed node group with a small instance type, private subnets where possible, and minimum/desired/maximum size kept low. Review node IAM role and disk settings.
6. Inspect **Add-ons**. Review VPC CNI, CoreDNS and kube-proxy versions and compatibility. Do not upgrade add-ons blindly.
7. Configure cluster access for a dedicated lab role using the cluster's supported access-entry mode. Avoid granting broad cluster-admin to a normal developer identity.
8. From a workstation with kubectl configured, verify cluster context, nodes and system pods. Deploy a simple non-public workload and inspect scheduling and readiness.
9. Inspect cluster events, node health, add-on status and CloudWatch control-plane logs if enabled.

### Validation and cleanup
Verify API access, node readiness, CoreDNS, CNI and workload scheduling. Confirm the intended IAM principal is authorized and an unrelated principal is not. Delete test workloads and services first, then node groups, add-ons/access entries as appropriate, and finally the EKS cluster. Remove separately created VPC/NAT/endpoints only after checking dependencies.


## 31. Terraform lab — managed EKS cluster using the community module

This example uses the widely adopted terraform-aws-modules/eks module to demonstrate the size of the EKS dependency graph without reproducing every IAM and cluster resource manually. Module inputs and defaults evolve; verify the exact pinned release's README and input schema before use. This snippet has not been executed.

~~~hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
provider "aws" {
  region = var.region
}
variable "region" {
  type    = string
  default = "us-east-1"
}
variable "cluster_name" {
  type    = string
  default = "tier1-eks-lab"
}
variable "cluster_version" {
  type        = string
  description = "A currently supported EKS Kubernetes version"
}
variable "vpc_id" {
  type = string
}
variable "private_subnet_ids" {
  type        = list(string)
  description = "Private subnets in at least two AZs"
}
variable "admin_cidrs" {
  type        = list(string)
  description = "Trusted source CIDRs for public API endpoint access, if enabled"
}
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = var.cluster_name
  cluster_version = var.cluster_version

  vpc_id     = var.vpc_id
  subnet_ids = var.private_subnet_ids

  cluster_endpoint_private_access = true
  cluster_endpoint_public_access  = true
  cluster_endpoint_public_access_cidrs = var.admin_cidrs

  enable_cluster_creator_admin_permissions = true

  eks_managed_node_groups = {
    general = {
      name           = "general"
      instance_types = ["t3.large"]
      min_size       = 1
      max_size       = 3
      desired_size   = 2
      capacity_type  = "ON_DEMAND"
    }
  }

  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}
output "cluster_name" {
  value = module.eks.cluster_name
}
output "cluster_endpoint" {
  value = module.eks.cluster_endpoint
}
output "cluster_certificate_authority_data" {
  value     = module.eks.cluster_certificate_authority_data
  sensitive = true
}
~~~

### Apply and verify

Create the VPC and private subnets first. Confirm subnet tags and IP capacity required by EKS and load balancers. Pin a currently supported EKS version and check the selected instance type is available in both AZs. Run Terraform init, fmt, validate and plan; inspect all IAM roles, security groups, endpoint access and node-group capacity before apply.

After apply, configure kubectl using the cluster name and Region. Verify API access, nodes, system pods, CNI, CoreDNS and kube-proxy. Then test a simple namespace/deployment and confirm pod networking. A successful Terraform apply does not prove the cluster's data plane is healthy.

This example intentionally leaves add-ons, workload identity, EBS/EFS CSI, AWS Load Balancer Controller, autoscaling, logging and admission policy as separate steps. Add each with explicit version and IAM review. Do not use the public endpoint setting as a production default; private access is preferred where network access can be provided.

### Cost and cleanup

EKS control-plane, EC2, EBS, NAT, load balancer, public IPv4, logs and data transfer can incur charges. Delete test workloads and load balancers, then node groups and cluster, and finally lab network resources after confirming no dependency remains.
