# Elastic Load Balancing — Production Engineering Handbook

## 1. Role in an architecture

Elastic Load Balancing distributes traffic across registered targets in one or more AZs. It improves availability and provides a stable entry point, but does not make an application highly available if all targets, dependencies or routes share one failure domain.

Choose load balancer type based on protocol, routing, latency, static IP, source IP, inspection and integration requirements.

## 2. Load balancer types

### Application Load Balancer (ALB)
Layer 7 HTTP/HTTPS load balancing. Supports host/path/header/query-based listener rules, redirects, fixed responses, authentication integrations, WebSockets and gRPC support in supported configurations. Targets may be instances, IP addresses or Lambda functions.

Use ALB for HTTP-aware routing, microservices and Kubernetes ingress/gateway integrations.

### Network Load Balancer (NLB)
Layer 4 TCP/UDP/TLS load balancing with high-performance network handling, static IP/EIP options and source-IP behavior useful for protocols requiring transport-level forwarding. It does not provide ALB-style URL path routing.

### Gateway Load Balancer (GWLB)
Supports deployment and scaling of virtual network appliances using GENEVE encapsulation and endpoint integration. Common for centralized inspection/firewall architectures.

Classic Load Balancer is legacy for many new designs; know it exists but prefer modern types for new architectures unless compatibility dictates otherwise.

## 3. Core components

- **Listener:** accepts connections on protocol/port and evaluates default/rule actions.
- **Listener rule:** routes or acts on traffic based on conditions.
- **Target group:** defines target type, protocol/port, health checks and attributes.
- **Target:** instance, IP or supported Lambda target.
- **Load balancer scheme:** internet-facing or internal.
- **Subnets/AZs:** where load balancer nodes are provisioned.
- **Security groups:** supported by ALB and NLB configurations; verify current NLB SG capabilities and deployment constraints.

## 4. Health checks and target states

Health checks determine target eligibility. A target can be registered but unhealthy. Configure protocol, path, port, success codes, interval, timeout and thresholds based on application behavior.

Health endpoints should test what is necessary to determine readiness without causing cascading dependency storms. Separate liveness from readiness where application/platform design supports it. Avoid making every target unhealthy because an optional dependency is briefly degraded unless that is the desired traffic-shedding behavior.

Understand initial, healthy, unhealthy, draining and unused states. Health-check grace periods and deregistration delay affect deployments and failover.

## 5. Routing and protocol behavior

ALB listener rules are evaluated by priority and can match host/path/header/query/source IP conditions where supported. The default action handles unmatched traffic. Use explicit priorities and test overlapping patterns.

NLB forwards transport traffic and can preserve client source IP depending on target type and configuration. ALB commonly adds forwarding headers such as X-Forwarded-For; applications must trust only known proxy hops and avoid trusting client-supplied values blindly.

WebSockets and long-lived connections require suitable idle timeout and deregistration behavior. gRPC needs HTTP/2-compatible listener/target settings. Sticky sessions can reduce statelessness and create uneven load; use only when required.

## 6. TLS and certificates

Terminate TLS at ALB/NLB where appropriate using certificates managed by ACM. Decide whether backend traffic is HTTP or TLS, and validate certificate trust and hostname behavior. Re-encrypting to targets may be required for compliance or end-to-end encryption.

Manage certificate renewal, listener policies and cipher compatibility. Do not disable certificate validation in clients as a shortcut. For NLB TLS listeners, understand supported TLS termination and target protocol options.

## 7. Security architecture

- Internet-facing load balancer should expose only intended ports.
- Restrict target ingress to load balancer security group where supported.
- Keep targets private where possible.
- Use WAF with ALB/CloudFront where application-layer protection is required.
- Use TLS and appropriate security policies.
- Log access and monitor anomalous patterns.
- Avoid direct target exposure that bypasses WAF or authentication.
- Restrict management ports separately.

For ALB, target security groups can reference the ALB SG, making the intended trust boundary explicit. NLB source-IP behavior and SG support depend on configuration; design accordingly.

## 8. Availability and scaling

Deploy across multiple AZs and ensure each enabled AZ has targets. Understand cross-zone load balancing settings and their implications. Load balancer capacity scales, but subnet IP exhaustion can prevent scaling or node replacement. Use sufficiently sized dedicated subnets.

Target capacity must account for zonal impairment, rolling deployments and traffic spikes. Autoscaling targets based on CPU alone may lag request bursts; use request count, latency, queue depth and application saturation where appropriate.

## 9. Observability

ALB/NLB metrics include request/connection counts, target health, latency, rejected connections and target response metrics. Access logs provide request-level detail for supported load balancers and destinations. Correlate load balancer metrics with target/application logs and traces.

Useful questions:
- Is the request reaching the load balancer?
- Is listener rule selecting expected target group?
- Are targets healthy?
- Are targets receiving connections?
- Is latency at load balancer or application/dependency?
- Are resets generated by client, load balancer or target?
- Is capacity or subnet IP availability constrained?

## 10. Troubleshooting

- **502:** target reset/invalid response, TLS/protocol mismatch, target connection issue or application response problem.
- **503:** no healthy/available targets or capacity/registration issue depending on context.
- **504:** target did not respond within timeout; inspect app/dependencies and timeout alignment.
- **Unhealthy target:** verify health path, port, SG/NACL, listener and expected response.
- **TLS failure:** certificate, hostname, SNI, listener security policy and backend TLS.
- **Uneven distribution:** sticky sessions, target health/capacity, slow start, cross-zone settings and long-lived connections.
- **Client IP wrong:** understand X-Forwarded-For and NLB source-IP preservation; configure trusted proxy chain.

Do not diagnose by status code alone. Correlate target health reason, access logs, metrics and application traces.

## 11. Kubernetes/EKS integration

AWS Load Balancer Controller can provision ALBs for Ingress and NLBs for Service patterns. Understand controller IAM permissions, subnet discovery tags, target type (instance/IP), health-check annotations, security-group management and lifecycle ownership.

Do not manually edit controller-managed load balancers in production unless following an explicit supported operational process. Keep Kubernetes manifests/GitOps as source of truth.

## 12. Production checklist and cost

- Multi-AZ subnets with free IP headroom.
- Listener and target protocols aligned.
- Health checks reflect readiness.
- Target SG allows only expected load balancer path.
- TLS certificate lifecycle automated.
- Access logs and metrics enabled as required.
- WAF/authentication positioned correctly.
- Deregistration delay and connection draining tested.
- Scaling and zonal failure capacity tested.
- Cost includes hourly/LCU/NLCU, data transfer, public IPv4 and logging.

## Official references
- [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [ALB](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [NLB](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Target health](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [ALB access logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)