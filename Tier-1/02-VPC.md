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



---

# Advanced engineering deep dive — packet paths, hybrid networking and network operations

This chapter expands the network model into the decisions and diagnostic techniques expected of an engineer operating production VPCs. The central discipline is to prove each layer of a connection independently: name resolution, route selection, network policy, transport establishment and application response.

## 14. Model a connection as a sequence of independent decisions

For a workload connecting to a dependency, draw the complete path in both directions. A typical IPv4 path may involve:

1. The application resolves a hostname using its configured resolver.
2. The operating system chooses a source address and route.
3. The source ENI's security group evaluates outbound traffic.
4. The subnet route table selects the most-specific matching destination.
5. A network appliance, NAT Gateway, Transit Gateway, peering connection, endpoint or internet gateway forwards the packet.
6. The destination subnet's network ACL evaluates the packet.
7. The destination ENI's security group evaluates inbound traffic.
8. The destination operating system firewall and listening process accept or reject it.
9. Return traffic follows a valid reverse path, subject to stateful security-group behavior and stateless NACL rules.

This is a reasoning model, not a promise that every AWS path has exactly these hops. Gateway endpoints, PrivateLink, load balancers and AWS-managed services have different data paths. The engineer must identify the actual architecture rather than blindly apply one diagram.

### Route selection and asymmetric paths

Route tables use longest-prefix matching. If two routes match, the more specific prefix wins; route target priority rules apply where destinations are identical. A default route does not override a more-specific route. Always inspect the effective route table associated with the source subnet, not merely the main route table.

Asymmetric routing is especially important with stateful firewalls and inspection appliances. If a request traverses an appliance but its response bypasses that appliance, connection tracking or policy enforcement may fail. Centralized inspection designs therefore require deliberate routing in both directions, appliance health handling and a documented failure mode. Do not assume that adding a route to a Transit Gateway automatically creates a symmetric inspection path.

### Security group versus NACL reasoning

Security groups are stateful and attached to network interfaces. NACLs are stateless and attached to subnets. A successful inbound NACL rule does not imply that the response is permitted; the outbound NACL must allow the return path, including the relevant ephemeral port range. Security groups automatically track response traffic for an allowed flow.

A practical diagnostic order:
- Confirm the route exists in the source subnet route table.
- Confirm the source SG egress rule.
- Confirm the destination subnet NACL inbound rule.
- Confirm destination SG ingress rule.
- Confirm destination OS firewall and process listener.
- Confirm return route and NACL egress.
- Use Flow Logs to determine whether traffic was accepted or rejected at the VPC network interface/subnet/VPC logging scope.

Avoid changing all layers at once. That destroys diagnostic evidence and can widen exposure.

## 15. Public and private subnet semantics

“Public” and “private” describe routing intent, not an intrinsic security property. A subnet is commonly called public when its route table has a route to an Internet Gateway. For an IPv4 instance to communicate directly with the public internet, it also needs a public IPv4 address or Elastic IP and permissive security controls. A private subnet generally has no direct IGW route; it may use NAT for outbound IPv4 or endpoints for private AWS service access.

A NAT Gateway does not make a subnet public and does not provide unsolicited inbound internet access to private instances. A NAT Gateway is an egress translation service, not a security policy engine. Security groups and host controls remain necessary.

### NAT architecture trade-offs

A single NAT Gateway shared by several AZs reduces hourly cost but creates cross-AZ dependency, cross-AZ data transfer and a larger failure domain. A NAT Gateway per AZ costs more but allows each AZ's private subnets to use a same-AZ egress path. A design should state the availability target and cost rationale explicitly.

NAT alternatives:
- Gateway endpoints for supported services such as S3 and DynamoDB.
- Interface endpoints for supported AWS APIs using PrivateLink.
- Controlled egress proxies or inspection appliances for policy-rich outbound access.
- No general internet egress for isolated workloads that only need private dependencies.

Do not create NAT Gateways by default in every sandbox. They have ongoing hourly and data-processing costs. For a low-cost lab, a single NAT or no NAT with the required endpoints may be more appropriate, but document the reduced availability.

## 16. VPC endpoints and PrivateLink

