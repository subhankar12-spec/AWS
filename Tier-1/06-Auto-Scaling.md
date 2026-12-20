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



---

# Advanced engineering deep dive — capacity control, lifecycle and fleet resilience

## 14. Auto Scaling Group is a control loop, not merely a count of instances

An Auto Scaling Group (ASG) maintains a fleet against desired capacity while responding to health, scaling policies and lifecycle events. It depends on a launch template, subnet/AZ selection, capacity availability, health-check configuration, scaling policy and termination behavior. A healthy desired-capacity number does not prove the application has enough usable capacity.

Distinguish desired capacity, minimum and maximum capacity, in-service capacity, healthy capacity, warm capacity and application-serving capacity. These values can diverge during deployments, warm-up, lifecycle hooks, health-check grace periods and AZ impairment.

## 15. Scaling policy selection

**Target tracking** adjusts capacity to maintain a metric near a target. It is often suitable for metrics that scale proportionally with demand, such as average CPU or ALB requests per target. The metric must represent load per unit of capacity; a raw total request count can mislead the controller.

**Step scaling** applies different capacity adjustments based on alarm breach magnitude. It is useful for known nonlinear workloads, but thresholds and cooldown/warm-up behavior require tuning.

**Simple scaling** uses one adjustment and cooldown behavior. It is less flexible than target tracking or step scaling.

**Scheduled scaling** is useful for known recurring demand. **Predictive scaling** uses historical patterns to forecast capacity, but forecast errors and workload changes still require reactive scaling.

Scaling is not instantaneous. Instance launch, bootstrap, target registration and application warm-up create capacity lag. If demand rises faster than capacity can start, use queue buffering, admission control, pre-scaling or faster-starting compute.

## 16. Metric design and scaling stability

A good scaling metric changes predictably with capacity. CPU works for CPU-bound services but may be poor for I/O-bound or queue-driven systems. Request count per target, queue backlog per worker and custom business metrics may better represent demand.

Avoid oscillation by understanding metric period, alarm evaluation, instance warm-up, cooldown, scale-in protection and time-to-capacity. Scale-in should be more conservative than scale-out when work cannot be safely interrupted.

For queue workers, backlog per instance is often more useful than queue depth alone. Include message age and processing duration to detect growing latency backlog.

## 17. Health checks and replacement semantics

ASG health can include EC2 status checks and load balancer health checks. EC2 checks detect platform/instance failures; load balancer checks reflect application target health. Choosing the wrong signal can cause slow replacement or destructive replacement loops.

Set health-check grace period based on measured boot and application readiness. Too short causes replacement loops; too long leaves broken instances in the fleet. A target may be unhealthy due to application startup, dependency failure, wrong health path, SG rules, registration race or deployment defect. Replacing instances repeatedly will not fix a bad AMI or broken dependency and can amplify an outage.

## 18. Lifecycle hooks and graceful termination

Lifecycle hooks pause instances during launch or termination transitions so automation can prepare or clean up. Use them for configuration registration, draining, checkpointing or deregistration, with bounded heartbeats and a clear timeout action.

Termination workflow:
1. Stop new work from being assigned.
2. Drain load balancer connections or queue leases.
3. Finish or checkpoint in-flight jobs.
4. Flush logs and metrics.
5. Release external registrations/leases.
6. Complete the lifecycle action before timeout.

Never make termination hooks depend on an unbounded external system. Define what happens when the hook handler fails. For queue consumers, coordinate visibility timeout, message acknowledgement and duplicate processing behavior with instance termination.

## 19. Instance refresh and deployment safety

Instance refresh updates instances to a new launch-template configuration. Configure minimum healthy percentage, maximum healthy percentage, warm-up, checkpoints and alarm-based rollback according to availability requirements. Validate the new AMI and bootstrap before fleet rollout.

A deployment strategy should answer how many old and new instances coexist, how application compatibility is maintained, how readiness is measured, what alarms stop/rollback rollout, how long-lived connections drain, how stateful workers checkpoint and which template version is the rollback target.

Do not confuse instance refresh with blue/green deployment. Blue/green requires separate capacity and traffic shifting but offers a clearer rollback boundary at higher temporary cost.

## 20. Mixed instances, Spot and capacity resilience

Mixed instances policies diversify instance types and purchase options. Diversification improves capacity availability and may reduce cost, but all selected types must satisfy application compatibility and resource needs. Spot fleets should use an appropriate allocation strategy, diversified types/AZs and interruption-safe work units.

