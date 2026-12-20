# Amazon EC2 — Production Engineering Handbook

## 1. EC2 mental model

Amazon Elastic Compute Cloud provides virtual compute capacity. An instance is not just a VM: it is a combination of instance type, AMI, network interfaces, security groups, storage mappings, IAM instance profile, metadata options, placement and lifecycle configuration.

A production design defines how instances are created, configured, observed, patched, replaced and recovered. Treat instances as replaceable compute where possible; keep durable state in managed storage or data services.

## 2. Instance types and sizing

Instance families are optimized for different workload characteristics:
- General purpose: balanced CPU, memory and networking.
- Compute optimized: CPU-intensive workloads.
- Memory optimized: memory-heavy databases and caches.
- Storage optimized: high local storage throughput/IOPS.
- Accelerated computing: GPUs and specialized accelerators.

Choose based on measured CPU, memory, network, storage and latency behavior—not only vCPU count. Understand burstable instance CPU credits and baseline behavior before placing sustained workloads on them. Compare architecture (x86/Arm), software compatibility, network bandwidth, EBS bandwidth and placement requirements.

Right-sizing should use representative workload metrics over peak periods. Leave headroom for deployments, traffic bursts and AZ impairment. Benchmark after changes.

## 3. AMIs and boot lifecycle

An Amazon Machine Image defines launchable instance software and configuration: operating system, block-device mappings and optional preinstalled components. Use controlled, versioned AMI pipelines rather than manually mutating long-lived servers.

A hardened image pipeline should:
1. Start from an approved, patched base image.
2. Apply minimal configuration and security hardening.
3. Run vulnerability and compliance checks.
4. Test boot, agents, application dependencies and recovery.
5. Publish immutable versioned AMI.
6. Roll out through an Auto Scaling or deployment strategy.
7. Retain rollback candidates and retire old images deliberately.

User data is commonly used for bootstrapping. Treat it as configuration input, not a secret store. User data may be retrievable by privileged users and can be logged by boot systems. Do not embed credentials.

## 4. Instance lifecycle and state

Launch, pending, running, stopping, stopped, shutting-down and terminated represent different lifecycle states. Stop/start can move an instance to another host and may change its public IPv4 address unless an Elastic IP is used. Instance-store data is ephemeral and is lost when the instance is stopped/terminated or underlying host fails according to instance-store behavior.

Reboot generally keeps the instance on the same host; stop/start may move it. Termination protection is an operational guardrail, not a backup. EBS delete-on-termination settings determine whether attached volumes are removed on termination.

Use lifecycle APIs and tags in automation. Avoid manual snowflake changes that are not represented in infrastructure code.

## 5. EBS and instance store

EBS provides persistent block storage volumes attached to instances. Volume type selection depends on throughput, IOPS, latency, size and workload. Understand gp3, io2 and throughput-oriented options; verify current service limits and pricing.

Important design topics:
- EBS volumes are AZ-scoped.
- Snapshots are point-in-time backups managed by AWS.
- Encryption uses AWS KMS integration.
- Volume performance depends on volume configuration and instance EBS limits.
- Filesystem expansion may require guest OS steps after volume modification.
- Multi-Attach support and constraints are volume-type and workload specific; it is not a general shared filesystem.

Instance store offers local ephemeral storage with high performance for supported instance families. Use only when the application can tolerate data loss or replicate/rebuild state.

### Snapshot and recovery
Snapshots are incremental at the service layer. A snapshot is not automatically application-consistent. Databases may need quiescing, native backup or coordinated snapshots. Test restore, filesystem checks, boot and application integrity. A backup that has never been restored is an unverified recovery assumption.

## 6. Networking and security

Instances use ENIs with private IP addresses, optional public IP/EIP and attached security groups. Security groups are stateful. Subnet route tables determine paths to other networks and services.

Use private subnets for application instances where possible. Administer with Systems Manager Session Manager rather than exposing SSH/RDP broadly. Restrict security-group ingress to required sources and ports. Use host firewall and OS hardening as additional layers.

### IMDS and instance profiles
Attach an IAM role through an instance profile. Workloads should use SDK credential providers to retrieve short-lived credentials. Prefer IMDSv2 and set metadata options deliberately, including hop limit for container environments. Prevent untrusted processes from accessing metadata and avoid static credentials.

## 7. Placement, capacity and availability

