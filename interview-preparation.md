# AWS Tier 1 — Interview Preparation Framework

## 1. What a strong 5-year DevOps answer sounds like

Avoid stopping at definitions. Structure answers as:

1. **Purpose:** What problem does the service solve?
2. **Mechanism:** How does the request/control/data flow work?
3. **Architecture:** Where does it sit and what does it integrate with?
4. **Security:** Which identity, policies, network boundaries and encryption controls apply?
5. **Reliability:** What fails, how is it detected, and how is recovery achieved?
6. **Operations:** What metrics, logs, commands and runbooks are used?
7. **Trade-offs:** What are cost, complexity, availability and security implications?

Use a concrete example from a production-like environment, but do not claim hands-on experience you do not have.

## 2. Common cross-service questions

### Networking
- Trace a request from internet client to private EC2/EKS target.
- Difference between route, SG, NACL, endpoint policy and IAM.
- Debug DNS resolves but connection times out.
- Design private subnet access to S3/ECR/SSM without NAT.
- Explain VPC peering versus Transit Gateway.

### Identity and security
- Explain role trust versus permissions policy.
- Design GitHub OIDC to AWS.
- Explain IRSA versus Pod Identity.
- Debug AccessDenied with SCP, boundary, resource policy and KMS.
- Explain key admin versus key user and envelope encryption.

### Compute and containers
- Design HA EC2 with ASG and ALB.
- Explain launch template and instance refresh.
- Debug ImagePullBackOff and pod Pending.
- Explain pod IP allocation and EKS VPC CNI.
- Design rolling deployment with health checks and rollback.

### Storage and data
- S3 ListBucket versus GetObject.
- SSE-S3 versus SSE-KMS.
- Versioning versus replication versus backup.
- EBS versus EFS and AZ topology.
- Explain snapshot consistency and restore testing.

### Observability and operations
- CloudWatch versus CloudTrail.
- Build SLO-based alarms and dashboards.
- Debug missing metrics/logs.
- Design centralized audit.
- Use Systems Manager instead of SSH bastions.
- Plan patch rings and fleet recovery.

## 3. Troubleshooting answer format

When given an incident, do not jump straight to a fix.

**Example: EKS pod cannot read an S3 object**

1. Identify exact pod, service account, cluster and namespace.
2. Confirm workload identity method (IRSA or Pod Identity).
3. Verify caller identity from workload using safe identity checks.
4. Confirm action is GetObject and identify exact object ARN.
5. Inspect role trust and permissions.
6. Inspect bucket policy, endpoint policy, SCP/boundary and KMS key policy if SSE-KMS.
7. Check DNS/network path to S3 endpoint.
8. Correlate CloudTrail and pod logs.
9. Make narrow policy/config fix and retest.
10. Add regression test/alert/runbook.

## 4. High-value commands

### Identity
```bash
aws sts get-caller-identity
aws iam get-role --role-name "$ROLE"
```

### VPC
```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-security-groups
aws ec2 describe-network-acls
```

### EC2 and Auto Scaling
```bash
aws ec2 describe-instances
aws ec2 describe-instance-status --include-all-instances
aws autoscaling describe-auto-scaling-groups
aws autoscaling describe-scaling-activities --auto-scaling-group-name "$ASG"
```

### S3 and ECR
```bash
aws s3api get-bucket-encryption --bucket "$BUCKET"
aws s3api get-public-access-block --bucket "$BUCKET"
aws ecr describe-images --repository-name "$REPOSITORY"
```

### EKS
```bash
aws eks describe-cluster --name "$CLUSTER"
kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
kubectl auth can-i get pods --all-namespaces
```

### Observability and audit
```bash
aws cloudwatch describe-alarms
aws cloudtrail lookup-events --max-results 20
```

### Systems Manager and KMS
```bash
aws ssm describe-instance-information
aws kms describe-key --key-id "$KEY_ID"
aws kms get-key-policy --key-id "$KEY_ID" --policy-name default
```

Use commands only with authorized profiles/accounts. Redact account identifiers, resource names and sensitive event content before sharing outputs.

## 5. A 6-week revision sequence

| Week | Focus | Practical output |
|---|---|---|
| 1 | IAM + VPC | Trust/policy flow diagrams; packet-path troubleshooting |
| 2 | EC2 + Auto Scaling + ELB | HA architecture and safe AMI rollout plan |
| 3 | S3 + KMS + ECR | Secure artifact/backup design and AccessDenied diagnosis |
| 4 | EKS | Cluster architecture, pod identity, networking, ingress and upgrades |
| 5 | CloudWatch + CloudTrail + SSM | Monitoring, audit and fleet operations runbooks |
| 6 | Integrated architecture | Whiteboard 3 systems; mock interviews and incident drills |

## 6. Practice scorecard

For each service, score yourself 0–2:

- 0: cannot explain without notes.
- 1: understands concepts but struggles with trade-offs or failure diagnosis.
- 2: can explain, diagram, implement safely and troubleshoot with evidence.

| Skill | Score |
|---|---:|
| Architecture and request flow | /2 |
| IAM/security | /2 |
| Networking | /2 |
| Reliability and recovery | /2 |
| Observability | /2 |
| Cost trade-offs | /2 |
| CLI/IaC implementation | /2 |
| Incident diagnosis | /2 |

Target 12+/16 before considering a service interview-ready. Be honest: a lab is not production experience, but a well-understood lab can demonstrate engineering judgment.

## 7. Final mock interview prompts

1. Design a secure multi-account AWS platform for dev, QA and production.
2. Design EKS hosting multiple services with private workloads and public ingress.
3. Debug a deployment that can push to ECR but cannot update EKS.
4. Debug a pod that starts but cannot call S3.
5. Design immutable artifact promotion from CI to production.
6. Explain how you would respond to accidental public S3 exposure.
7. Explain a KMS key policy failure in a cross-account architecture.
8. Design an EC2 fleet patching and rollback process.
9. Build a CloudWatch monitoring strategy for an API service.
10. Investigate suspicious AssumeRole activity using CloudTrail.

## 8. Final preparation rule

Interview readiness means you can draw the architecture, explain why each service exists, identify trust boundaries, reason about failure modes, and describe how you would prove a fix. Memorized service descriptions alone are not enough.