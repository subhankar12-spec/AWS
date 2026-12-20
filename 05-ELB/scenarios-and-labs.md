# ELB — Production Scenarios and Hands-on Labs

## Scenarios

1. **ALB returns 502:** Correlate access log, target health, target protocol/TLS, resets and app logs. Check whether target closes connection or returns malformed response.
2. **ALB returns 504:** Trace request duration through app and downstream dependencies; align timeouts and investigate saturation rather than simply increasing timeout.
3. **Targets unhealthy after deployment:** Validate readiness endpoint, SG path, startup time, health thresholds and deregistration/termination behavior.
4. **Only one AZ is failing:** Compare subnet IP capacity, targets, routes, NACLs, AZ-specific dependencies and zonal LB state.
5. **Client IP is lost:** Identify ALB versus NLB, target mode and proxy headers; configure trusted proxy chain.
6. **Traffic is uneven:** Examine stickiness, long-lived connections, target weights/health, slow start and cross-zone settings.
7. **EKS ingress creates no ALB:** Check controller health/IAM, IngressClass, subnet tags/discovery, annotations, quota and events.
8. **TLS works externally but backend fails:** Verify listener certificate/SNI, backend protocol, trust and target certificate expectations.

## Labs

Billable resources: ALB/NLB hours, capacity units, public IPv4, data transfer and logs. Use a sandbox and remove load balancers/target groups/listeners after testing. If budget is limited, complete the design/CLI inspection exercises without provisioning.

### Lab A — Inspect load balancers
```bash
aws elbv2 describe-load-balancers
aws elbv2 describe-listeners --load-balancer-arn "$LB_ARN"
aws elbv2 describe-target-groups --load-balancer-arn "$LB_ARN"
aws elbv2 describe-target-health --target-group-arn "$TG_ARN"
```

### Lab B — Health-check reasoning
For a sample HTTP app, define readiness path, success codes, interval, timeout and thresholds. Explain why a root path that returns 302/401 may be a bad health endpoint.

### Lab C — Architecture
Draw internet → ALB → target group → private EC2/EKS targets. Add SG boundaries, TLS termination, WAF placement, logs and multi-AZ routing.

### Lab D — Controlled failure
In a disposable environment, remove one target from service and observe health and traffic shift. Do not perform failure injection on shared or production resources.

### Completion
- Select ALB/NLB/GWLB from requirements.
- Explain listener/target/health-check flow.
- Diagnose 502/503/504 using evidence.
- Explain TLS, source IP and draining.
- Design multi-AZ and EKS integration.