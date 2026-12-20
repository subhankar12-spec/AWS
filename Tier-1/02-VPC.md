# Amazon VPC — Network Architecture and Operations Handbook

> Standalone engineering reference for DevOps, Cloud and Platform Engineers. The consolidated material below is expanded with packet-path diagnostics, production routing and operational design.



---

# Consolidated source 1

# Amazon VPC — Production Engineering Handbook

## 1. Mental model

Amazon Virtual Private Cloud (VPC) is a logically isolated network in an AWS Region. A VPC spans Availability Zones (AZs) within that Region. Subnets are AZ-scoped. VPC design is not just CIDR allocation: it is the combined behavior of IP addressing, route tables, gateways, security controls, DNS, service endpoints and hybrid connectivity.

Think in terms of a packet path:

**source ENI → subnet route table → applicable network/security controls → destination ENI or gateway/service**

A route being present does not prove traffic is allowed. A security group allowing traffic does not create a route. DNS resolution does not prove the resolved endpoint is reachable.

## 2. Addressing and subnet design

A VPC has one primary IPv4 CIDR and may have secondary CIDRs. Choose non-overlapping ranges with on-premises, peered VPCs, Transit Gateway networks, VPN clients and future growth in mind. Overlap makes routing and connectivity harder; do not choose a CIDR solely because it is convenient for a small lab.

A subnet is associated with one AZ and one route table at a time. A subnet is called public when its route table has a route to an Internet Gateway (IGW); instances still need appropriate public addressing and security rules for internet reachability. A subnet without an IGW route is commonly called private. A private subnet may use NAT for outbound IPv4 internet access.

Typical production layout:
- Public edge subnets across at least two AZs for internet-facing load balancers and NAT gateways.
- Private application subnets across multiple AZs.
- Isolated data subnets with no general internet route.
- Dedicated endpoint/inspection subnets where justified.

Do not confuse subnet labels with enforcement. Route tables and security controls determine actual reachability.

### CIDR planning

For IPv4, AWS reserves five addresses in each subnet. Account for node/pod IP demand, load balancers, interface endpoints, scaling headroom and replacement capacity. EKS VPC CNI can consume many VPC addresses; plan pod density and subnet capacity before cluster creation. Secondary CIDRs or dedicated pod subnets may be appropriate depending on architecture.

## 3. Route tables and routing

Each subnet uses an associated route table. The VPC has a main route table, but production designs commonly use explicit associations so routing intent is reviewable.

Routes have a destination and target. Common targets:
- `local`: VPC-local routing.
- Internet Gateway: internet connectivity for public IPv4/IPv6 patterns.
- NAT Gateway: outbound IPv4 internet access from private subnets.
- Transit Gateway: centralized routing between VPCs and networks.
- VPC peering: point-to-point VPC routing.
- Virtual private gateway: Site-to-Site VPN connectivity.
- Gateway/interface endpoint: private access to supported AWS services.
- Egress-only Internet Gateway: outbound-only IPv6 internet routing.

Routing uses the most specific matching route. Route propagation and static routes must be understood together in hybrid designs. A route target can be healthy while a downstream firewall, NACL or security group blocks the flow.

## 4. Internet Gateway and NAT

An IGW attaches to a VPC and supports internet connectivity for resources with suitable routes and addressing. A public IPv4 route alone is insufficient if the instance has no public IPv4 address or the security controls deny traffic.

A NAT Gateway enables instances in private subnets to initiate outbound IPv4 connections without accepting unsolicited inbound internet connections through that NAT path. It does not replace security groups, and it is not a general inbound proxy.

Production considerations:
- Deploy NAT Gateways per AZ when AZ fault isolation and cross-AZ data charges justify the cost.
- Route each private subnet to a NAT Gateway in the same AZ where practical.
- Use VPC endpoints for supported AWS services to reduce NAT dependency and improve private access.
- Monitor NAT bytes, connection errors and port allocation metrics.
- Understand that NAT Gateway is billed for hours and data processing.

NAT is not required for every private workload. A workload that only accesses private endpoints may not need general internet egress.

## 5. Security groups and network ACLs

