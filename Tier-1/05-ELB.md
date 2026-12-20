# Elastic Load Balancing: Traffic Engineering Textbook

> Learn how AWS distributes traffic, detects unhealthy targets, terminates TLS, scales front doors and integrates with container platforms.

## 1. Why load balancing exists

A load balancer provides a stable entry point for a changing set of backend targets. It distributes connections or requests, performs health checks, supports availability across Availability Zones and provides a place to apply routing and TLS policy. It does not make an unhealthy application healthy; it detects and routes around failures according to configured health semantics.

The traffic path is typically client → DNS → load balancer listener → listener rule → target group → target. The response path and source identity depend on load balancer type, target type, protocol and client-IP preservation settings.

## 2. Load balancer families

### Application Load Balancer (ALB)

ALB operates at Layer 7 for HTTP/HTTPS and supports host-based, path-based, header/query-based and other rule conditions. It is a common choice for web applications, APIs, microservices and ingress integrations.

Capabilities include TLS termination, redirects, fixed responses, weighted forwarding, authentication integrations and WebSocket support. ALB can route to instance, IP and Lambda targets. Choose it when request-aware routing is required.

### Network Load Balancer (NLB)

NLB operates at Layer 4 for TCP, UDP and TLS use cases. It is designed for high-performance connection handling and static IP options. It is appropriate for non-HTTP protocols, source IP-sensitive designs and workloads that need Layer 4 behaviour.

TLS termination at NLB changes where encryption is decrypted and how certificates are managed. Understand client IP preservation, proxy protocol and target type behaviour before selecting it.

### Gateway Load Balancer (GWLB)

GWLB is used to deploy and scale virtual network appliances such as firewalls and inspection systems. It uses GENEVE encapsulation and endpoint-based insertion patterns. It is not a general-purpose web load balancer.

## 3. Core components

- **Load balancer:** the regional service endpoint spanning configured AZ subnets.
- **Listener:** protocol and port that accepts connections.
- **Listener rules:** conditions and actions, primarily relevant to ALB.
- **Target group:** registered targets and health-check configuration.
- **Target:** instance, IP, Lambda or supported service target.
- **Health check:** periodic probe used to determine target health.
- **Security group:** network access control for ALB and, where supported, NLB.
- **Certificate:** TLS identity used by HTTPS/TLS listeners.

A listener can forward to a target group, redirect or return a fixed response. ALB rules are evaluated by priority. Default rules catch requests that do not match explicit rules.

## 4. Target types and registration

Instance targets register EC2 instances; IP targets register private IP addresses and are useful for containers or on-premises targets reachable from the VPC; Lambda targets integrate with Lambda invocation. Choose a target type based on how the workload is addressed and how lifecycle is managed.

For EKS, AWS Load Balancer Controller can provision ALBs or NLBs from Kubernetes resources. The controller's IAM role, subnet discovery tags, security groups and target mode must be configured correctly. Do not assume creating an Ingress object alone guarantees a working public endpoint.

## 5. Health checks

Health checks are a major source of operational mistakes. A health check must represent whether a target can safely receive traffic, not merely whether a TCP port is open.

Design:
- A dedicated health endpoint where possible.
- Correct protocol, port, path and success matcher.
- A timeout shorter than the interval.
- Thresholds appropriate to startup and failure detection needs.
- A response that validates essential dependencies without creating cascading load.

A target can be unhealthy because of path mismatch, authentication, redirect, security group, NACL, host firewall, application startup, dependency failure or an overly strict matcher. Health check success is not a substitute for end-to-end synthetic monitoring.

## 6. Routing and protocol behaviour

ALB rules can route by hostname, path and supported HTTP attributes. Use explicit priorities and a safe default action. Weighted target groups can support gradual rollout, but rollback and session behaviour must be designed.

NLB forwards transport traffic and has different connection semantics. Source IP preservation and proxy protocol configuration affect what the application sees. Do not enable Proxy Protocol v2 unless the target understands it.

For long-lived connections, consider deregistration delay, idle timeout, keepalive, application graceful shutdown and client retry behaviour. A load balancer can stop sending new traffic while existing connections remain for a configured drain period.

## 7. TLS and certificates

Use ACM for managed certificates where supported. Terminate TLS at ALB when HTTP-aware routing and centralised certificate management are useful. Use end-to-end encryption or re-encryption to targets when threat model or compliance requires it.

Review:
- Certificate domain coverage and renewal.
- Listener security policy and protocol versions.
- TLS termination boundary.
- Backend protocol and certificate validation expectations.
- Client certificate authentication requirements where applicable.
- Logging and access to private keys (ACM-managed keys are not exported).

TLS at the load balancer does not automatically encrypt traffic from the load balancer to the target.

## 8. Security architecture

For an internet-facing ALB, allow inbound traffic only on intended listener ports from approved sources (often the internet for public websites). Allow backend target ingress from the ALB security group rather than broad CIDRs. Keep targets in private subnets when direct internet access is not required.

For internal load balancers, place them in private subnets and scope client access to intended network zones. Review WAF integration, authentication, rate limiting and application-layer protections separately.

## 9. Availability and scaling

Deploy across at least two AZs for production. Ensure target capacity exists in each enabled AZ. Cross-zone load balancing behaviour and cost differ by load balancer type and configuration; understand the current defaults and implications.

Scaling the load balancer does not scale the application. Coordinate target capacity with Auto Scaling, ECS or EKS. Avoid a design where the ALB is healthy but all targets are overloaded. Monitor request count, latency, target response time, rejected connections, active connections and unhealthy target count.

