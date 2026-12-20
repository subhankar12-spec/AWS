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