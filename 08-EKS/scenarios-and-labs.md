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