A VPC endpoint provides a private path to supported AWS services or endpoint services. It does not mean that every packet remains within the same account or that endpoint policies replace IAM.

### Gateway endpoints

Gateway endpoints are configured in route tables for supported services. They do not use endpoint ENIs or security groups. Their policy can restrict which principals or resources may be accessed through that endpoint, but identity and resource authorization still apply. Gateway endpoints are commonly used for S3 and DynamoDB access without routing through a NAT Gateway.

For S3, verify:
- The endpoint is associated with the route table used by the workload subnet.
- The bucket policy does not unintentionally deny the endpoint path.
- The endpoint policy permits the required bucket and actions.
- DNS and Region are correct.
- The workload role still has the required S3 permissions.

### Interface endpoints

Interface endpoints create endpoint network interfaces in selected subnets and use security groups. Private DNS can allow standard service hostnames to resolve to private endpoint addresses inside the VPC. They incur endpoint-hour and data-processing charges; deploying one endpoint per service per AZ may be appropriate for resilience but increases cost.

Troubleshoot interface endpoints by checking endpoint state, subnet/AZ placement, endpoint SG ingress, workload SG egress, private DNS settings, VPC DNS attributes, route reachability and endpoint policy. A DNS answer pointing to a private IP is not proof that the endpoint accepts the connection.

### AWS PrivateLink service consumption

When consuming a partner or internal endpoint service, understand endpoint-service acceptance, allowed principals, endpoint connection state, DNS configuration and consumer-side endpoint security groups. PrivateLink provides private service connectivity without requiring broad VPC peering or route exchange. It does not automatically solve application authentication or authorization.

## 17. VPC peering, Transit Gateway and Cloud WAN

### VPC peering

Peering is a point-to-point relationship between two VPCs. It is not transitive: a VPC cannot use one peering connection to route through another VPC to a third VPC. CIDR overlap prevents ordinary peering connectivity. Both sides need appropriate routes and security rules. DNS resolution options and cross-account acceptance must be configured deliberately.

Peering is useful for a small number of direct relationships. As the number of VPCs grows, route management and connection sprawl become difficult.

### Transit Gateway

Transit Gateway provides a hub-and-spoke routing construct for many VPCs and supported networks. Its route tables and attachments create segmentation boundaries. A VPC attachment can be associated with one TGW route table and can propagate routes to selected route tables. Association determines which route table is consulted for traffic arriving from an attachment; propagation determines which routes are inserted into a route table.

A robust design distinguishes:
- Attachment association.
- Route propagation.
- Static routes.
- Blackhole routes.
- Appliance mode and inspection routing where applicable.
- Cross-account sharing and attachment acceptance.
- Route-table segmentation between production, non-production, shared services and inspection networks.

Do not assume that attaching a VPC makes every other VPC reachable. Verify the route table association, propagation and return route. Avoid a single flat TGW route table when the security model requires isolation.

### Cloud WAN

Cloud WAN provides a centrally managed global network model with policy-driven segmentation and core network constructs. It may simplify governance across Regions and environments, but it introduces a different operational and cost model. Understand the distinction between regional TGW routing and Cloud WAN policy/segment design before selecting one.

## 18. Hybrid connectivity: VPN and Direct Connect

Site-to-Site VPN commonly uses IPsec tunnels and dynamic or static routing. Direct Connect provides dedicated connectivity from a customer network to AWS; Direct Connect itself is not encryption. Organizations may layer VPN over Direct Connect when encryption is required by policy.

Hybrid connectivity design must address:
- Non-overlapping CIDR allocation.
- BGP ASN and route advertisement.
- Prefix filtering and route propagation.
- Redundant tunnels/circuits and failover convergence.
- MTU and path MTU discovery.
- DNS forwarding in both directions.
- Firewall state and asymmetric routing.
- Monitoring of tunnel, BGP and circuit health.
- A tested failover runbook.

A VPN tunnel being UP does not prove that application traffic is routed or permitted. BGP may advertise an unexpected prefix, a more-specific route may steer traffic elsewhere, or a firewall may drop the return flow.

## 19. DNS architecture and troubleshooting

DNS is a separate dependency from IP routing. A workload may resolve a name to the wrong address, fail to resolve it, or resolve correctly but be unable to connect.