Spot capacity can be interrupted. Workers should checkpoint, use idempotent work units and tolerate duplicate processing. Keep sufficient On-Demand baseline for critical availability where appropriate. Capacity Rebalancing can launch replacement capacity in response to interruption risk, but max capacity, quotas and deployment surge must be understood.

Savings Plans and Reserved Instances are pricing commitments, not guarantees of AZ launch capacity. Capacity Reservations address capacity for defined attributes and scope.

## 21. Warm pools and scale-from-zero

Warm pools reduce launch latency by keeping instances prepared, but add cost and lifecycle complexity. Decide which initialization steps run before entering the pool and which run when activated. Refresh credentials, certificates and ephemeral state before serving traffic.

Scale-from-zero saves idle capacity but increases cold-start latency and may fail under sudden bursts if quotas or dependencies are unavailable. Use only when the latency and queueing contract tolerates startup delay.

## 22. Observability and runbooks

Monitor desired, in-service, pending, terminating and healthy capacity; scaling activities; launch failures; lifecycle hook timeouts; instance refresh progress; target health; capacity errors; and application saturation. Alert on inability to scale, not only high CPU.

### Runbook — ASG cannot scale out
1. Inspect scaling activities and exact failure reason.
2. Check max capacity and scaling alarm state.
3. Check EC2 quotas and AZ capacity.
4. Check subnet free IPs and launch template validity.
5. Check AMI, KMS, IAM instance profile and security configuration.
6. Check lifecycle hook timeouts and bootstrap failures.
7. Determine whether capacity launched but failed target health.
8. Use approved alternate types/AZs or temporary capacity strategy and record the root cause.

### Runbook — fleet repeatedly replaces instances
1. Inspect ASG and target health reasons.
2. Compare boot logs and cloud-init output.
3. Check grace period and application readiness endpoint.
4. Check recent AMI, user data and launch-template changes.
5. Check dependency outages that may make every new instance unhealthy.
6. Suspend only the relevant process under approved incident procedure if replacement worsens the outage; preserve evidence and restore the control loop safely.

### Runbook — deployment refresh stalls
1. Inspect refresh status and checkpoints.
2. Check healthy percentages and available capacity.
3. Check target health, lifecycle hooks and warm-up.
4. Inspect alarms used for rollback.
5. Verify launch-template version and AMI permissions.
6. Roll back to the last known-good version if readiness criteria fail.

## 23. Terraform lab acceptance criteria

A meaningful ASG lab creates a launch template, IAM instance profile, private subnets in multiple AZs, target group and load balancer, ASG with explicit min/desired/max capacity, health checks, target-tracking policy, CloudWatch alarms and tags. Demonstrate scale-out under controlled load and scale-in after demand falls. Include cleanup and cost warnings for load balancers, NAT and running instances.

Terraform should separate launch-template versions from ASG configuration and avoid forcing replacement without a rollout plan. Configure instance refresh deliberately, expose capacity variables and verify scaling activities, target health and instance role identity. Do not claim scaling is validated merely because terraform apply succeeded.

## 24. Senior-level design questions

- Why is CPU not always a good scaling metric?
- How would you autoscale a queue worker fleet with variable processing times?
- How do warm-up and health-check grace period differ?
- How do you prevent a bad AMI from causing a replacement storm?
- What is the trade-off between scale-from-zero and baseline capacity?
- How do Spot interruption, capacity rebalancing and mixed instances work together?
- How do you safely deploy a new launch template across a multi-AZ fleet?
- What happens if scale-out is requested during subnet IP exhaustion?

## 25. Production ASG readiness checklist

- Capacity bounds and AZ distribution are intentional.
- Scaling metric reflects demand per unit of capacity.
- Warm-up and health-check grace periods are measured.
- Launch template is versioned and reviewed.
- Instance refresh has health gates and rollback criteria.
- Lifecycle hooks have bounded timeouts and failure behavior.
- Scale-in drains requests and checkpoints work.
- Spot use is interruption-safe and diversified.
- Quotas, subnet IPs and AZ capacity are monitored.
- Alarms detect inability to scale and repeated replacement.
- Application readiness is distinct from process liveness.


## 26. Guided AWS Console lab — observe a safe ASG scale-out

**Objective:** Create a small disposable fleet and understand launch template, desired capacity, health checks and scaling activities. This exercise uses low capacity and should not be run in production.

