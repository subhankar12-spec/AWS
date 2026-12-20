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