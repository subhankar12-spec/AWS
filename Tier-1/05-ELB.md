# Elastic Load Balancing — Traffic Engineering Handbook

> Standalone guide to ALB, NLB and GWLB architecture, security, health, deployment and troubleshooting.



---

# Consolidated source 1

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


---

# Consolidated source 2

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


---

# Consolidated source 3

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



---

# Deep engineering extension

## Choosing ALB, NLB and GWLB

| Requirement | ALB | NLB | GWLB |
|---|---|---|---|
| Routing layer | HTTP-aware L7 | Transport L4 | Appliance insertion |
| Host/path rules | Yes | No | No |
| Static IP per AZ | Via fronting patterns, not native NLB model | Supported | Endpoint-based design |
| TLS | Listener termination | TLS listener options | Inspection appliance path |
| Typical targets | Instance, IP, Lambda | Instance, IP, ALB (supported patterns) | Virtual appliances |
| Typical use | Web apps, APIs, ingress | TCP/UDP, static IP, high-throughput | Centralized firewall/inspection |

Choose based on protocol and failure model, not just throughput claims. Validate feature support and limits for the specific load balancer mode and target type.

## Health-check design

A health check is a traffic admission decision. It should indicate whether the target can safely serve the routed workload. A process-level liveness check may be too shallow; a check that synchronously calls every dependency may be too deep and can amplify dependency incidents.

Use a dedicated readiness endpoint, choose success codes deliberately, and ensure health-check host headers and paths are supported by the app. Understand initial health, slow start, unhealthy thresholds, deregistration delay and connection draining.

## TLS termination and client identity

Decide where TLS terminates and whether backend re-encryption is required. ACM certificate renewal, SNI, listener security policy, hostname validation and backend certificate validation are part of the lifecycle. Do not disable TLS verification to make a target healthy.

ALB forwards client address information in headers. Trust forwarded headers only from known proxy hops; a direct client can forge arbitrary header values. NLB source-IP behavior depends on target type and configuration. Design application logging and allowlists around the actual path.

## Capacity and zonal resilience

Use subnets in multiple AZs with sufficient free IP address headroom for load balancer scaling and replacement. Ensure target capacity can serve load if one AZ is impaired. Cross-zone load balancing affects target distribution and data transfer; understand the current defaults and target-group behavior rather than assuming all configurations behave identically.

Load balancer availability does not compensate for a single-AZ backend, a single database, or a shared downstream bottleneck. Include target capacity, subnet capacity and dependency capacity in the availability model.

## Deployment and draining

During rolling deployment, new targets must become healthy before old targets are drained. Align:
- Application startup and readiness.
- Target-group health-check interval and thresholds.
- ASG health-check grace period.
- Deregistration delay.
- Application graceful shutdown and request timeout.
- Client keep-alive and WebSocket/gRPC behavior.

Test long-lived connections and in-flight requests. A too-short drain can terminate valid work; a too-long drain can delay replacement and increase deployment time.

## Status-code and target-health diagnosis

- **502:** target reset, malformed response, TLS/protocol mismatch or target-side failure.
- **503:** no healthy/available target or listener/target configuration issue.
- **504:** target did not respond before timeout; investigate application and dependency latency.
- **Unhealthy target:** check reason code, health path/port, SG/NACL, listener protocol, app bind address and readiness.
- **Intermittent resets:** correlate client, load balancer and target logs; inspect idle timeout, keep-alive and backend saturation.
- **Wrong client IP:** inspect proxy chain and source-IP preservation configuration.

Do not map a status code to one root cause without corroborating target health, access logs, metrics and application traces.

## Security boundary

Expose only intended listener ports. For ALB, restrict target security groups to the ALB security group where supported. Keep targets private and prevent direct paths that bypass WAF/authentication. Use WAF at the appropriate application edge and log requests with sensitive data redacted. NLB security group support and source behavior depend on configuration; validate before designing target rules.

## Terraform engineering notes

Define load balancer, subnet mappings, listeners, certificates, target groups, health checks, listener rules, security groups and access logging separately. Explicitly set deletion protection for production where appropriate. Review listener rule priorities, target type, health-check protocol/path, TLS policy and subnet selection. Avoid Terraform drift caused by manual console changes to controller-managed resources.