### Security groups
Security groups are stateful, ENI-associated virtual firewalls. They contain allow rules only. Return traffic for an allowed connection is automatically permitted by state tracking.

Use security-group references to express workload relationships where supported: for example, allow application traffic to database port only from the application security group. Avoid broad CIDR ingress such as 0.0.0.0/0 except for intentionally public endpoints and required ports.

### Network ACLs
Network ACLs are stateless subnet-level filters with allow and deny rules. Inbound and outbound rules are evaluated independently in rule-number order. Ephemeral ports and return traffic must be considered explicitly.

Security groups are usually the primary workload firewall. NACLs are useful for coarse subnet-level controls and explicit deny cases, but complex NACLs increase troubleshooting complexity.

## 6. DNS and DHCP

VPC DNS attributes include DNS resolution and DNS hostnames. Route 53 Resolver provides DNS resolution within VPCs and supports hybrid DNS patterns through inbound/outbound endpoints and forwarding rules.

Understand:
- Private hosted zones and VPC associations.
- Public hosted zones and internet DNS.
- Resolver endpoints for hybrid DNS.
- DHCP option sets and domain search configuration.
- DNS caching and TTL behavior.
- PrivateLink private DNS and endpoint-specific resolution.

A common incident is a private service hostname resolving to an unexpected public or private address due to hosted-zone association, resolver rules or private DNS configuration.

## 7. VPC endpoints and PrivateLink

VPC endpoints provide private connectivity to supported AWS services without requiring public internet routing for that path.

- **Gateway endpoints:** for supported services such as S3 and DynamoDB; route-table based.
- **Interface endpoints:** powered by PrivateLink; create endpoint network interfaces in selected subnets and use security groups.
- **Gateway Load Balancer endpoints:** used in supported inspection architectures.

Endpoint policies can restrict requests through an endpoint, but do not replace IAM or resource policies. For S3, check route-table association, endpoint policy, bucket policy and identity policy. Interface endpoints require DNS and security-group reachability to endpoint ENIs.

## 8. VPC peering, Transit Gateway and hybrid connectivity

VPC peering is a one-to-one connection between VPCs. It is not transitive. Route tables on both sides must be configured, and overlapping CIDRs prevent normal peering connectivity.

Transit Gateway is a regional network hub for connecting many VPCs and VPNs. Use route tables and attachment associations/propagations to segment routing domains. Plan inspection, shared services, centralized egress and failure domains deliberately.

Site-to-Site VPN provides encrypted connectivity over the internet. Direct Connect provides dedicated private connectivity to AWS locations; it is not inherently encryption. VPN over Direct Connect may be used when encryption is required. Hybrid designs need routing, BGP, DNS, MTU and failover planning.

## 9. Load balancer and container integration

ALB/NLB subnets must have sufficient free IP capacity. EKS load balancers use subnet discovery and tagging conventions depending on controller and configuration. Security-group rules must permit load balancer-to-target traffic and health checks. Cross-zone behavior, target type and client source IP behavior differ by load balancer type.

For EKS, understand VPC CNI allocation, ENI/IP limits, pod density, prefix delegation, custom networking and subnet exhaustion. A pod IP shortage can look like a Kubernetes scheduling failure even when CPU and memory are available.

## 10. Observability and troubleshooting

Useful evidence:
- VPC Flow Logs for accepted/rejected traffic metadata.
- Reachability Analyzer for supported static network-path analysis.
- Route table and subnet association inspection.
- Security group and NACL rule review.
- DNS query tests and Resolver query logs where configured.
- NAT Gateway and endpoint metrics.
- CloudTrail for network configuration API changes.

Flow Logs are not packet captures and do not prove application-layer success. Reachability Analyzer does not validate every runtime dependency or application protocol.

### Packet-path checklist

1. Confirm source/destination IP, protocol and port.
2. Confirm DNS resolution and intended destination.
3. Identify source ENI/subnet and effective route table.
4. Check route target and destination return route.
5. Check source/destination security groups.
6. Check NACL inbound and outbound rules, including ephemeral ports.
7. Check host firewall, proxy and application listener.
8. Check endpoint policy, resource policy and IAM for AWS service access.
9. Inspect Flow Logs and relevant service metrics.
10. Compare a known-good path and isolate one control at a time.