## 10. Observability

Use CloudWatch metrics for load balancer and target group health. Enable access logs for request-level investigation where appropriate. ALB access logs help inspect request path, target selection, status codes and timing. NLB logs/metrics differ by feature and configuration.

Correlate:
- Load balancer metrics and access logs.
- Target health reason codes.
- Application logs and traces.
- Deployment events.
- Auto Scaling/EKS events.
- Security group and route changes in CloudTrail.

## 11. Troubleshooting runbooks

### ALB returns 502

Check target protocol/port, application listener, target reset, TLS/backend protocol mismatch, target response behaviour and application logs. Confirm target health and whether the target closes connections unexpectedly.

### ALB returns 503

Check whether a healthy target is registered and available, listener forwarding action and target group state. Verify deployment did not deregister all targets simultaneously.

### ALB returns 504

Check target response time, application dependency latency, network path, timeout settings and whether the backend is accepting connections. A 504 often indicates the target did not respond within the expected time.

### Targets are unhealthy

Inspect the exact health-check reason, configured path/port/protocol, security group ingress from the load balancer, NACL return path, host firewall, application readiness and AZ placement.

### Traffic reaches only one AZ

Check enabled subnets, target registration/AZ coverage, cross-zone settings, subnet IP capacity and application fleet distribution.

## 12. Console lab: ALB and target group

1. Create a disposable VPC with two public subnets across AZs and two private target subnets.
2. Launch two test web servers in private subnets with a security group allowing HTTP only from the ALB security group.
3. Create an ALB in the public subnets.
4. Create an instance target group on the application's listening port.
5. Configure a health check path that returns a successful response without authentication.
6. Register targets and wait for healthy status.
7. Create an HTTP listener for the lab; for production use HTTPS and a managed certificate.
8. Test the ALB DNS name and inspect access logs/metrics if enabled.
9. Stop one test server and observe health transition and traffic behaviour.
10. Restore it and verify recovery.

**Cleanup:** Delete listener/rules, ALB, target group, instances, security groups and lab networking in dependency order. Load balancers and related resources incur charges while provisioned.

## 13. CLI lab

```bash
aws elbv2 describe-load-balancers
aws elbv2 describe-listeners --load-balancer-arn <alb-arn>
aws elbv2 describe-rules --listener-arn <listener-arn>
aws elbv2 describe-target-groups --load-balancer-arn <alb-arn>
aws elbv2 describe-target-health --target-group-arn <target-group-arn>
```

Use exact ARNs from your account. Target health reason codes are often more useful than repeatedly changing security group rules.

## 14. Terraform lab: ALB skeleton

This example creates an ALB, target group and HTTP listener. It assumes an existing VPC and two public subnet IDs. It intentionally uses HTTP for a disposable lab only.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}
provider "aws" { region = "us-east-1" }

variable "vpc_id" { type = string }
variable "public_subnet_ids" { type = list(string) }
variable "alb_security_group_id" { type = string }

resource "aws_lb" "web" {
  name               = "web-lab-alb"
  load_balancer_type = "application"
  internal           = false
  subnets            = var.public_subnet_ids
  security_groups    = [var.alb_security_group_id]
}

resource "aws_lb_target_group" "web" {
  name        = "web-lab-targets"
  port        = 8080
  protocol    = "HTTP"
  vpc_id      = var.vpc_id
  target_type = "instance"

  health_check {
    enabled             = true
    protocol            = "HTTP"
    path                = "/health"
    matcher             = "200"
    interval            = 30
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.web.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}
```

You must separately create target registrations and security group rules. For production add HTTPS, ACM certificate, TLS policy, WAF if required, access logs, deletion protection, alarms and a reviewed deployment strategy. Run Terraform format, validate and plan before apply.

## 15. Production design and cost

- Use multi-AZ subnets and sufficient target capacity.
- Separate public ingress from application/data subnets.
- Restrict target ingress to the load balancer security group.
- Use HTTPS with managed certificates and reviewed TLS policies.
- Design health checks for readiness, not superficial liveness.
- Drain targets gracefully during deployments.
- Enable logs and alarms with cost/retention controls.
- Review LCU/NLCU, processed bytes, hours, cross-zone traffic and data transfer.
- Protect production load balancers against accidental deletion.

## 16. Interview questions

**ALB vs NLB?** ALB understands HTTP requests and routes using Layer 7 attributes; NLB handles Layer 4 traffic and is suited to TCP/UDP/TLS connection workloads.

**Why can an ALB be healthy while the application is down?** The health check may be too shallow, target group may cover only one component, or synthetic user paths/dependencies may fail while the probe succeeds.

**What is deregistration delay?** A drain period that allows existing requests/connections to complete before a target is fully removed.

**Why is a target unhealthy even though curl works locally?** The ALB-to-target path, health path, port, security group, NACL, host firewall or matcher may differ from the local test.

**How do you deploy without downtime?** Maintain healthy capacity, use rolling or weighted rollout, health checks, connection draining, readiness gates and rollback.

## 17. Completion criteria

You can choose a load balancer type, explain listener and target group behaviour, design health checks, configure TLS, trace a 502/503/504, integrate EKS ingress and implement an ALB safely.

## 18. Official references

- [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [ALB guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [NLB guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
- [Target health](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [ALB access logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
- [Terraform ELBv2 resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb)
