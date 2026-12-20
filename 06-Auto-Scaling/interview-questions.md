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