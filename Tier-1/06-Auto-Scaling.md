# EC2 Auto Scaling — Fleet Capacity and Lifecycle Handbook

> Standalone guide to fleet health, scaling behavior, deployment safety and operational diagnosis.



---

# Consolidated source 1

# EC2 Auto Scaling — Production Engineering Handbook

## 1. Purpose and model

An Auto Scaling Group (ASG) maintains a fleet of EC2 instances around desired capacity within configured minimum and maximum limits. It can launch replacements for unhealthy instances and adjust capacity using scaling policies or schedules.

An ASG is a fleet lifecycle and capacity controller, not an application deployment system or a substitute for load balancing. Production architecture typically combines launch templates, multi-AZ subnets, target groups, health checks, CloudWatch metrics, instance refresh and deployment automation.

## 2. Launch templates

A launch template describes instance launch configuration: AMI, instance type, key pair, network interfaces/security groups, storage, user data, IAM instance profile, metadata options and other settings. Use versioned templates and pin a known-good version in production rollout workflows.

Avoid embedding secrets in user data. Prefer SSM Parameter Store/Secrets Manager with least-privilege instance roles. Use hardened AMIs and deterministic bootstrap.

## 3. Capacity and AZ distribution

Set min, max and desired capacity based on baseline, peak, budget and failure requirements. ASGs can span multiple AZs; use subnet selections that represent intended failure domains. Understand AZ rebalancing and capacity availability. A desired count does not guarantee that EC2 capacity is immediately available.

For N+1 or AZ-loss planning, calculate whether remaining AZs can absorb load. Consider subnet IP capacity, instance quotas, target registration and dependency limits. Warm pools can reduce launch latency for some workloads but add cost and operational complexity.

## 4. Health checks and replacement

ASG health checks may use EC2 status checks and optionally load balancer/other integrated health signals. Configure health-check grace period so bootstrap is not mistaken for failure. If health checks are too shallow, bad instances remain; if too aggressive, healthy slow-starting instances can be replaced repeatedly.

Use application readiness in target group health checks. Health check should indicate traffic-serving ability, not merely that a process exists.

## 5. Scaling policies

- **Target tracking:** adjusts capacity to maintain a metric target; often the simplest choice for stable metrics.
- **Step scaling:** applies capacity changes based on alarm thresholds and breach magnitude.
- **Simple scaling:** older policy style with cooldown behavior; target tracking/step scaling are often preferred.
- **Scheduled scaling:** adjusts capacity at known times.
- **Predictive scaling:** forecasts demand using historical patterns for supported metrics/configurations.

Select metrics that reflect demand and saturation: average CPU, ALB request count per target, custom queue depth or application metrics. CPU may lag user demand. For queue workers, scale on backlog per worker or age of oldest message, with maximum bounds and downstream protection.

## 6. Warm-up, cooldown and stabilization

Instance warm-up allows new capacity time to initialize before metrics are used in scaling decisions. Cooldown/stabilization prevents rapid oscillation. Distinguish ASG instance warm-up from target health-check grace period and application startup. Set values from measured startup and traffic behavior.

## 7. Lifecycle hooks

Lifecycle hooks pause instances during launch or termination so automation can perform actions such as configuration, draining, log shipping or deregistration. Hooks require completion/heartbeat handling and timeout strategy. A stuck hook can block capacity replacement; alert and provide safe fallback behavior.

For termination, drain traffic from load balancer, stop accepting new work, finish or checkpoint in-flight jobs, ship logs and then complete lifecycle action. Make shutdown idempotent.

## 8. Instance refresh and deployments

Instance refresh replaces instances after launch-template/AMI changes. Configure minimum healthy percentage, maximum healthy percentage, warm-up, checkpoints and rollback where supported. Validate target health and application behavior before proceeding.

A rollout must preserve capacity while replacing instances. Ensure deployment capacity, subnet IPs, AZ balance and service quotas support surge. Use blue/green when rollback speed or version isolation requires it.

## 9. Spot and mixed instances

Mixed instances policies can combine instance types and purchase options. Maintain a baseline On-Demand capacity for critical availability, use diversified Spot pools for interruption-tolerant work and configure allocation strategies. Handle interruption notices with draining and checkpointing. Spot is not suitable for unreplicated stateful workloads without a robust recovery model.

## 10. Observability and troubleshooting

Monitor group desired/in-service/pending/terminating counts, scaling activities, launch failures, target health, CPU/requests/queue metrics, lifecycle hook age and AZ distribution.

Common causes:
- Launch failure: quota, capacity, invalid AMI/type, subnet IP shortage, IAM or launch template.
- Repeated replacement: failed status/target health, bootstrap failure or grace period too short.
- No scale-out: metric/alarm misconfiguration, policy disabled, max reached, cooldown/warm-up or insufficient capacity.
- Thrashing: noisy metric, too-aggressive thresholds, long startup, competing policies.
- Capacity loss during rollout: incorrect minimum healthy percentage, target registration delay or no surge headroom.