Understand:
- VPC DNS support and DNS hostnames attributes.
- Amazon-provided VPC resolver behavior.
- Public and private Route 53 hosted zones.
- Private hosted zone VPC associations.
- Route 53 Resolver inbound and outbound endpoints.
- Resolver forwarding rules and rule sharing.
- Split-horizon DNS.
- Private DNS for interface endpoints.
- TTL and caching behavior in applications and operating systems.

Diagnostic sequence:
1. Query the name from the same subnet/host/container where the failure occurs.
2. Compare A/AAAA/CNAME answers and TTL with the intended hosted zone.
3. Check whether a private hosted zone is associated with the VPC.
4. Check Resolver rules and their associations.
5. Check inbound/outbound endpoint health and SG rules for hybrid DNS.
6. Confirm the returned IP belongs to the expected endpoint or target.
7. Test TCP connectivity to the resolved address and port.
8. Compare results from another VPC/AZ to isolate scope.

Do not use a public DNS lookup from a laptop as proof of what a VPC workload resolves.

## 20. IPv6 and dual-stack design

IPv6 changes the security and routing model. IPv6 addresses are globally unique and are not translated through NAT in the same way as common IPv4 private egress. A subnet may have IPv6 addressing and an egress-only Internet Gateway for outbound-only internet access. Security groups and NACLs must include IPv6 rules where required.

Review:
- VPC and subnet IPv6 CIDR associations.
- Address assignment behavior.
- Internet Gateway versus egress-only IGW routes.
- Security-group IPv6 ingress/egress.
- DNS AAAA responses and application dual-stack support.
- Load balancer and endpoint IPv6 capabilities.
- Outbound filtering and monitoring.
- Whether clients prefer IPv6 and whether every dependency supports it.

A service that works over IPv4 may fail after clients begin preferring AAAA records. Test both address families end-to-end before enabling dual-stack broadly.

## 21. IP address capacity and subnet exhaustion

Subnet capacity is a finite operational resource. AWS reserves addresses in each IPv4 subnet, and services such as load balancers, interface endpoints, EKS nodes and pod networking consume addresses. A subnet can run out of usable addresses while EC2 CPU and memory remain healthy.

For EKS, the VPC CNI allocates addresses through ENIs and may reserve additional addresses depending on configuration. Prefix delegation can improve allocation efficiency but requires compatible subnet capacity and planning. Custom networking and dedicated pod subnets can separate node and pod address pools, but add design complexity.

Capacity planning should estimate:
- Maximum node count per AZ.
- Maximum pods per node and ENI/IP behavior for selected instance types.
- Load balancer and endpoint ENI growth.
- Deployment surge and node replacement headroom.
- Future AZ expansion and service scaling.
- Reserved capacity for recovery and maintenance.

Monitor available IPs per subnet and alert before the operational threshold. A cluster that cannot create replacement nodes during an AZ incident has a capacity design problem even if its current utilization is low.

## 22. VPC Flow Logs and network observability

VPC Flow Logs record metadata about IP traffic observed at a configured scope. They are not packet captures and do not show application payload. They can help identify accepted/rejected flows, source/destination addresses, ports, protocol, interface and other supported fields.

Operational practices:
- Choose VPC, subnet or ENI scope based on investigation and cost needs.
- Select a destination and retention policy appropriate to the data.
- Include fields needed for your security and troubleshooting use cases.
- Understand aggregation intervals and delivery delay.
- Query by source, destination, port, action and interface.
- Correlate timestamps with application logs and load balancer logs.
- Treat missing records carefully: delivery, filters, unsupported traffic types and logging scope matter.

Reachability Analyzer performs static configuration analysis for supported paths. It can identify a blocking route or security configuration, but it does not prove that a running process is listening or that an application protocol succeeds.

Traffic Mirroring is a separate packet-level observability capability with additional architecture and cost implications. Use it only where packet inspection is justified and approved.

## 23. Operational runbooks

### Runbook A — EC2 instance cannot reach the internet