Instances are launched in an AZ. Spread stateless capacity across multiple AZs using Auto Scaling and load balancing. Placement groups:
- Cluster: low-latency/high-throughput placement for tightly coupled workloads.
- Spread: separate critical instances across distinct hardware.
- Partition: isolate groups across partitions for distributed systems.

Capacity Reservations and Savings Plans/Reserved Instances solve different capacity and pricing problems. A Savings Plan is a pricing commitment, not a guarantee of instance capacity. Capacity Reservations address capacity in a specific AZ/instance configuration scope.

Understand On-Demand, Spot, Reserved Instances and Savings Plans. Spot interruptions require graceful handling, checkpointing, retry and diversified capacity. Do not run stateful unreplicated services on Spot without a recovery design.

## 8. Auto Scaling and load balancing

EC2 Auto Scaling maintains desired capacity and replaces unhealthy instances. A launch template defines instance configuration. A load balancer distributes requests and health checks targets. Scaling policies change desired capacity based on metrics or schedules.

Do not treat EC2 Auto Scaling as a deployment system by itself. Use rolling/instance refresh or blue-green patterns with health gates, warm-up, minimum healthy capacity and rollback. Ensure application startup completes before health checks pass.

## 9. Monitoring and operations

CloudWatch metrics include CPU utilization and status checks; detailed monitoring changes metric granularity and cost. Memory, disk usage and filesystem metrics generally require an agent or custom publishing. Collect application metrics separately.

Operational checklist:
- CloudWatch alarms for status checks, CPU, memory/disk, latency and saturation.
- SSM inventory/patch compliance where appropriate.
- Centralized logs and audit.
- EBS burst/throughput/queue metrics for storage diagnosis.
- Instance reachability and system status checks.
- Automated backup and restore tests.
- AMI patch cadence and lifecycle.

### Common incident categories
- Status check failure: underlying host/platform or instance OS/network issue; distinguish system and instance checks.
- CPU saturation: workload, noisy neighbor, insufficient sizing, runaway process or throttling.
- Memory pressure: leaks, cache growth, insufficient memory; not directly captured by default EC2 metrics.
- Disk full: logs, temp files, data growth or deleted-but-open files.
- Boot failure: AMI, user data, filesystem, kernel, network dependencies or cloud-init.
- SSH unreachable: route, SG, NACL, host firewall, sshd, key/user or OS state. Prefer SSM for access.

## 10. Security and hardening

- Use hardened, patched AMIs and automated rebuilds.
- Use least-privilege instance profiles.
- Require IMDSv2 where compatible.
- Encrypt EBS volumes and snapshots.
- Restrict inbound access and prefer SSM.
- Use EDR/host monitoring according to organizational standard.
- Store secrets in Secrets Manager or Parameter Store with controlled IAM.
- Separate duties for image publishing, deployment and operations.
- Use tags for ownership, environment, data classification and cost allocation.
- Enable CloudTrail and centralize OS/application logs.

## 11. Terraform and immutable operations

Use launch templates and Auto Scaling Groups for repeatable fleet management. Avoid relying on console-mutated instances. Pin AMI IDs through a controlled release pipeline, validate instance type and subnet capacity, and use lifecycle hooks/instance refresh deliberately.

Review Terraform plans for replacement behavior. A launch-template change does not necessarily update existing instances until a rollout mechanism is invoked. Define minimum healthy percentage, warm-up, health checks and rollback.

## 12. Cost engineering

Cost drivers: instance hours, EBS capacity/performance, snapshots, data transfer, public IPv4, load balancers, detailed monitoring and software licensing. Stop idle lab instances and remove unused volumes/snapshots only after ownership checks. Use Compute Optimizer and telemetry to guide rightsizing. Evaluate Spot for fault-tolerant workloads.

## 13. Production checklist

- Workload has sizing evidence and headroom.
- AMI is versioned, patched and tested.
- Instance role is least privilege.
- IMDSv2 and metadata hop limit are deliberate.
- EBS is encrypted, sized and backed up.
- Recovery has been tested.
- Stateless capacity spans AZs behind health-checked load balancing.
- SSM access and patch strategy are enabled.
- Metrics/logs/alarms cover saturation and errors.
- Scaling and instance refresh have rollback controls.
- Tags and cost ownership are consistent.

## Official references
- [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Instance types](https://aws.amazon.com/ec2/instance-types/)
- [EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Instance metadata options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html)
- [EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
- [EC2 pricing](https://aws.amazon.com/ec2/pricing/)
- [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)