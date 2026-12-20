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