1. Confirm the instance's subnet and effective route-table association.
2. Confirm a default route exists to the intended NAT Gateway or IGW.
3. For direct IGW access, verify public IPv4/EIP assignment.
4. Verify NAT Gateway state, subnet route and Elastic IP association if NAT is used.
5. Verify SG egress and NACL outbound/return rules.
6. Test DNS resolution separately from direct IP connectivity.
7. Inspect Flow Logs for rejected traffic.
8. Check OS firewall, proxy variables and application configuration.
9. Verify the destination is not blocked by an upstream firewall or allowlist.
10. Correct the narrowest failed layer and repeat the test.

### Runbook B — Workload cannot reach S3 privately

1. Confirm the bucket Region and endpoint type.
2. Check whether a gateway endpoint is associated with the workload subnet route table.
3. If using an interface endpoint, inspect endpoint state, private DNS and endpoint SG.
4. Confirm VPC DNS attributes and resolution from the workload.
5. Inspect endpoint policy, identity policy, bucket policy and any SCP.
6. For SSE-KMS, inspect KMS key policy and permissions separately.
7. Use CloudTrail and SDK request IDs to distinguish network failure from authorization failure.

### Runbook C — One AZ cannot launch replacement capacity

1. Check available IPv4 addresses in the affected subnets.
2. Check service quotas and EC2 instance capacity errors.
3. Check route table, NAT/endpoint dependencies and subnet configuration.
4. Check EKS CNI address allocation or load balancer subnet requirements where applicable.
5. Compare the same workload in another AZ.
6. Determine whether the issue is subnet exhaustion, AZ capacity, quota or dependency failure.
7. Use preplanned secondary subnet/CIDR capacity or an alternate AZ strategy; do not perform emergency CIDR changes without checking route and service dependencies.

### Runbook D — Hybrid application connection is intermittent

1. Capture source/destination IP, port, protocol and timestamps at both ends.
2. Check VPN tunnel or Direct Connect circuit and BGP status.
3. Compare advertised and installed routes on both sides.
4. Inspect TGW route table association/propagation and VPC route tables.
5. Check firewalls for asymmetric flows and session expiry.
6. Check MTU and fragmentation behavior.
7. Correlate Flow Logs, firewall logs and application timeouts.
8. Test failover and convergence against the documented recovery objective.

## 24. Terraform lab design requirements

A production-oriented VPC Terraform project should separate network primitives from workload security and avoid hidden dependencies. A useful project layout is:

    vpc-foundation/
      versions.tf
      providers.tf
      variables.tf
      locals.tf
      main.tf
      routes.tf
      security.tf
      outputs.tf
      terraform.tfvars.example

The project should define:
- Explicit provider version constraints and required Terraform version.
- VPC CIDR and DNS attributes.
- Public/private subnet maps keyed by AZ.
- Internet Gateway and public route table.
- Private route tables with explicit associations.
- NAT architecture as an explicit variable, not an accidental default.
- Gateway/interface endpoints where the workload needs them.
- Security groups scoped to workload relationships.
- Flow Logs destination and retention if included.
- Outputs for VPC, subnet and route-table IDs.
- Tags for environment, owner, application and cost center.

Validation sequence:

    terraform fmt -check -recursive
    terraform init -upgrade
    terraform validate
    terraform plan -out=tfplan
    terraform show tfplan

Review the plan for unintended public IP assignment, 0.0.0.0/0 ingress, unexpected NAT Gateway count, endpoint cost, route-table association changes and resource replacement. Apply only in a disposable account after reviewing cost. Verify routes and connectivity with AWS CLI and an actual workload. Destroy only after checking dependencies and confirming that no shared resources are referenced.

A Terraform plan is not a network test. The lab is complete only after DNS, route selection and allowed/denied connectivity have been tested from the intended source subnet.

## 25. VPC knowledge-check scenarios