Use `describe-scaling-activities`, CloudTrail, EC2 status checks, target health and bootstrap logs.

## 11. Terraform and production controls

Manage launch template, ASG, target group attachment, scaling policies, alarms and lifecycle hooks declaratively. Keep launch-template version changes explicit. Review Terraform replacement behavior and avoid unplanned simultaneous fleet replacement.

Tag instances and groups consistently. Protect critical groups from accidental scale-to-zero through policy/process guardrails. Document manual overrides and reconcile them back to IaC.

## 12. Cost and checklist

Cost includes instance hours, EBS, load balancers, data transfer, warm pools, detailed metrics and idle capacity. Scale on meaningful signals and retain minimum redundancy.

Checklist:
- Multi-AZ placement and capacity tested.
- Launch template uses approved AMI and instance profile.
- IMDSv2 and storage encryption configured.
- Health checks and grace period measured.
- Scaling metric matches workload demand.
- Warm-up/cooldown avoid oscillation.
- Lifecycle hooks have timeout/heartbeat/alerting.
- Instance refresh has health gates and rollback.
- Spot workloads drain/checkpoint safely.
- Logs/metrics and scaling activities are monitored.

## Official references
- [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Launch templates](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html)
- [Scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
- [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)
- [Lifecycle hooks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html)


---

# Consolidated source 2

# EC2 Auto Scaling — Interview Questions and Answers

1. **What does an ASG do?** Maintains desired EC2 fleet capacity and replaces unhealthy instances.
2. **Min, max and desired capacity?** Lower bound, upper bound and target number of instances.
3. **What is a launch template?** Versioned instance launch configuration consumed by ASG and other EC2 workflows.
4. **Why use launch template versions?** Reproducible rollout and rollback of AMI/configuration changes.
5. **What health checks can ASG use?** EC2 status checks and integrated load balancer health checks; configuration determines behavior.
6. **What is health-check grace period?** Time after launch before health failures are acted on, allowing initialization.
7. **Target tracking versus step scaling?** Target tracking maintains a metric target; step scaling applies capacity changes based on alarm breach ranges.
8. **When use scheduled scaling?** Predictable recurring demand patterns.
9. **What is predictive scaling?** Forecast-based capacity adjustment for supported metrics and configurations.
10. **Why scale on ALB request count per target?** It can better reflect traffic load than CPU for request-driven apps.
11. **What is instance warm-up?** Time for new capacity to initialize before it contributes to scaling metrics.
12. **Warm-up versus grace period?** Warm-up affects scaling metric evaluation; grace period delays health-check replacement.
13. **What is a lifecycle hook?** Pauses launch/termination lifecycle to run custom automation.
14. **What happens if hook times out?** Default result/action applies; configure heartbeat, timeout, fallback and alerts deliberately.
15. **How do you drain before termination?** Deregister from target group, stop new work, finish/checkpoint in-flight work, ship logs and complete hook.
16. **What is instance refresh?** Controlled replacement of ASG instances with updated launch configuration.
17. **How do you safely roll out AMI?** Canary/staged refresh, health gates, warm-up, minimum healthy capacity and rollback.
18. **How does ASG handle AZ failure?** Can replace/distribute capacity in healthy AZs if subnets and EC2 capacity are available; plan N+1 headroom.
19. **What is AZ rebalancing?** ASG attempts to maintain balanced distribution across selected AZs.
20. **What is a warm pool?** Pre-initialized stopped/running instances that reduce scale-out launch latency, with added cost/complexity.
21. **How do mixed instances policies work?** Combine multiple instance types and purchase options with allocation strategy.
22. **How to use Spot safely?** Diversify pools, keep critical baseline On-Demand, handle interruption, drain and checkpoint.
23. **Why might ASG not scale out?** Max capacity reached, policy/alarm issue, metric missing, cooldown/warm-up, suspended process, quota or capacity shortage.
24. **Why does ASG continually replace instances?** Bad health check, boot failure, insufficient grace period, target registration failure or application readiness issue.
25. **How to debug launch failure?** Scaling activity reason, EC2 capacity/quota, AMI/type, subnet IP, SG, IAM, launch template and user data.
26. **How to avoid scaling oscillation?** Stable signal, measured warm-up, thresholds, cooldown/stabilization and no competing policies.
27. **How to scale queue workers?** Backlog per worker/oldest-message age with bounds, cooldown and downstream protection.
28. **What is the role of load balancer?** Distributes traffic and supplies target health; ASG manages instance fleet lifecycle.
29. **What is capacity rebalance for Spot?** Proactive replacement behavior based on interruption risk where supported; still design interruption handling.
30. **How to manage ASG with Terraform?** Versioned launch template, explicit desired/min/max, health checks, policies, lifecycle hooks, tags and controlled refresh.


---

# Consolidated source 3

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



---

# Deep engineering extension

## Capacity model before selecting a scaling policy

Translate workload demand into capacity. For request-serving fleets, estimate sustainable requests per target at an agreed latency/error objective, then include peak demand, AZ impairment and rollout surge. For queue workers, use backlog per worker and oldest-message age, then cap scale-out to protect downstream databases and APIs.

A target tracking policy is not a substitute for capacity engineering. The metric must correlate with saturation and have enough lead time for instance launch, bootstrap, health checks and warm-up.

## Scaling policy behavior and selection

| Policy | Best fit | Operational risk |
|---|---|---|
| Target tracking | Maintain a stable utilization/request metric | Metric quality and warm-up determine behavior |
| Step scaling | Different response magnitudes for alarm severity | Threshold gaps/overlaps and cooldown interactions |
| Scheduled | Predictable known traffic windows | Schedule drift and unexpected demand |
| Predictive | Repeatable historical demand patterns | Forecast error and insufficient baseline |
| Manual | Controlled incident response or exceptional operation | Forgotten overrides and drift |

Avoid multiple policies fighting over the same capacity signal. Document precedence and disable obsolete policies.

## Warm-up, grace period and cooldown are different

- **Health-check grace period:** protects a newly launched instance from premature unhealthy replacement while it initializes.
- **Instance warm-up:** prevents new capacity from distorting scaling metrics before it is ready.
- **Cooldown/stabilization:** reduces repeated reactions to a recent scaling activity.
- **Target health checks:** determine whether traffic should be routed to the instance.

Measure real boot-to-ready time. Do not copy arbitrary defaults across instance families or applications.

## Instance refresh as a deployment mechanism

An instance refresh replaces fleet members using a launch-template or configuration change. Plan minimum and maximum healthy percentages, checkpoints, warm-up, skip matching and rollback behavior. Ensure temporary surge capacity is available in EC2 quotas, AZ capacity, subnet IPs and downstream connection limits.

Before refresh, validate the new AMI in a canary or staging ASG. Confirm user data, instance profile, EBS mapping, monitoring agent and application health. After refresh, compare target health, error rate, latency and application version distribution.

## Lifecycle hooks and graceful termination

A termination hook can allow:
1. Deregistration from target groups.
2. Stop accepting new work.
3. Drain active requests or queue jobs.
4. Persist checkpoints and flush logs.
5. Release leases/locks.
6. Complete the lifecycle action.

Hooks require heartbeat/timeout strategy and failure handling. Make shutdown idempotent and ensure the group can recover if a lifecycle handler is unavailable. A hook that never completes can stall replacement and reduce capacity.

## Mixed instances and Spot

Diversify instance types and AZ pools to improve Spot availability. Keep a baseline of On-Demand capacity for critical workloads and use Spot for interruption-tolerant work. Handle interruption notices with draining/checkpointing; do not rely on the exact interruption window for correctness. Ensure mixed-instance weighting reflects actual capacity, not just instance count.

## Operational runbook

1. Compare desired, min/max, pending, in-service and terminating capacity.
2. Inspect scaling activities and the exact launch failure reason.
3. Check CloudWatch alarm state, metric dimensions and policy attachment.
4. Validate target metric and metric math against actual workload demand.
5. Check warm-up, cooldown, health grace and target registration delays.
6. Inspect launch template version, AMI, instance type, profile, SG and user data.
7. Check AZ capacity, instance quotas, subnet IPs and EBS/ENI limits.
8. Inspect target health and application readiness.
9. For thrashing, look for noisy metrics, competing policies and long bootstrap.
10. For failed refresh, halt/rollback according to the rollout plan and preserve healthy capacity.

## Terraform engineering notes

Manage launch template, ASG, target-group attachments, scaling policies, CloudWatch alarms, lifecycle hooks and instance refresh settings as one reviewed deployment unit. Pin launch-template versions deliberately. Beware that changing subnet lists, launch templates or instance requirements can cause large fleet replacements. Keep user data secret-free and use remote state with controlled access.

## Production readiness checklist

- [ ] Desired/min/max capacity reflects baseline, peak and AZ-loss requirements.
- [ ] Multiple AZs and subnet IP headroom are available.
- [ ] Launch template is versioned and uses approved AMI.
- [ ] Health checks and grace periods are measured.
- [ ] Scaling metric correlates with demand and saturation.
- [ ] Warm-up/stabilization prevent oscillation.
- [ ] Lifecycle hooks have timeout, heartbeat and alerting.
- [ ] Instance refresh includes health gates and rollback.
- [ ] Spot capacity is diversified and interruption tolerant.
- [ ] Fleet capacity protects downstream dependencies.
- [ ] Scaling activities and failed launches are alerted.

## Official references

- [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Launch templates](https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html)
- [Scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
- [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)
- [Lifecycle hooks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html)