## Production readiness checklist

- [ ] Correct LB type selected for protocol and routing needs.
- [ ] Multi-AZ subnets have sufficient IP headroom.
- [ ] Targets have capacity for zonal loss and rolling deployments.
- [ ] Health checks represent readiness and are not dependency-amplifying.
- [ ] TLS certificates, renewal and security policies are managed.
- [ ] Target SG ingress is restricted to the intended LB path.
- [ ] WAF/authentication cannot be bypassed through direct targets.
- [ ] Client IP and forwarded-header trust model is explicit.
- [ ] Deregistration, draining and long-lived connections are tested.
- [ ] Access logs, metrics and alarms support incident diagnosis.
- [ ] LCU/NLCU, data transfer, public IPv4 and logging costs are understood.

## Official references

- [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Gateway Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html)
- [Target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [ALB access logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)



---

# Advanced engineering deep dive — load-balancer behavior and traffic operations

## 14. Choose the load balancer from the traffic contract

Application Load Balancer (ALB), Network Load Balancer (NLB) and Gateway Load Balancer (GWLB) solve different problems. Selection should begin with protocol, client behavior, target type, routing needs, source-address requirements, TLS termination, inspection and failure behavior—not with a generic preference for one product.

| Dimension | ALB | NLB | GWLB |
|---|---|---|---|
| Primary layer | HTTP/HTTPS and gRPC-aware application routing | TCP, UDP, TLS and supported low-level flows | Transparent appliance traffic steering |
| Routing | Host, path, header, query and other HTTP rules | Listener/port/protocol-oriented | GENEVE to registered appliances |
| Typical use | Web/API ingress, microservices | High-performance L4, static IP needs, non-HTTP | Firewall and network virtual appliance fleets |
| Client identity | HTTP forwarding headers; preserve/interpret carefully | Source IP behavior depends on target type and configuration | Depends on appliance and encapsulated flow |

Understand TLS termination. If TLS terminates at ALB, the target may receive HTTP or re-encrypted HTTPS. The trust boundary, certificate lifecycle and application's view of the original scheme must be explicit. Forwarded headers must be trusted only when inserted by a trusted proxy path.

## 15. ALB request processing and rule design

An ALB listener accepts a protocol/port and evaluates listener rules by priority. Rules can match host, path, HTTP headers, query strings, source IP and method depending on supported conditions. A default action handles unmatched requests. Rules should be ordered deliberately: specific routes before broad catch-all behavior.

Target groups define destination type, protocol, port, health checks, stickiness and attributes. Targets may be instances, IP addresses or Lambda depending on target group type. The target registration model changes operational responsibility: instance targets couple routing to instances; IP targets support containers and pod IPs but require address lifecycle management.

For microservices, keep routing rules reviewable and avoid turning one ALB into an unbounded application routing control plane. Separate ingress boundaries where teams, trust levels or blast radii differ.

## 16. Health checks are admission control

A target being registered does not mean it should receive traffic. Health checks determine whether the load balancer considers a target eligible. Configure protocol, port, path, matcher, interval, timeout, healthy/unhealthy thresholds and success response carefully.

A health endpoint should indicate readiness to serve the traffic routed to that target. A shallow process-is-alive endpoint can pass while the application cannot serve requests. Conversely, a health endpoint that depends on every downstream service can cause fleet-wide removal during a partial dependency outage and amplify the incident.

Separate liveness from readiness in the application design. Readiness should fail when the instance cannot safely serve new work; liveness should indicate whether the process needs restart. Do not make health checks so sensitive that brief dependency latency removes every target simultaneously.

Troubleshoot unhealthy targets by checking target health reason, target port, SG references, NACLs, route, listener binding, application logs, health path and response matcher. For IP targets, verify that the registered address still belongs to the intended workload.

## 17. Connection lifecycle, draining and stickiness

Deregistration delay allows in-flight requests to complete before a target is removed, within configured limits. It must align with application request duration and shutdown behavior. Long-lived connections, WebSockets, streaming and gRPC require explicit consideration; a default HTTP request assumption is insufficient.

A safe termination sequence is: stop accepting new work, deregister or mark unready, allow in-flight work to drain, finish or checkpoint background jobs, flush telemetry, then terminate. If the application exits before the drain completes, users still see resets.

Stickiness can improve session affinity but reduces balancing flexibility and can create hot targets. Prefer stateless application sessions or shared session stores. If stickiness is required, understand cookie duration, target replacement and failover behavior.

## 18. TLS, certificates and security boundaries

Use ACM-managed certificates where supported and define certificate renewal/rotation ownership. TLS policy selection must balance client compatibility with current security standards. For end-to-end encryption, decide whether the target connection is HTTP or HTTPS and how target certificate validation and application identity are handled.

Security groups on ALB and targets should express the intended path: clients to ALB listener; ALB security group to target port and health-check port. Avoid opening target ports to the entire internet merely because the ALB is public. NLB security-group capabilities depend on how the NLB was created and its configuration; do not assume ALB rules apply identically.

Use WAF where application-layer filtering is required and understand that it is an additional control, not a replacement for application validation. Access logs should be protected and retained according to data classification.

## 19. Cross-zone, zonal behavior and resilience

Understand cross-zone load balancing behavior for the specific load balancer type and configuration. A target group with uneven target distribution can produce uneven load if cross-zone behavior is disabled or constrained. Multi-AZ load balancers still depend on healthy targets and subnet capacity in each enabled AZ.

For NLB, zonal DNS and client DNS caching can affect failover behavior. Static IP or Elastic IP requirements influence architecture. ALB subnet selection needs adequate free IP addresses for scaling and maintenance; undersized subnets can cause load balancer capacity problems even when application targets are healthy.

Design for target failure, AZ impairment, deployment surge and connection draining. A load balancer does not create application availability if every target shares one dependency or one AZ.

## 20. Observability and incident diagnosis

Correlate load balancer metrics with target health, application telemetry and access logs. Important signals include request count, target response time, HTTP code counts, connection errors, rejected connections, active/new flows and healthy/unhealthy host counts as applicable to the LB type.

Use access logs to inspect request path, target, response codes and timing. Protect logs because URLs, headers or client metadata may contain sensitive information depending on application behavior. Avoid logging secrets in query strings.

### Runbook — ALB returns 5xx
1. Separate load-balancer-generated errors from target-generated errors using metrics and access logs.
2. Inspect target health and reason codes.
3. Check target response time, application logs and dependency latency.
4. Confirm listener rule priority and default action.
5. Confirm target port, protocol, SG path and health-check configuration.
6. Compare healthy target count across AZs.
7. Check recent deployments, target registration and deregistration events.
8. Roll back the application or listener change if evidence identifies it as the trigger.

### Runbook — Targets are unhealthy but direct host test succeeds
1. Test the exact health-check path, port and protocol from a network location matching the load balancer path.
2. Verify the application binds to the target interface, not only loopback.
3. Check SG references and NACL return traffic.
4. Confirm matcher and redirect behavior; a redirect may not match configured success codes.
5. Check TLS certificate/protocol expectations and target type.
6. Verify the registered IP/port still points to the intended task or pod.

### Runbook — Users see resets during deployment
1. Inspect deregistration delay and target draining state.
2. Check application shutdown hooks and maximum request duration.
3. Confirm deployment removes targets from service before process exit.
4. Check keep-alive, WebSocket and gRPC behavior.
5. Adjust drain and shutdown timing based on measured request lifetimes.
6. Re-run deployment with synthetic long-running requests.

## 21. Terraform and console lab acceptance criteria

A complete lab should create an isolated VPC or use an explicitly disposable existing network, deploy two targets across AZs, create a target group and health check, attach an ALB with listener rules, configure narrowly scoped SGs, enable access logging if the lab includes a protected log bucket, and expose DNS output. The lab must demonstrate a healthy target, an intentionally unhealthy target, rule routing and safe target draining.

Terraform should separate load balancer, listener, listener rules, target groups, target attachments, security groups and log delivery permissions. Pin provider versions, make subnets and certificate ARNs explicit inputs, avoid embedding private keys, and validate the plan for internet exposure. Verify target health and HTTP responses after apply. Cleanup must remove attachments/listeners before the load balancer and account for retained logs.

## 22. Senior design questions

- When is ALB the wrong choice even for a web application?
- How do you preserve the original client IP and scheme safely through multiple proxies?
- Why can all targets become unhealthy during a database outage, and how do you prevent cascading failure?
- How do long-lived connections change deployment draining?
- What is the operational difference between instance and IP target types?
- How do subnet IP exhaustion and cross-zone behavior affect load balancer availability?
- How would you design ingress for public APIs and private internal services with different trust boundaries?


## 23. Guided AWS Console lab — ALB listener and target health

**Objective:** Build a small ALB path with two disposable targets and learn how listener rules, target registration and health checks interact.

### Console procedure
1. Prepare a disposable VPC with public subnets in at least two AZs and target instances in private subnets where possible. Ensure subnet free IP capacity is adequate.
2. Open **EC2 → Target Groups → Create target group**. Choose Instances or IP addresses according to the lab target model, select HTTP, set the target port and configure a health-check path that returns the configured success code.
3. Register two disposable targets and confirm their ports. Create a target security group that allows the application port only from the ALB security group.
4. Open **EC2 → Load Balancers → Create load balancer → Application Load Balancer**. Select internet-facing only if the lab requires public access. Choose the public subnets and a dedicated ALB security group.
5. Add an HTTP listener for the lab. In production, use HTTPS with an ACM certificate and a current TLS policy; do not send sensitive traffic over plain HTTP.
6. Set the listener default action to forward to the target group. Add a second rule with a path condition if testing path-based routing.
7. Wait for targets to become healthy. Inspect each target's health reason and compare with application logs.
8. Stop the test process on one target and observe it become unhealthy; restart it and verify recovery. Observe how deregistration affects active connections.

### Validation and cleanup
Verify listener rule priority, target health, security-group references and actual HTTP response. Delete the ALB, listeners and target group, then terminate targets and remove lab security groups/network resources.


## 24. Terraform lab — Application Load Balancer with target group

This example uses existing public subnet IDs and an existing target security group. The target security group must allow the application port from the ALB security group; do not allow the whole internet directly to the targets.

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
variable "vpc_id" {
  type = string
}
variable "public_subnet_ids" {
  type        = list(string)
  description = "Subnets in at least two AZs with adequate free IPs"
}
variable "target_instance_ids" {
  type        = list(string)
  description = "Disposable test targets listening on port 80"
}
resource "aws_security_group" "alb" {
  name        = "tier1-alb-lab"
  description = "Public HTTP lab ingress"
  vpc_id      = var.vpc_id
  ingress {
    description = "Lab HTTP ingress; restrict source CIDRs further where possible"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
resource "aws_lb" "app" {
  name               = "tier1-alb-lab"
  internal           = false
  load_balancer_type = "application"
  subnets            = var.public_subnet_ids
  security_groups    = [aws_security_group.alb.id]
}
resource "aws_lb_target_group" "app" {
  name     = "tier1-lab-targets"
  port     = 80
  protocol = "HTTP"
  vpc_id   = var.vpc_id
  health_check {
    enabled             = true
    path                = "/"
    protocol            = "HTTP"
    matcher             = "200-399"
    healthy_threshold   = 3
    unhealthy_threshold = 3
    interval            = 30
    timeout             = 5
  }
}
resource "aws_lb_target_group_attachment" "app" {
  for_each         = toset(var.target_instance_ids)
  target_group_arn = aws_lb_target_group.app.arn
  target_id        = each.value
  port             = 80
}
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
output "load_balancer_dns_name" {
  value = aws_lb.app.dns_name
}
output "target_group_arn" {
  value = aws_lb_target_group.app.arn
}
~~~

**Lab-only warning:** This intentionally exposes HTTP to the internet for a disposable demonstration. Production public applications should use HTTPS with ACM, a reviewed TLS policy, WAF where appropriate, access logging, restricted target security groups and an explicit client-to-target trust model. The target security group rule is an external prerequisite and is not created here.

Verify target health and request behavior before cleanup. Remove listener and target attachments before deleting the ALB and target group. This example is unvalidated and does not implement production TLS or logging.
