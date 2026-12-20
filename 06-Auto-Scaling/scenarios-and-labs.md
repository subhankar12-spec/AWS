# Auto Scaling — Production Scenarios and Hands-on Labs

## Scenarios
1. **ASG does not scale despite high CPU:** Check metric dimensions, alarm state, policy attachment, suspended processes, max capacity, warm-up and scaling activity.
2. **Instances launch then terminate repeatedly:** Inspect target health reason, EC2 status, bootstrap logs, grace period and application readiness.
3. **New AMI rollout drops healthy capacity:** Review refresh min/max healthy percentage, checkpoints, AZ distribution, surge capacity and rollback.
4. **Scale-out fails in one AZ:** Check subnet IP availability, instance quotas, type capacity, launch template and AZ-specific routes.
5. **Queue workers scale too slowly:** Use backlog/worker or age metrics, validate metric publishing and protect downstream dependencies with bounds.
6. **Termination hook blocks scale-in:** Check hook heartbeat, timeout, consumer permissions and fallback result; alert on long pending lifecycle state.
7. **Spot interruption loses work:** Add checkpointing, graceful drain, retry-safe jobs and On-Demand baseline.

## Labs
Billable EC2/ELB/EBS resources may be created. A low-cost learner can complete all design/CLI inspection tasks without provisioning an ASG. Set budgets and clean up lab resources.

### Lab A — Inspect scaling group
```bash
aws autoscaling describe-auto-scaling-groups
aws autoscaling describe-scaling-activities --auto-scaling-group-name "$ASG"
aws autoscaling describe-policies --auto-scaling-group-name "$ASG"
aws autoscaling describe-lifecycle-hooks --auto-scaling-group-name "$ASG"
```

### Lab B — Design target tracking
For a stateless web service, choose CPU or ALB request count per target. Define baseline, desired target, warm-up, min/max and failure headroom. Explain why the metric is representative.

### Lab C — Instance refresh plan
Create a rollout plan for an AMI update: canary, health gate, min healthy percentage, checkpoints, alarm, rollback and capacity budget. Review a Terraform plan without applying if resources are costly.

### Lab D — Failure exercise
Use a diagram to model one AZ loss. Calculate remaining AZ capacity needed to serve peak traffic. Include target health, subnet IPs, quotas and dependencies.

Completion: explain fleet lifecycle, scaling metrics, lifecycle hooks, Spot, refresh and AZ resilience.