## 11. Terraform engineering

A production VPC module should expose explicit CIDR/AZ/subnet intent, route tables, NAT strategy, endpoint selection, flow logs, tags and outputs. Avoid hidden implicit dependencies and hard-coded AZ names. Use AZ IDs when consistent physical AZ mapping across accounts matters.

Review:
- CIDR overlap checks.
- Multi-AZ subnet distribution.
- NAT cost and failure model.
- Flow log destination, retention and encryption.
- Explicit route-table associations.
- Endpoint policies.
- No public IP assignment on private workload subnets.
- Security-group rules with narrow sources.
- Safe replacement and state migration behavior.

## 12. Cost and reliability

Major cost drivers include NAT Gateway hours/data, interface endpoint hours/data, Transit Gateway attachments/data, VPN/Direct Connect, public IPv4 addresses, cross-AZ transfer and logging ingestion/storage.

Do not remove a NAT Gateway or endpoint without mapping dependent workloads. A cheaper topology can create a single-AZ dependency or route traffic across AZs. Design cost and availability together.

## 13. Production readiness checklist

- Non-overlapping CIDRs with future growth.
- Workloads distributed across AZs.
- Explicit subnet/route-table associations.
- Private workloads have only required egress.
- SG rules reference workload identities where practical.
- NACLs are simple and tested.
- Private access to AWS APIs uses appropriate endpoints.
- Flow Logs and network change audit are enabled.
- DNS and hybrid routing are documented.
- NAT and endpoint cost/availability trade-offs are understood.
- EKS pod IP capacity is planned.

## Official references
- [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html)
- [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)


---

# Consolidated source 2

# Amazon VPC — Interview Questions and Answers

1. **What is a VPC?** A logically isolated regional network containing subnets, routes, gateways and network controls.
2. **Does a VPC span AZs?** Yes, but each subnet is associated with exactly one AZ.
3. **What makes a subnet public?** Its effective route table has a route to an Internet Gateway. Internet reachability also requires addressing and permissive security controls.
4. **Does a public subnet make every instance public?** No. The instance needs suitable public addressing and network permissions.
5. **What is a route table?** A set of destination-to-target routes used by subnet traffic. Most-specific matching route wins.
6. **What is the local route?** VPC-local routing for communication among VPC CIDR ranges.
7. **IGW versus NAT Gateway?** IGW enables internet connectivity for appropriately addressed resources; NAT Gateway allows private IPv4 resources to initiate outbound internet connections.
8. **Can NAT Gateway accept unsolicited inbound internet traffic?** Not through its normal NAT function; it is for outbound initiated connections and return traffic.
9. **Why deploy NAT per AZ?** To reduce cross-AZ dependency and improve AZ fault isolation, at additional cost.
10. **Security group versus NACL?** SG is stateful and ENI-associated, allow-only; NACL is stateless and subnet-level with allow/deny rules.
11. **Why do NACLs need ephemeral ports?** Stateless return traffic must be explicitly allowed in the opposite direction.
12. **Can security groups deny traffic?** No, they only allow; absence of an allow means deny.
13. **Can SGs reference other SGs?** Yes, for supported traffic relationships, avoiding brittle CIDR lists.
14. **What is a gateway endpoint?** Route-table-based private access for supported services such as S3 and DynamoDB.
15. **What is an interface endpoint?** PrivateLink-powered endpoint ENIs in selected subnets, secured by SGs and endpoint policy.
16. **Does an endpoint policy replace IAM?** No. It is an additional restriction on requests through the endpoint.
17. **VPC peering versus Transit Gateway?** Peering is point-to-point and non-transitive; TGW is a hub for many attachments with centralized route tables.
18. **Can peered VPCs have overlapping CIDRs?** Normal routing between overlapping ranges is not supported; plan non-overlapping address space.
19. **What is a route propagation?** Routes learned from an attached routing service, such as VPN/TGW, can be propagated into route tables where configured.
20. **What is Route 53 Resolver?** VPC DNS resolver service with hybrid inbound/outbound endpoint and forwarding-rule capabilities.
21. **What are VPC Flow Logs?** Metadata about IP traffic to/from network interfaces, subnets or VPCs; not packet payload capture.
22. **What does Reachability Analyzer do?** Analyzes supported network configuration paths to identify blocking components; it is not a live packet test.
23. **How do you debug a timeout?** Trace DNS, source/destination, routes, SG, NACL, host firewall, listener, return path and service policy.
24. **Why can an instance in a public subnet lack internet?** Missing public IP/EIP, wrong route, SG/NACL deny, host firewall, DNS or upstream service issue.
25. **Why does a private instance fail to download packages?** NAT route/gateway, endpoint, DNS, egress rules or upstream repository issue.
26. **How does S3 gateway endpoint routing work?** Associate endpoint with route tables; matching S3 prefix-list traffic uses endpoint route, subject to endpoint and S3 policies.
27. **Why can EKS pods run out of IPs?** VPC CNI needs VPC addresses/ENI capacity; subnet exhaustion or pod density limits prevent pod IP assignment.
28. **How do you design VPC for EKS?** Multi-AZ private worker/pod subnets, public edge subnets as needed, IP capacity, endpoints, controlled egress, flow logs and load-balancer subnet planning.
29. **How do you centralize egress?** Use TGW and dedicated egress VPC/NAT or inspection appliances with deliberate route segmentation and failure design.
30. **How do you connect on-premises?** VPN and/or Direct Connect, BGP/static routing, non-overlapping CIDRs, DNS forwarding, MTU and failover testing.
31. **Is Direct Connect encrypted?** It is dedicated private connectivity but not inherently encrypted; add encryption where required.
32. **How do you investigate intermittent cross-AZ failures?** Compare routes, endpoint/subnet SGs, AZ-specific NAT/targets, health, Flow Logs and capacity.
33. **What causes asymmetric routing?** Different forward and return paths, often due to route propagation, appliances or multiple gateways; stateful inspection can drop flows.
34. **How do you reduce VPC costs?** Right-size NAT/endpoints, avoid unnecessary cross-AZ paths, review TGW data processing and log retention without compromising required resilience.
35. **How do you make a VPC module production-ready?** Explicit inputs/outputs, CIDR validation, multi-AZ, controlled routes, SG defaults, flow logs, endpoint policy, tests and safe lifecycle.