**Cost warning:** EC2 instances, EBS volumes, load balancers, NAT and public IPv4 can incur charges. Use a short lab window and terminate all resources afterward.

### Console procedure
1. Create or select a disposable VPC with subnets in two AZs. For a simple lab, use public subnets with tightly restricted inbound access; production fleets should normally use private subnets and controlled administration.
2. Open **EC2 → Launch Templates → Create launch template**. Select an approved Amazon Linux AMI, a small eligible instance type, a dedicated instance role if needed, encrypted EBS storage, IMDSv2 required and a security group with no unnecessary inbound access.
3. Open **EC2 → Auto Scaling Groups → Create Auto Scaling group**. Name it tier1-asg-lab, select the launch template and its version, and select subnets in at least two AZs.
4. Set minimum capacity 1, desired capacity 1 and maximum capacity 2. For a short lab, keep the maximum low.
5. Configure health checks. If no load balancer is used, use EC2 health checks and understand that this does not prove application readiness. If using an ALB, register the ASG with a target group and configure a meaningful readiness endpoint.
6. Review scaling policies. Create a target-tracking policy only after confirming the metric and target make sense. Do not generate uncontrolled CPU load; use a bounded test.
7. Inspect Activity and Instance management tabs. Observe launch, registration and health transitions.
8. Change desired capacity from 1 to 2 and verify the second instance launches in an AZ selected by the group. Then return desired capacity to 1 and observe termination behavior.
9. Inspect the launch template version and ASG configuration. Make a harmless launch-template change in a new version and review how an instance refresh would roll it out; do not start a refresh unless you have enough healthy capacity.

### Validation
- Verify min/desired/max values and subnet/AZ selection.
- Verify the launched instance uses the expected AMI, instance profile, metadata options and encrypted EBS.
- Verify ASG activity history and health state.
- If attached to a load balancer, verify target health and connection draining.
- Confirm scale-in does not terminate the only required capacity unexpectedly.

### Cleanup
Set desired capacity to zero, delete the ASG, delete the launch template, then remove load balancer and target group if created. Terminate remaining instances and remove security groups only after dependencies are gone.


## 27. Terraform lab — launch template, multi-AZ ASG and target tracking

This example accepts an existing AMI, instance profile, security group and subnet IDs. It creates a small fleet and a target-tracking policy on average CPU. CPU is only a teaching metric; select a workload-appropriate metric in production.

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
variable "ami_id" {
  type = string
}
variable "subnet_ids" {
  type = list(string)
}
variable "instance_profile_name" {
  type = string
}
variable "security_group_id" {
  type = string
}
resource "aws_launch_template" "fleet" {
  name_prefix   = "tier1-asg-lab-"
  image_id      = var.ami_id
  instance_type = "t3.micro"
  iam_instance_profile {
    name = var.instance_profile_name
  }
  vpc_security_group_ids = [var.security_group_id]
  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"
  }
  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_type           = "gp3"
      volume_size           = 10
      encrypted             = true
      delete_on_termination = true
    }
  }
}
resource "aws_autoscaling_group" "fleet" {
  name                = "tier1-asg-lab"
  min_size            = 1
  desired_capacity    = 1
  max_size             = 3
  vpc_zone_identifier = var.subnet_ids
  health_check_type   = "EC2"
  launch_template {
    id      = aws_launch_template.fleet.id
    version = aws_launch_template.fleet.latest_version
  }
  tag {
    key                 = "Environment"
    value               = "lab"
    propagate_at_launch = true
  }
}
resource "aws_autoscaling_policy" "cpu_target" {
  name                   = "tier1-asg-cpu-target"
  autoscaling_group_name = aws_autoscaling_group.fleet.name
  policy_type            = "TargetTrackingScaling"
  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50
  }
}
output "autoscaling_group_name" {
  value = aws_autoscaling_group.fleet.name
}
~~~

### Validate behavior

Run fmt, init, validate and plan. Confirm subnets span AZs, the launch template points to the approved AMI and the role is least privilege. Apply in a disposable account. Generate a controlled workload only for a short period, then inspect ASG activities, scaling policy state and instance health. Scaling policies have warm-up and evaluation delays; do not expect instantaneous reaction.

This example omits load balancer health checks, instance refresh, lifecycle hooks, warm pools, mixed instances and Spot. Add these as separate reviewed features based on workload requirements. Destroy the ASG and launch template after setting capacity to zero and verifying no workload depends on the instances.
