# Amazon Route 53 — Complete DevOps Engineering Guide

> **Outcome:** Be able to design DNS for public and private applications, explain resolution end-to-end, operate health checks and failover, build the configuration in the console and Terraform, troubleshoot real incidents, and answer practical interview questions.

## 1. Why DNS matters

DNS translates names such as `api.example.com` into records clients can use to reach services. Route 53 is AWS's managed authoritative DNS service, domain registrar integration and DNS health-check/routing platform. It is not a load balancer: it answers DNS queries with records, while clients then connect to the returned endpoint.

Typical uses:
- Public website and API name resolution.
- Private DNS names for services reachable only inside VPCs.
- Weighted, latency, geolocation, geoproximity and failover routing.
- Health-check-driven DNS answers.
- Alias records to AWS resources such as ALB, CloudFront, API Gateway and S3 website endpoints.
- Domain registration and DNSSEC signing.

**DNS is cached.** A routing change does not instantly move every client. Resolver caches, operating-system caches, browser caches and application connection pools all affect convergence.

## 2. DNS fundamentals you must know

| Term | Meaning |
|---|---|
| Domain / zone | Administrative namespace, e.g. `example.com`. |
| Hosted zone | Route 53 container for records and zone-level settings. |
| Authoritative name server | Server that publishes the zone's records. |
| Recursive resolver | Resolves on behalf of a client and caches answers. |
| TTL | How long a resolver may cache a record. |
| A / AAAA | IPv4 / IPv6 address records. |
| CNAME | Alias from one DNS name to another; generally cannot be used at a zone apex. |
| NS | Name-server delegation records. |
| SOA | Zone authority metadata. |
| MX / TXT | Mail routing and text data such as SPF/verification. |
| SRV | Service location metadata. |
| Alias | Route 53-specific target mapping to supported AWS resources or records. |

### Recursive resolution path

1. A client asks its configured recursive resolver for `www.example.com`.
2. If the resolver has no valid cache entry, it follows DNS delegation from root to the TLD and then the domain's authoritative name servers.
3. Route 53 authoritative DNS returns the matching record according to the record name, type, routing policy and health state.
4. The recursive resolver caches the answer for the TTL and returns it to the client.
5. The client connects to the returned endpoint. DNS success does not prove the endpoint, TLS certificate, security group or application is healthy.

### Hosted-zone delegation

When a public hosted zone is created, Route 53 assigns name servers. The registrar or parent DNS zone must delegate the domain to those name servers. Creating records in a hosted zone without correct delegation does not make them publicly resolvable. Verify delegation with `dig NS example.com` and `dig +trace example.com`.

## 3. Public vs private hosted zones

**Public hosted zone:** authoritative answers are available through public DNS resolution. Use it for internet-facing names. The registrar/parent zone must delegate to Route 53.

**Private hosted zone:** answers are visible only through associated VPCs and supported hybrid DNS paths. Associate every VPC that needs the namespace, including cross-account associations where required. VPC DNS support and DNS hostnames must be enabled for normal private DNS behavior.

Private-zone pitfalls:
- A private hosted zone with the same name as a public zone can cause split-horizon behavior.
- A VPC associated with a private zone may return NXDOMAIN for names absent from that private zone rather than falling back to public DNS.
- On-premises clients need deliberate Route 53 Resolver inbound/outbound endpoint and forwarding-rule design.
- Overlapping namespaces and multiple private zones can create confusing resolution precedence.

## 4. Routing policies and selection behavior

| Policy | Use case | Important behavior |
|---|---|---|
| Simple | One answer or basic multi-value answer | No health-aware traffic steering. |
| Weighted | Gradual rollout, A/B split | Assign weights; zero weight can stop selection. |
| Latency | Route to Region with lowest measured latency | Requires records for relevant Regions; not a guarantee of application-level optimality. |
| Failover | Primary/secondary DNS answer | Health evaluation determines primary eligibility. |
| Geolocation | Route based on user location | Requires default record for unmatched locations. |
| Geoproximity | Bias traffic toward geographic resources | Uses traffic-flow/coordinates and bias settings. |
| IP-based | Route based on client resolver source CIDR | Requires accurate CIDR collection configuration. |
| Multivalue answer | Return several healthy record values | Not a substitute for a load balancer. |

