# Elastic Load Balancing — Interview Questions and Answers

1. **What is ELB?** AWS managed load balancing across targets and AZs.
2. **ALB versus NLB?** ALB is Layer 7 HTTP-aware routing; NLB is Layer 4 TCP/UDP/TLS transport load balancing.
3. **When use GWLB?** Scale and integrate virtual network appliances for inspection using GENEVE and endpoint patterns.
4. **What is a listener?** Entry point on protocol/port that applies default action and rules.
5. **What is a target group?** Collection/configuration of targets with protocol, port, health checks and attributes.
6. **What target types exist?** Instance, IP and Lambda for supported ALB configurations; supported combinations vary by LB.
7. **What is a health check?** Probe that determines whether a target can receive traffic.
8. **Why can registered target be unhealthy?** Wrong path/port/protocol, response code, SG/NACL, application listener or dependency readiness.
9. **What does deregistration delay do?** Allows in-flight requests/connections to drain before target removal, subject to protocol and settings.
10. **What is sticky session?** Routes a client to a consistent target; may cause uneven load and state coupling.
11. **How does ALB route traffic?** Listener rules based on host/path/header/query/source IP and priority.
12. **How does NLB handle client IP?** Behavior depends on target type and attributes; it can preserve source IP in supported configurations.
13. **What is X-Forwarded-For?** Header used by proxies/load balancers to convey client/proxy chain IP information; trust only known proxy hops.
14. **How do you terminate TLS?** Attach ACM certificate to HTTPS/TLS listener, choose security policy and optionally re-encrypt to targets.
15. **What causes ALB 502?** Target reset/invalid response, TLS mismatch, connection failures or application response issue.
16. **What causes 503?** No healthy/available targets or other capacity/registration issue; inspect exact metrics/reason.
17. **What causes 504?** Target response timeout; inspect app and dependency latency and timeout settings.
18. **How do you secure targets?** Private subnets and target SG ingress only from LB SG where supported; host controls and least privilege.
19. **Why need subnet IP headroom?** LB nodes need addresses and scaling/replacement can fail with depleted subnets.
20. **What is cross-zone load balancing?** Allows nodes in an AZ to distribute to targets across AZs depending on LB type/settings.
21. **How to design multi-AZ?** Enable multiple AZ subnets, distribute healthy targets, preserve capacity for AZ loss and verify zonal routing.
22. **What is slow start?** Gradually increases traffic to newly healthy targets to allow warm-up.
23. **How do you debug uneven traffic?** Check sticky sessions, long-lived connections, target health, capacity, slow start and cross-zone settings.
24. **How do you observe ALB?** Metrics, access logs, target health reason, application logs and distributed traces.
25. **ALB versus API Gateway?** ALB is load balancing/routing; API Gateway adds managed API lifecycle features such as auth, throttling and API management. Choose based on requirements.
26. **How does EKS create ALBs/NLBs?** AWS Load Balancer Controller watches Kubernetes resources and calls AWS APIs using scoped IAM permissions.
27. **What is IP target mode?** LB routes directly to pod IPs where supported, rather than node NodePort path.
28. **How do health checks interact with rolling deploy?** Readiness and deregistration determine when traffic is sent/stopped; align rollout surge, drain and app shutdown.
29. **What metrics reveal overload?** Request count, target response time, healthy host count, rejected connections, active flows and application saturation.
30. **How do you test LB failover?** Drain/disable target/AZ in a controlled environment, verify health transitions, request continuity, capacity and recovery.