For senior answers, draw the packet path and identify both forward and return routes. State which evidence would distinguish a routing failure from a policy denial.


---

# Consolidated source 3

# VPC — Production Scenarios and Hands-on Labs

## Scenarios

### 1. Private EC2 cannot reach package repositories
Check DNS, subnet route, NAT target/health, NAT AZ route, SG egress, NACL ephemeral return ports, host firewall and repository availability. Prefer a private endpoint or controlled artifact mirror when supported; do not make the instance public as a quick fix.

### 2. ALB is healthy in one AZ but targets fail in another
Compare subnet route/ACL/security-group rules, target registration, application listener, health-check path and cross-zone configuration. Check free subnet IPs and AZ-specific dependencies.

### 3. EKS nodes are Ready but pods remain Pending with IP allocation errors
Inspect VPC CNI logs, subnet free IPs, ENI/IP limits, prefix delegation, custom networking and pod density. CPU availability does not imply IP availability.

### 4. S3 access fails after adding a gateway endpoint
Verify endpoint route-table associations, endpoint policy, bucket policy conditions, identity policy, DNS and whether traffic actually follows the endpoint path.

### 5. On-premises can reach VPC but return traffic fails
Check BGP advertisements, route propagation, return routes, overlapping CIDRs, NACLs and stateful appliance symmetry. Validate MTU and DNS separately.

### 6. NAT costs spike
Inspect NAT bytes and AZ route patterns, identify large egress workloads, consider S3/DynamoDB gateway endpoints, interface endpoints or proxy/cache architecture. Preserve required resilience and security.

## Labs

**Safety:** Use a disposable sandbox. NAT Gateways, interface endpoints, public IPv4 addresses and data transfer can incur charges. Set a budget alert and delete only lab resources. Avoid creating expensive gateways if your training budget is constrained; use route diagrams and Reachability Analyzer for conceptual practice.