**Weighted routing example:** create two records with the same name/type and distinct SetIdentifier values. Assign weights 90 and 10 for a cautious rollout. The percentage is a DNS-answer distribution expectation, not an exact request split: caches and long-lived connections skew observed traffic.

**Failover design:** define a primary record with health evaluation and a secondary record. A health check can test an endpoint, another health check, or CloudWatch alarm. Health-check thresholds and failure detection take time; DNS caches delay client movement. Test failover from multiple resolver networks.

## 5. Alias vs CNAME

- CNAME points one DNS name to another DNS name. It cannot coexist with other record types at the same name and cannot be used at the zone apex.
- Route 53 Alias is an AWS extension that can point at supported AWS resources and certain records. It works at the zone apex for supported targets and can evaluate target health where applicable.
- Alias queries to supported AWS targets do not incur the same per-query charge as ordinary queries to many other record types; verify current pricing.
- Alias does not mean the target is healthy or correctly configured. Validate target permissions, listener, TLS and application.

## 6. Health checks and failover caveats

Route 53 health checks can probe public endpoints, monitor CloudWatch alarms, or aggregate other health checks. A probe checks what it is configured to check—not your entire application.

Production design:
1. Expose a dedicated health endpoint that verifies meaningful dependencies without creating excessive load.
2. Decide whether the check is liveness, readiness or synthetic user-path validation.
3. Avoid declaring a whole Region unhealthy because one optional dependency is degraded.
4. Use multiple health-check regions and sensible thresholds.
5. Alarm on health-check status and compare with application telemetry.
6. Document DNS TTL, resolver cache, client retry and connection reuse effects.

A DNS health check does not terminate existing TCP connections. It changes future DNS answers after health evaluation and cache expiry.

## 7. Security and governance

- Use IAM least privilege for hosted-zone and record changes; separate DNS administrators from application deployers.
- Protect registrar access and domain transfer controls with MFA and tightly controlled recovery methods.
- Enable DNSSEC signing for supported public zones and configure DS records correctly at the registrar/parent zone. Misconfigured DS records can make a domain fail validation.
- Use query logging for private DNS troubleshooting where appropriate; protect log destinations and retention.
- Restrict Resolver endpoints and forwarding rules; they are network infrastructure and should not be broadly reachable.
- Use change review for high-impact records, especially MX, NS, apex and production failover records.

## 8. Console lab: public DNS for an ALB

**Goal:** publish `app.example.com` as an Alias to an existing internet-facing Application Load Balancer.

Prerequisites: a domain you control, an ALB in a healthy state, permission to edit the hosted zone. Avoid purchasing a domain solely for this lab if cost is a concern.

1. Open **Route 53 → Hosted zones** and create a public hosted zone for the domain if one does not exist.
2. Copy the four assigned NS values. At your registrar, replace the domain's authoritative name servers with these values. Do not change registrar glue/delegation blindly; follow the registrar's process.
3. Wait for delegation, then verify from a terminal: `dig NS example.com` and `dig +trace example.com`.
4. In the hosted zone, choose **Create record**. Set record name to `app`, record type A, and enable **Alias**.
5. Choose the Application/Classic Load Balancer target, select the correct Region and ALB.
6. Save. Query `dig app.example.com A`. Confirm the answer is consistent with the ALB's DNS name.
7. Open the hostname in a browser. DNS resolution alone is not enough: verify ALB listener, target health, security groups, application response and TLS certificate.
8. Create an AAAA Alias only if the target and application are intentionally IPv6-ready.
9. To clean up, delete the test record. Keep the hosted zone only if you intend to continue using it; deleting a zone does not cancel a domain registration.

## 9. Terraform lab: hosted zone and ALB Alias

This example assumes an existing ALB and a domain already delegated to the Route 53 name servers. It creates a zone and an Alias record. If the zone already exists, import it or data-source it rather than creating a duplicate.

