# Amazon EC2 — Interview Questions and Answers

1. **What is EC2?** AWS virtual compute service where instance configuration combines AMI, type, network, storage, identity and lifecycle settings.
2. **What is an AMI?** A launch template image containing OS/software configuration and block-device mappings.
3. **How do you choose an instance type?** Measure CPU, memory, storage, network, latency and architecture needs; benchmark with headroom.
4. **What are instance families?** General purpose, compute, memory, storage and accelerated computing families.
5. **What are burstable instances?** Instances with CPU credit behavior; sustained workloads can exceed baseline and consume credits or be constrained by configured mode.
6. **Stop versus reboot?** Reboot restarts on same host generally; stop/start may move host and can change public IPv4 address.
7. **What happens to instance store on termination?** It is ephemeral and data is lost; design for rebuild/replication.
8. **EBS versus instance store?** EBS is persistent network block storage; instance store is local ephemeral storage.
9. **Are EBS volumes AZ-scoped?** Yes; snapshots support backup/restore across supported AZ/Region workflows.
10. **What is an EBS snapshot?** Point-in-time backup of a volume, incremental at service layer; restore must be tested.
11. **Does snapshot guarantee application consistency?** No. Coordinate application/database state or use native backups as required.
12. **What is an instance profile?** EC2 mechanism associating an IAM role with an instance for temporary credentials.
13. **Why IMDSv2?** Token-based metadata access provides protection against certain SSRF/metadata abuse paths; defense in depth.
14. **How should EC2 apps access AWS APIs?** Instance profile and SDK credential provider chain, not embedded access keys.
15. **Security group versus host firewall?** SG filters at ENI level; host firewall filters inside guest OS. Use layered controls.
16. **System versus instance status check?** System checks underlying AWS host/network/platform; instance checks guest OS/network reachability.
17. **How do you debug failed boot?** Inspect system/instance checks, console output/screenshot, cloud-init/user data, filesystem, kernel and network dependencies.
18. **What is a launch template?** Versioned instance launch configuration used by Auto Scaling and other launch workflows.
19. **What does Auto Scaling do?** Maintains desired capacity and replaces unhealthy instances; scaling policies adjust capacity.
20. **What is an instance refresh?** Controlled replacement of ASG instances using updated launch configuration with health and availability settings.
21. **What is a placement group?** Controls placement for cluster, spread or partition requirements.
22. **Spot versus On-Demand?** Spot uses spare capacity at discount but can be interrupted; On-Demand provides flexible capacity at standard rates.
23. **Savings Plan versus Capacity Reservation?** Savings Plan is a pricing commitment; Capacity Reservation reserves capacity for matching configuration/AZ.
24. **How do you secure SSH?** Prefer SSM Session Manager; otherwise narrow source CIDR, key management, patching and host hardening.
25. **Why is memory not in default EC2 metrics?** Guest OS memory needs an agent/custom metric; CPU is a standard EC2 metric.
26. **How do you debug high CPU?** Correlate CloudWatch and process-level telemetry, workload changes, throttling, instance sizing and dependencies.
27. **How do you debug disk full?** Check filesystem usage, inode use, logs, deleted-open files, temp paths and volume/filesystem sizing.
28. **What is EBS optimization?** Dedicated EBS bandwidth capability; actual throughput is constrained by both volume and instance limits.
29. **How do you patch a fleet?** SSM Patch Manager or controlled image rebuild/rollout, staged rings, compliance reporting and rollback.
30. **How do you build HA EC2 architecture?** Stateless instances across AZs behind ALB/NLB, ASG health replacement, externalized state, tested backup and deployment rollback.
31. **How do you harden AMIs?** Approved base, patching, minimal packages, secure config, scan, test and immutable versioned release.
32. **How do you handle Spot interruption?** Interruption-aware drain, checkpointing, retries, diversified pools and On-Demand baseline where needed.
33. **Why can an instance have no internet despite public subnet?** No public IP/EIP, bad route, SG/NACL/host firewall, DNS or upstream issue.
34. **How do you investigate failed SSM session?** Agent health, instance role permissions, SSM endpoints/NAT, DNS, OS service and session preferences.
35. **What is the safest production deployment?** Immutable AMI/launch-template rollout through ASG with health gates, minimum healthy capacity, monitoring and rollback.