### Lab A — Inspect VPC topology
```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-internet-gateways
aws ec2 describe-nat-gateways
aws ec2 describe-security-groups
aws ec2 describe-network-acls
```
Map subnet → route table → route target. Identify which subnets are public, private and isolated.

### Lab B — Trace a packet path
Choose a source ENI and destination. Record source/destination IP, protocol and port. Check route tables, SGs, NACLs and return path. Use Reachability Analyzer where supported; compare the analysis with an actual controlled connectivity test.

### Lab C — Flow Logs
In a sandbox, enable Flow Logs on a small test VPC/ENI and send to an approved destination. Generate a permitted connection and a deliberately blocked test. Identify ACCEPT/REJECT records. Configure retention and encryption; clean up log groups and flow logs.

### Lab D — Endpoint design review
Draw S3 gateway endpoint versus interface endpoint path. Explain route-table association, endpoint SG, private DNS and endpoint policy. Do not create endpoints unless you have checked recurring hourly costs.

### Lab E — Terraform review
Build a small module that creates VPC, two AZ subnets, route tables and narrow SGs. Add CIDR validation and outputs. Run fmt/validate/plan, inspect changes, then destroy lab resources. Keep NAT optional and disabled by default for a low-cost lab.

## Completion criteria
- Explain public/private/isolated subnet behavior precisely.
- Trace forward and return packet paths.
- Distinguish SG, NACL, route, DNS and IAM failures.
- Explain gateway versus interface endpoints.
- Explain peering versus TGW and hybrid routing.
- Estimate NAT and endpoint cost implications before deployment.



---

# Deep engineering extension

## Packet path reasoning

For every connectivity issue, draw the packet path in both directions. Record source/destination IP, protocol, port, subnet, route table, next hop, security group, network ACL and any stateful inspection device. A successful outbound SYN does not prove the return path is valid.

### Layer-by-layer diagnostic sequence

1. **Name resolution:** resolve the exact hostname from the affected workload; inspect VPC DNS attributes, Route 53 Resolver rules and private hosted zones.
2. **Addressing:** confirm the ENI's private/public IP and subnet CIDR; check for overlapping CIDRs across connected networks.
3. **Route selection:** longest-prefix match determines the route; inspect the route table actually associated with the subnet, not merely the main table.
4. **Next hop:** verify IGW, NAT gateway, egress-only IGW, peering, TGW, VPN, Direct Connect or endpoint state.
5. **Security group:** stateful allow rules on ENIs; return traffic for an allowed connection is tracked.
6. **Network ACL:** stateless inbound and outbound rules; ephemeral return ports often matter.
7. **Host/application:** local firewall, listening socket, process health, TLS and application-level allowlists.
8. **Return path:** ensure replies route back through a compatible path; asymmetric routing can break stateful appliances.
9. **Evidence:** VPC Flow Logs, Reachability Analyzer, route tables, ENI details and application logs.

## Routing and connectivity decision table

| Requirement | Typical design | Key caveat |
|---|---|---|
| Public IPv4 internet ingress | Public subnet + IGW + public address + SG | Public route alone does not assign a public IP |
| Private subnet outbound IPv4 | NAT gateway in public subnet | NAT is outbound path, not unsolicited inbound |
| Private subnet outbound IPv6 | Egress-only IGW | IPv6 routing and SG/NACL still apply |
| Private AWS service access | Gateway/interface VPC endpoint | Endpoint type, private DNS and endpoint policy differ |
| Same-Region VPC connectivity | Peering or TGW | Peering is non-transitive; overlapping CIDRs complicate design |
| Many VPCs / shared services | Transit Gateway | Route domains, propagation and inspection need deliberate design |
| Hybrid on-premises connectivity | Site-to-Site VPN or Direct Connect | BGP, route propagation, redundancy and MTU matter |

## Subnet and route-table design review

A subnet is an AZ-scoped IP range, not inherently public or private. Its effective routing and attached controls determine behavior. A subnet is commonly called public when its route table directs internet-bound IPv4 traffic to an IGW, but instances still need a public IPv4 address or another valid mapping to communicate directly.