```hcl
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
  region = var.aws_region
}

variable "aws_region" { type = string }
variable "domain_name" { type = string }
variable "record_name" { type = string }
variable "alb_dns_name" { type = string }
variable "alb_zone_id" { type = string }

resource "aws_route53_zone" "public" {
  name = var.domain_name

  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}

resource "aws_route53_record" "app" {
  zone_id = aws_route53_zone.public.zone_id
  name    = var.record_name
  type    = "A"

  alias {
    name                   = var.alb_dns_name
    zone_id                = var.alb_zone_id
    evaluate_target_health = true
  }
}

output "authoritative_name_servers" {
  value = aws_route53_zone.public.name_servers
}

output "application_fqdn" {
  value = aws_route53_record.app.fqdn
}
```

Example `terraform.tfvars`:

```hcl
aws_region   = "ap-south-1"
domain_name  = "example.com"
record_name  = "app.example.com"
alb_dns_name = "my-alb-123.ap-south-1.elb.amazonaws.com"
alb_zone_id  = "ZXXXXXXXXXXXXX"
```

Run:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
terraform output
dig app.example.com A
terraform destroy
```

The ALB's canonical hosted-zone ID is not its VPC ID or account ID. Obtain the correct value from the ALB data source or AWS output. For reusable production modules, prefer a data source for an existing ALB and validate the Region/zone ID pair. Do not put registrar credentials in Terraform.

### Terraform: weighted rollout extension

Create two `aws_route53_record` resources with identical name/type, distinct `set_identifier` values, and `weighted_routing_policy { weight = ... }`. Both records must point to the intended endpoints. Manage weights through reviewed variables and use application telemetry to decide whether to progress or roll back. DNS weights are not precise per-request traffic controls.

## 10. CLI commands for operations

```bash
# Inspect public delegation and authoritative answers
dig NS example.com
dig +trace app.example.com
dig @ns-123.awsdns-45.net app.example.com A

# Query selected record types
dig app.example.com A
dig app.example.com AAAA
dig example.com MX
dig example.com TXT

# Inspect hosted zones and records
aws route53 list-hosted-zones
aws route53 list-resource-record-sets --hosted-zone-id ZONE_ID