1. A private instance resolves an AWS API hostname to a public IP. Explain how endpoint configuration and DNS settings influence the answer.
2. An SG allows TCP 443 but the connection times out. Give a layer-by-layer diagnosis including routes, NACL return ports, endpoint SG, host firewall and listener.
3. A Transit Gateway attachment is available but two VPCs cannot communicate. Explain association, propagation, static routes, overlapping CIDRs and return routing.
4. A NAT Gateway is healthy but workloads in one AZ lose outbound access. Identify route-table, subnet, NACL, DNS and AZ-specific failure possibilities.
5. EKS reports insufficient IP addresses while node CPU is low. Explain subnet sizing, ENI allocation, prefix delegation, pod density and replacement headroom.
6. An application works by IPv4 but fails after dual-stack is enabled. Explain AAAA resolution, IPv6 routes, security controls and dependency compatibility.
7. A VPN is up but a database connection fails. Explain BGP route advertisement, CIDR overlap, MTU, firewall state and DNS forwarding.
8. A Flow Log record says ACCEPT but the application request fails. Explain why transport acceptance is not application success and what evidence to collect next.

## 26. Production VPC design review checklist

- CIDRs do not overlap with connected networks and include growth headroom.
- Subnets are AZ-scoped and sized for service ENIs, EKS pods and recovery surge.
- Public, private and isolated routing intent is explicit.
- NAT cost and AZ failure behavior are documented.
- Endpoints are used where they improve private access, security or cost.
- Security groups express workload relationships; broad ingress is justified and reviewed.
- NACLs are simple enough to troubleshoot and include return traffic.
- DNS resolution and hybrid forwarding are tested from workloads.
- TGW/peering routes are segmented and return paths are verified.
- VPN/Direct Connect redundancy and BGP behavior are tested.
- IPv6 is either intentionally supported or intentionally disabled, not accidentally half-configured.
- Flow Logs and relevant resolver/load balancer logs have ownership and retention.
- Network changes are peer-reviewed, observable and reversible.
- Cost ownership exists for NAT, endpoints, TGW, data transfer and logging.


## 27. Guided AWS Console lab — build and verify a segmented VPC

**Objective:** Create a small VPC with one public subnet and one private subnet, understand route-table association, and prove that routing and security rules are separate controls.

**Cost and safety:** VPC, subnet, route-table and security-group resources are generally low/no direct hourly cost, but an Internet-facing load balancer, NAT Gateway, public IPv4 and data transfer can incur charges. This lab deliberately omits NAT Gateway to avoid ongoing cost. Do not attach production workloads.

### Prerequisites
- Disposable AWS account and a role permitted to create VPC resources.
- A Region selected and recorded.
- A CIDR range that does not overlap with existing connected networks.
- No existing resources depend on the lab VPC.

### Console procedure
1. Open **VPC → Your VPCs → Create VPC**. Select VPC only. Name it tier1-vpc-lab; use IPv4 CIDR 10.40.0.0/16; enable DNS resolution and DNS hostnames. Do not add IPv6 for this first exercise.
2. Open **Subnets → Create subnet**. Select the lab VPC and create public-a in one AZ with CIDR 10.40.1.0/24, and private-a in the same AZ with CIDR 10.40.11.0/24. For production, use multiple AZs and plan address capacity; this one-AZ exercise is lab-only.
3. Open **Internet Gateways → Create internet gateway**, name it tier1-igw-lab, then attach it to the lab VPC.
4. Open **Route Tables → Create route table**, name it public-rt, associate it with the lab VPC, and add route 0.0.0.0/0 targeting the new Internet Gateway. Associate only public-a.
5. Create another route table named private-rt and associate it with private-a. Leave only the VPC-local route; do not add a default internet route.
6. Select public-a and enable auto-assign public IPv4 only if you intend to launch a disposable test instance there. Do not interpret this setting as an access-control rule.
7. Create security group public-test-sg with no inbound rule initially. Add only a temporary test rule from your current trusted public IP if you launch a test instance. Never use unrestricted SSH/RDP as a default.
8. Review the Route table tab for each subnet and verify the associations and routes. Use the VPC resource map to inspect the topology.

### Validation
- Confirm public-a uses public-rt and has a default route to the IGW.
- Confirm private-a uses private-rt and has no internet default route.
- Confirm both subnets have the VPC-local route.
- If a test instance is launched, verify its public address, SG and route separately. A route to the IGW alone does not provide internet reachability.
- Use Reachability Analyzer for supported static path analysis, then perform an actual connection test from a disposable host.

### Cleanup
Terminate any test instances first. Delete custom security groups after removing dependencies, then route-table associations/routes, custom route tables, subnets, IGW attachment and IGW, and finally the VPC. Confirm the VPC is empty before deletion.


