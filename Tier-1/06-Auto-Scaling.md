# EC2 Auto Scaling: Fleet Capacity and Lifecycle Engineering Textbook

## 1. Purpose and mental model

EC2 Auto Scaling maintains a fleet of EC2 instances according to a desired capacity and scaling policies. It handles instance launch, replacement, termination and distribution across configured Availability Zones. It does not automatically make application startup reliable, guarantee application correctness or choose an appropriate scaling signal.

Core objects:
- **Launch template:** repeatable definition of instances.
- **Auto Scaling group (ASG):** fleet boundary, subnets, desired/min/max capacity and health behaviour.
- **Scaling policy:** changes desired capacity based on a signal or schedule.
- **Lifecycle hook:** pauses an instance transition for custom work.
- **Instance refresh:** replaces instances to roll out launch template or AMI changes.
- **Warm pool:** pre-initialised capacity that can reduce scale-out latency.
- **Capacity rebalance:** helps replace Spot instances at risk of interruption.

## 2. Capacity model

Before selecting a policy, estimate:
- Baseline and peak request rate.
- Work per request and CPU/memory profile.
- Target utilisation under normal and degraded conditions.
- Instance warm-up time.
- Application startup and readiness time.
- Dependency capacity and downstream quotas.
- AZ failure requirements and spare capacity.

The group must have enough headroom to handle demand while new instances launch. If startup takes ten minutes, a sudden traffic spike cannot be solved by a scaling policy that reacts after the spike begins. Use predictive/scheduled capacity, queue buffering, warm pools or overprovisioning when justified.

## 3. Launch templates

Launch templates define AMI, instance type, key pair, security groups, IAM profile, storage, metadata options, user data and network interfaces. Prefer launch templates over legacy launch configurations.

Version templates and promote a tested version. Avoid referencing mutable AMI aliases without a release process. Require IMDSv2, encrypt EBS, attach a least-privilege role and tag resources consistently.

## 4. Availability Zones and capacity distribution

Use subnets in multiple AZs. The ASG attempts to distribute capacity across enabled AZs according to its balancing strategy and available capacity. Understand how desired capacity behaves during AZ impairment and what capacity rebalancing means for your workload.

A multi-AZ group does not guarantee that every AZ has enough capacity for the entire workload. For strict resilience, plan for surviving AZ capacity and test the loss of an AZ.

## 5. Health checks and replacement

ASG health checks can use EC2 status checks and optionally load balancer health checks. If a health check marks an instance unhealthy, ASG can replace it. A bad health-check design can create a replacement loop.

Separate:
- **Process alive:** operating system is running.
- **Application ready:** instance can serve useful work.
- **Dependency healthy:** required services are reachable.
- **Fleet healthy:** sufficient capacity is available.

Use an appropriate health-check grace period during bootstrap. Do not set it arbitrarily high to hide startup defects. Configure the load balancer health endpoint to represent readiness.

## 6. Scaling policies

### Target tracking

Target tracking adjusts capacity to maintain a metric near a target value. It is often a good default when a suitable utilisation or demand metric exists. Examples include average CPU utilisation or ALB requests per target.

The metric must scale proportionally with capacity. CPU utilisation can be poor for workloads whose bottleneck is queue depth, latency or external API limits.

### Step scaling

Step scaling applies different capacity adjustments based on alarm breach magnitude. It offers more control but requires careful thresholds and cooldown/warm-up understanding.

### Simple scaling

Simple scaling uses a single adjustment and cooldown behaviour. It is less flexible than target tracking or step scaling for many modern workloads.

### Scheduled and predictive scaling

Scheduled scaling is appropriate for known demand patterns. Predictive scaling uses historical patterns to forecast capacity, but it requires stable data and monitoring. Neither should replace reactive protection against unexpected spikes.

### Metric design

Choose metrics that reflect workload pressure and capacity:
- CPU or memory utilisation.
- Requests per target.
- Queue depth per worker.
- Concurrent jobs.
- Custom application backlog or latency metric.

A metric should be emitted consistently, have clear dimensions, avoid missing-data ambiguity and be validated under load.

## 7. Warm-up, cooldown and grace period

These settings are not interchangeable:
- **Health-check grace period:** time after launch before ASG acts on health-check results for the new instance.
- **Instance warm-up:** time before a newly launched capacity unit is treated as fully contributing to scaling metrics.
- **Cooldown:** a period used by certain scaling policy behaviours to prevent rapid repeated actions.

Wrong settings cause oscillation, premature replacement or delayed scale-out. Tune them from observed startup and metric stabilisation times.

## 8. Lifecycle hooks and graceful termination

Lifecycle hooks pause launch or termination transitions and allow an external process to perform work. Examples include registering with a system, draining connections, exporting logs or completing a task.

Design hooks with:
- A bounded heartbeat/timeout.
- A reliable notification target.
- Idempotent handling.
- A failure policy.
- Monitoring for stuck lifecycle actions.
- A path to continue or abandon the lifecycle action.

Never rely on a hook that can wait forever. During termination, stop new work, drain in-flight requests and persist durable state before the instance exits.

## 9. Instance refresh and deployments

Instance refresh replaces instances in an ASG to roll out a new launch template version. Define minimum healthy percentage, maximum healthy percentage, warm-up, checkpoints and rollback behaviour according to risk.

