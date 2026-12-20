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