Plan CIDRs for growth, AZ expansion, endpoints, load balancers and future connected networks. Avoid tiny production subnets. Reserve address space for AWS-reserved addresses and managed service ENIs. Check available IPs before deploying EKS, interface endpoints or load balancers.

Use explicit route-table associations for clarity. Do not rely on the main route table as an undocumented default for application subnets. Keep route propagation and static routes understandable and avoid broad routes that bypass inspection.

## Security group versus network ACL

Security groups are stateful, attached to network interfaces and support allow rules. Network ACLs are stateless subnet-level filters with ordered allow/deny rules. Use security groups as the primary workload segmentation control; use NACLs for coarse subnet guardrails where the operational model justifies their complexity.

When a connection fails, inspect both directions for NACLs. For a client using an ephemeral source port, the response destination port is that ephemeral port. Do not copy generic port ranges blindly; validate the client OS and traffic pattern.

## NAT gateway engineering

A NAT gateway provides managed outbound IPv4 translation for private subnet workloads. Production design considerations:
- Deploy NAT gateways per AZ when zonal resilience and avoiding cross-AZ dependency/charges justify it.
- Route each private subnet to a NAT gateway in the same AZ where practical.
- Ensure NAT gateway subnet has a route to the IGW.
- Monitor bytes, packets, connection attempts and port allocation errors.
- Consider interface/gateway endpoints for AWS services to reduce NAT dependency and data processing charges.
- NAT gateways do not provide inbound internet connectivity to private instances.

For cost-constrained labs, one NAT gateway may be used temporarily, but it creates a single-AZ dependency and possible cross-AZ data transfer. Label this as lab-only.

## VPC endpoints and private DNS

Gateway endpoints for S3 and DynamoDB add routes to selected route tables. Interface endpoints create ENIs in selected subnets and use PrivateLink. Evaluate private DNS, endpoint security groups, endpoint policies, service support, DNS resolution and hybrid clients.

An endpoint policy is an additional authorization layer, not a replacement for IAM or resource policies. A request can reach an endpoint and still be denied by IAM, bucket policy, SCP or KMS policy.

## Hybrid networking and Transit Gateway

For VPN/Direct Connect/TGW designs, document route ownership and propagation. Verify both forward and return routes, BGP advertisements, route-table associations/propagations, attachment subnet placement and allowed prefixes. Use separate TGW route tables to segment environments and shared services. Avoid accidental transitive access between environments.

## VPC observability

- Enable VPC Flow Logs at the scope needed for investigations; select destinations, retention and format deliberately.
- Use Reachability Analyzer for configuration-based path analysis; it does not send packets.
- Use Network Access Analyzer for supported network exposure analysis.
- Use CloudTrail for VPC, route, SG, endpoint and gateway control-plane changes.
- Correlate flow-log ACCEPT/REJECT records with application logs; ACCEPT means network controls allowed the flow, not that the application succeeded.

## Terraform engineering pattern

Model VPC, subnets, route tables, associations, gateways, routes, endpoints, security groups and flow logs as separate resources with explicit dependencies where required. Use stable AZ selection rather than assuming AZ names map identically across accounts. Keep CIDRs and environment-specific values in variables. Avoid broad ingress rules such as 0.0.0.0/0 to SSH/RDP.

Before apply, inspect the plan for route replacement, subnet recreation and security-group rule widening. Network changes can sever the runner's access or strand workloads. Use remote state with locking and controlled deployment roles.

## Production readiness checklist

- [ ] CIDR plan accounts for growth and connected networks.
- [ ] Subnets are distributed across intended AZ failure domains.
- [ ] Route tables and associations are explicit and documented.
- [ ] Public exposure is intentional; no direct admin ports from the internet.
- [ ] Private egress uses resilient NAT or service endpoints as appropriate.
- [ ] SGs provide workload-level least privilege.
- [ ] NACLs are simple, stateless rules with return paths tested.
- [ ] DNS and private hosted-zone behavior is understood.
- [ ] VPC Flow Logs and control-plane audit are enabled as required.
- [ ] Hybrid/TGW routes are segmented and return paths verified.
- [ ] IP capacity is monitored for EKS/endpoints/load balancers.
- [ ] Terraform plans are reviewed for destructive network changes.

## Official references

- [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)