## 28. Terraform lab — reusable two-AZ VPC foundation

**Scope:** This compact foundation creates a VPC, two public and two private subnets, an Internet Gateway, explicit route tables and an application security group. It intentionally omits NAT Gateways to avoid ongoing lab charges; private subnets therefore have no general internet egress. Add NAT or service endpoints only when the workload requires them.

**Unvalidated note:** This is a teaching implementation, not a validated production module. Run it with the pinned provider version in a disposable account and review current quotas, provider schemas and pricing before apply.

### versions.tf and providers.tf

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
~~~

### variables.tf

~~~hcl
variable "region" {
  type    = string
  default = "us-east-1"
}
variable "name" {
  type    = string
  default = "tier1-network-lab"
}
variable "vpc_cidr" {
  type    = string
  default = "10.40.0.0/16"
}
variable "availability_zones" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b"]
}
~~~

### main.tf

~~~hcl
locals {
  public_subnets = {
    public_a = { az = var.availability_zones[0], cidr = "10.40.1.0/24" }
    public_b = { az = var.availability_zones[1], cidr = "10.40.2.0/24" }
  }
  private_subnets = {
    private_a = { az = var.availability_zones[0], cidr = "10.40.11.0/24" }
    private_b = { az = var.availability_zones[1], cidr = "10.40.12.0/24" }
  }
  common_tags = {
    Project     = var.name
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = merge(local.common_tags, { Name = var.name })
}
resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = merge(local.common_tags, { Name = format("%s-igw", var.name) })
}
resource "aws_subnet" "public" {
  for_each                = local.public_subnets
  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.value.az
  cidr_block              = each.value.cidr
  map_public_ip_on_launch = false
  tags = merge(local.common_tags, {
    Name = format("%s-%s", var.name, each.key)
    Tier = "public"
  })
}
resource "aws_subnet" "private" {
  for_each          = local.private_subnets
  vpc_id            = aws_vpc.this.id
  availability_zone = each.value.az
  cidr_block        = each.value.cidr
  tags = merge(local.common_tags, {
    Name = format("%s-%s", var.name, each.key)
    Tier = "private"
  })
}
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  tags = merge(local.common_tags, { Name = format("%s-public-rt", var.name) })
}
resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}
resource "aws_route_table" "private" {
  for_each = local.private_subnets
  vpc_id   = aws_vpc.this.id
  tags = merge(local.common_tags, {
    Name = format("%s-%s-rt", var.name, each.key)
  })
}
resource "aws_route_table_association" "private" {
  for_each       = aws_subnet.private
  subnet_id      = each.value.id
  route_table_id = aws_route_table.private[each.key].id
}
resource "aws_security_group" "application" {
  name        = format("%s-application", var.name)
  description = "Application SG; add narrowly scoped ingress from an approved ALB SG"
  vpc_id      = aws_vpc.this.id
  tags        = merge(local.common_tags, { Name = format("%s-application", var.name) })
}
output "vpc_id" {
  value = aws_vpc.this.id
}
output "public_subnet_ids" {
  value = { for k, v in aws_subnet.public : k => v.id }
}
output "private_subnet_ids" {
  value = { for k, v in aws_subnet.private : k => v.id }
}
~~~

### Execute and verify

~~~bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$(terraform output -raw vpc_id)
~~~

Review that only public subnets have an IGW default route. Private route tables intentionally contain only the local route. Confirm subnet AZs, CIDRs, DNS attributes and tags in the console. This project does not create NAT or endpoints, so private workloads cannot reach public internet or AWS APIs unless another approved path exists.

### Production extensions

Add per-AZ NAT Gateways only where outbound IPv4 is required and budgeted. Add gateway/interface endpoints for supported AWS services. Add VPC Flow Logs with a protected destination, centralized DNS Resolver design, IPv6 where required, route segmentation and network inspection only after defining the threat model. Do not add a default 0.0.0.0/0 ingress rule to the application SG.

### Destroy

~~~bash
terraform destroy
~~~

Before destroy, confirm no workload or shared resource uses the VPC. This HCL has not been executed in the target account; do not interpret it as a validated production module.