A safe process:
1. Build and test a new AMI.
2. Publish a new launch template version.
3. Review the ASG's current and desired state.
4. Start refresh with conservative replacement parameters.
5. Observe health and application metrics at each stage.
6. Pause at checkpoints if configured.
7. Roll back or stop if health degrades.
8. Verify all instances run the intended version.

Instance refresh is a fleet replacement mechanism, not a complete application release process. Coordinate database migrations and backward compatibility separately.

## 10. Spot and mixed instances

Spot Instances can reduce compute cost but can be interrupted. Use them for fault-tolerant, stateless or checkpointable workloads. Mixed instances policies can combine instance types and purchase options. Configure capacity-optimised allocation where appropriate and diversify instance types/AZs.

Do not place critical singleton state on an interruptible instance. Handle interruption notices, drain workloads and maintain On-Demand baseline where availability requires it.

## 11. Observability and troubleshooting

Monitor desired, minimum, maximum, in-service, pending, terminating and standby capacity; scaling activities; launch failures; health replacement; warm-up; lifecycle hook state; and application metrics.

Common incidents:
- **ASG cannot launch:** quota, subnet IP exhaustion, EC2 capacity, invalid AMI, launch template permissions, KMS key access or service-linked role.
- **Repeated replacement:** failing health checks, bootstrap failure, insufficient grace period or application readiness issue.
- **No scale-out:** wrong metric, alarm state, policy disabled, max capacity reached, metric missing or scaling cooldown/warm-up.
- **Oscillation:** noisy metric, aggressive thresholds, long startup, bad warm-up or coupled policies.
- **One AZ has no instances:** subnet capacity, AZ capacity, subnet configuration or distribution constraints.

Use `describe-scaling-activities` as the first evidence source for why the group changed capacity.

## 12. Console lab: target tracking

1. Create a launch template using a disposable AMI, encrypted EBS and a restricted security group.
2. Create an ASG across two lab subnets.
3. Set min 1, desired 1 and max 2.
4. Add a target tracking CPU policy only if the instance runs a safe test workload that generates CPU.
5. Observe group metrics and scaling activities.
6. Test the health-check behaviour without causing production-like disruption.
7. Set desired capacity back to one and delete the group.

Do not leave the ASG running; instances incur charges.

## 13. CLI lab

```bash
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names app-lab
aws autoscaling describe-scaling-activities --auto-scaling-group-name app-lab
aws autoscaling describe-policies --auto-scaling-group-name app-lab
aws autoscaling describe-auto-scaling-instances
```

Inspect activity status and status messages before modifying capacity. Use explicit approval before changing desired/min/max values in shared environments.

## 14. Terraform lab: ASG with target tracking

This example assumes an existing launch template and private subnets. Add a load balancer and health checks for a real web workload.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = "us-east-1" }

variable "launch_template_id" { type = string }
variable "subnet_ids" { type = list(string) }

resource "aws_autoscaling_group" "app" {
  name                = "app-capacity-lab"
  min_size            = 1
  desired_capacity    = 1
  max_size            = 3
  vpc_zone_identifier = var.subnet_ids

  launch_template {
    id      = var.launch_template_id
    version = "$Latest"
  }

  health_check_type         = "EC2"
  health_check_grace_period = 180

  tag {
    key                 = "Environment"
    value               = "lab"
    propagate_at_launch = true
  }
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "app-cpu-target"
  policy_type            = "TargetTrackingScaling"
  autoscaling_group_name = aws_autoscaling_group.app.name

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50
  }
}
```

For production, pin a tested launch-template version, use ELB health checks where appropriate, tune warm-up from measurements, define instance refresh behaviour and alert on failed scaling activities. Validate provider schema and inspect plan before apply.

## 15. Production checklist

- Demand model and capacity headroom documented.
- Multiple AZs and failure capacity tested.
- Launch template and AMI versioned.
- Bootstrap is repeatable, bounded and observable.
- Health checks represent readiness.
- Scaling metric is proportional to demand.
- Warm-up and grace period measured.
- Lifecycle hooks have timeout and recovery behaviour.
- Instance refresh has rollback and checkpoints.
- Spot use is interruption tolerant.
- Quotas, subnet IPs and EC2 capacity are monitored.
- Cost and idle capacity reviewed.

## 16. Interview questions

**Why might CPU target tracking fail to scale a queue worker?** CPU may not represent backlog; use queue depth per worker or another workload metric.

**Grace period vs warm-up?** Grace period delays health evaluation after launch; warm-up delays treating new capacity as fully contributing to scaling metrics.

**Why use lifecycle hooks?** To coordinate graceful startup or termination with external systems.

**What causes replacement loops?** Incorrect health checks, bootstrap failures, dependency outages or timing configuration.

**How do you safely roll out an AMI?** New launch template version, controlled instance refresh, health observation, checkpoints and rollback.

## 17. Completion criteria

You can model fleet capacity, select scaling signals, explain warm-up/grace/cooldown, diagnose failed launches and replacement loops, use instance refresh and build a basic ASG policy.

## 18. Official references

- [EC2 Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Scaling policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
- [Lifecycle hooks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks.html)
- [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)
- [Terraform Auto Scaling resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group)