# Inspect health checks
aws route53 list-health-checks
aws route53 get-health-check-status --health-check-id HEALTH_CHECK_ID
```

For API changes, use change batches and inspect the returned change ID. Route 53 changes are asynchronous; poll change status before assuming authoritative propagation is complete.

## 11. Troubleshooting playbook

| Symptom | Likely causes | Evidence / next step |
|---|---|---|
| NXDOMAIN | Wrong delegation, record absent, wrong zone | `dig +trace`; compare registrar NS with hosted-zone NS. |
| Old IP returned | Resolver cache, high TTL, client cache | Query authoritative NS directly; inspect TTL. |
| Works publicly, not in VPC | Private zone association, Resolver path | Check VPC association, DNS attributes and private-zone records. |
| Public name resolves to private IP | Split-horizon record or wrong public record | Query public authoritative NS directly. |
| Failover does not occur | Health check is healthy, wrong association, cached answer | Inspect health-check status and record health evaluation. |
| ALB Alias returns errors | ALB listener/target health/security group/TLS | Test ALB DNS name directly and inspect ALB metrics. |
| DNSSEC validation failure | DS/DNSKEY mismatch or incomplete signing | Check registrar DS and DNSSEC chain; remove incorrect DS only through controlled recovery. |

## 12. Cost, quotas and design trade-offs

Costs can include hosted zones, standard and health-check queries, health checks, Resolver endpoints/rules, query logging and domain registration/renewal. Pricing varies by feature and query volume. Estimate with current AWS pricing rather than assuming DNS is free. High-volume public zones and Resolver endpoints can create recurring charges.

Design trade-offs:
- Low TTL improves change responsiveness but increases query volume and does not guarantee instant cutover.
- Health-check failover improves resilience but can create false failovers if checks are poorly designed.
- Private DNS simplifies service discovery but increases namespace and hybrid-resolution complexity.
- Weighted DNS is useful for coarse rollout, not precise request-level balancing.

## 13. Interview questions and model answers

**Q1. What happens when a user enters a URL?**  
The client asks a recursive resolver. The resolver uses cache or follows DNS delegation to an authoritative server. Route 53 returns a record; the client then connects to the endpoint. DNS only resolves the name; it does not establish application health.

**Q2. Public vs private hosted zone?**  
Public zones answer public DNS queries when delegated. Private zones answer within associated VPCs and connected Resolver paths.

**Q3. Why can't CNAME be used at the zone apex?**  
DNS standards prohibit a CNAME owner name from coexisting with other record types, while the apex must contain SOA and NS. Route 53 Alias provides an AWS-specific alternative for supported targets.

**Q4. Alias vs CNAME?**  
Alias can target supported AWS resources, works at the apex for supported targets, and can evaluate target health. CNAME is a standard DNS record pointing to another hostname.

**Q5. Does weighted routing send exactly 10% of HTTP requests to a target?**  
No. It influences DNS answers. Caching, resolver behavior and connection reuse mean actual request distribution can differ.

**Q6. How does failover work?**  
Route 53 evaluates the configured health check and chooses eligible primary/secondary records for DNS responses. Existing connections are unaffected and caches delay client changes.

**Q7. How would you troubleshoot intermittent DNS resolution?**  
Compare recursive and authoritative answers, inspect TTLs, run `dig +trace`, check delegation and private-zone associations, then inspect Resolver forwarding and client caching.

**Q8. How do hybrid clients resolve private Route 53 names?**  
Use Resolver inbound endpoints for on-premises-to-AWS queries and outbound endpoints plus forwarding rules for AWS-to-on-premises queries, with network routes and security groups permitting DNS.

**Q9. What is DNSSEC?**  
It adds cryptographic validation to DNS data. Route 53 signs supported zones; the DS record at the parent/registrar must correctly link the trust chain.

**Q10. Route 53 vs ALB?**  
Route 53 selects DNS answers and supports DNS routing policies. ALB operates at HTTP/HTTPS request level and routes live connections to targets.

**Q11. Can a health check detect a database failure?**  
Only if the endpoint or alarm being checked meaningfully represents that failure. Avoid coupling DNS health to a fragile dependency without understanding blast radius.

**Q12. How would you perform a canary release with Route 53?**  
Use weighted records with separate identifiers and endpoints, start with a small weight, observe application-level metrics, and increase or revert. Account for TTL and caching.

**Q13. Why does a record update appear not to work?**  
The change may still be propagating, delegation may be wrong, or recursive caches may retain an old answer until TTL expiry.

**Q14. How do you secure DNS changes?**  
Least-privilege IAM, change review, protected registrar access, DNSSEC, logging and separation of duties.

**Q15. What is the difference between DNS failover and application failover?**  
DNS failover changes future name resolution. Application failover may involve compute, data replication, state recovery and traffic shifting; DNS alone cannot perform those tasks.

## 14. Senior DevOps design exercise

Design `api.example.com` across two AWS Regions:
- Public Route 53 zone with latency or failover records.
- Regional ALBs with healthy targets and valid certificates.
- Independent health checks that reflect user-visible readiness.
- Data replication and a documented RPO/RTO strategy.
- Low enough TTL for the business objective, while recognizing resolver caching.
- Synthetic probes from multiple locations and alarms for DNS/ALB/application health.
- Runbook for failover, failback, data consistency and customer communication.

Explain what happens to in-flight requests, how stale DNS is handled, how you prevent split-brain writes, and how you prove recovery.

## 15. Production readiness checklist

- [ ] Correct registrar delegation and authoritative NS verified.
- [ ] Public/private namespace design documented.
- [ ] TTL chosen based on operational requirements.
- [ ] Routing policy matches the application failover objective.
- [ ] Health checks test meaningful readiness and avoid false positives.
- [ ] TLS, ALB, target health and security groups validated independently.
- [ ] IAM permissions and registrar access tightly controlled.
- [ ] DNSSEC chain validated if enabled.
- [ ] Query logs/metrics and alerting configured as required.
- [ ] Failover and failback tested, including cache and client behavior.
- [ ] Cost and renewal ownership documented.

## 16. Official documentation

- [Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [Route 53 Terraform resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_zone)
