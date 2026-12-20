# EC2 — Production Scenarios and Hands-on Labs

## Scenarios

1. **Instance status check fails:** Determine system versus instance check; inspect AWS Health/events, console output, OS boot, network config and recovery options. Preserve data before stop/start or replacement.
2. **CPU is low but application is slow:** Investigate memory pressure, disk latency/queue, network, connection pools, downstream services and thread contention. CPU alone is not a health signal.
3. **Disk reports full after log cleanup:** Check deleted-but-open files, inode exhaustion, container overlay usage and mount points; restart/rotate safely.
4. **Instance cannot access S3:** Confirm role with GetCallerIdentity; inspect instance profile/IMDS, IAM, bucket/KMS policies, endpoint/NAT route and DNS.
5. **ASG rollout reduces capacity:** Review health-check grace period, warm-up, minimum healthy percentage, AZ capacity, target health and startup dependencies. Pause/rollback according to runbook.
6. **Spot fleet interrupted:** Validate interruption handling, drain, checkpoint and diversified capacity; ensure critical baseline is not entirely Spot.
7. **SSM session unavailable:** Check SSM agent, role, network endpoints/NAT, DNS, instance health and account/Region.
8. **Snapshot restore boots but app is corrupt:** Reassess application consistency, filesystem/database recovery and backup orchestration; test native restore workflow.

## Labs

**Cost:** EC2, EBS, snapshots, public IPv4 and data transfer may be billable. Use the smallest supported instance, set budget alerts and stop/terminate lab resources. Avoid NAT Gateway for basic EC2 exercises.

### Lab A — Inspect instance and EBS
```bash
aws ec2 describe-instances
aws ec2 describe-volumes
aws ec2 describe-snapshots --owner-ids self
aws ec2 describe-instance-status --include-all-instances
```
Map instance → AMI/type → ENI/SG/subnet → instance profile → EBS. Identify encryption and delete-on-termination behavior.

### Lab B — Confirm workload identity
On an authorized test instance, run `aws sts get-caller-identity`. Inspect the instance profile and role policies. Do not query or print raw metadata credentials. Verify IMDSv2 configuration using EC2 control-plane APIs.

### Lab C — CloudWatch and guest telemetry
Compare default CPU/status metrics with memory/filesystem metrics from an approved agent. Create a short-lived alarm and delete it after validation.

### Lab D — Snapshot restore drill
Create a disposable encrypted test volume, write non-sensitive test data, snapshot, restore to a new volume in the same AZ, attach and verify data. Delete only lab-created volume/snapshot after recording results. Never use production data.

### Lab E — Launch template/ASG design review
Create a plan, not necessarily billable resources: define launch template, multi-AZ subnets, target group, health checks, scaling signal, instance refresh minimum healthy percentage and rollback. Review Terraform plan for replacement.

## Completion
- Explain instance lifecycle and storage durability.
- Design AMI pipeline and fleet patching.
- Diagnose CPU, memory, disk and status-check failures.
- Explain IMDSv2 and instance profiles.
- Design multi-AZ ASG deployment with health gates.
- Explain Spot interruption and cost trade-offs.