# Amazon VPC: Network Engineering Textbook

> **Audience:** DevOps, cloud, network and platform engineers. This chapter teaches how to design, operate and troubleshoot AWS network boundaries and packet paths.

## Learning outcomes

You should be able to plan address space, design public and private subnets across Availability Zones, reason about routing, distinguish security groups from network ACLs, select connectivity patterns, design private service access, troubleshoot reachability and implement a repeatable VPC with Terraform.

## 1. What a VPC is

A Virtual Private Cloud is a logically isolated network in an AWS Region. A VPC has an IPv4 CIDR and may have associated IPv6 CIDRs. It is a regional construct; subnets are Availability Zone scoped. A VPC is not a single flat broadcast network. AWS provides a routed network fabric, and traffic is governed by routes, security groups, network ACLs, endpoint policies and service-level authorization.

A useful packet-path model is:

1. The source workload creates a packet.
2. The source network interface and subnet route table determine the next hop.
3. Security group egress and network ACL rules are evaluated.
4. The selected target (local route, gateway, NAT, peering, Transit Gateway, endpoint or virtual appliance) forwards the packet.
5. The destination subnet's network controls and destination service authorization determine whether it is accepted.
6. Return traffic must have a valid route and pass applicable controls.

A route is not permission. A security group rule is not a route. IAM does not create network reachability.

## 2. Address planning

### 2.1 CIDR fundamentals

CIDR represents a range of IP addresses. For IPv4, a /24 contains 256 addresses before AWS subnet reservations; a /20 contains 4,096. AWS reserves five IPv4 addresses in each subnet. Plan around growth, not just today's instance count.

Before creating a VPC, inventory:
- Existing VPC and on-premises CIDRs.
- Other accounts and regions likely to connect.
- VPN, Direct Connect and partner networks.
- Kubernetes pod and service address requirements.
- Future shared-services and inspection networks.
- IPv6 requirements and external integration constraints.

Overlapping address space complicates or prevents peering and routed connectivity. Address planning is a long-lived platform decision; do not choose an arbitrary range simply because it is available today.

### 2.2 Subnet sizing

A subnet belongs to one Availability Zone. Create subnets in at least two AZs for production workloads that require AZ resilience. Separate subnet roles when that improves routing and policy clarity: public ingress, private application, isolated database, and dedicated endpoints or inspection tiers.

A public subnet is not defined by its name or by the presence of a public IP. It is public because its route table has a route to an Internet Gateway. A private subnet generally has no direct route to an Internet Gateway; it may use NAT for outbound IPv4 or VPC endpoints for private service access. An isolated subnet has no general external route.

### 2.3 IPv6

IPv6 uses a much larger address space and does not use NAT in the same way as IPv4. An IPv6 address being globally routable does not mean traffic is automatically allowed: routing, security groups, network ACLs and service controls still apply. Review egress-only Internet Gateway patterns for outbound-only IPv6 internet connectivity.

## 3. VPC components

### 3.1 Main and custom route tables

Every subnet is associated with one route table, explicitly or through the VPC main route table. A route consists of a destination CIDR/prefix and a target. The most specific matching route wins. Common targets include:
- `local` for intra-VPC routes.
- Internet Gateway for public internet routes.
- NAT Gateway for outbound IPv4 from private subnets.
- Transit Gateway for routed multi-VPC connectivity.
- VPC peering connection.
- Gateway endpoint for supported AWS services.
- Network interface or Gateway Load Balancer endpoint for appliances.

Do not associate all subnets with one route table merely for convenience. Separate route tables make trust boundaries and traffic paths reviewable.

### 3.2 Internet Gateway

An Internet Gateway is attached to a VPC. A subnet route to the IGW enables internet routing, but an instance also needs an appropriate public IPv4 address or IPv6 address and permissive network controls. A private instance without a public address cannot become internet-reachable merely because its subnet route points to an IGW.

### 3.3 NAT Gateway

A NAT Gateway enables instances in private IPv4 subnets to initiate connections to external IPv4 destinations while preventing unsolicited inbound connections from those destinations. It is not a general inbound proxy and it does not provide application-level filtering.

Production design:
- Deploy NAT Gateways per AZ when AZ independence is required.
- Route each private subnet to a NAT Gateway in the same AZ where practical.
- Monitor bytes, connections, errors and cost.
- Use VPC endpoints for eligible AWS services to reduce NAT dependency.
- Consider egress proxy or firewall requirements separately.

A single NAT Gateway shared across AZs can create cross-AZ dependency and data transfer cost and can become a failure domain.

### 3.4 Security groups

Security groups are stateful virtual firewalls attached to network interfaces. They support allow rules, not explicit deny rules. Return traffic for an allowed connection is automatically permitted. Multiple security groups attached to an interface combine their allow rules.

Use references to other security groups for tier-to-tier communication when supported and appropriate. For example, an application security group can allow database port access from the application security group rather than a broad subnet CIDR.

### 3.5 Network ACLs

Network ACLs are stateless subnet-level filters. They support allow and deny rules and are evaluated in rule-number order. Because they are stateless, inbound and outbound directions must both permit the required traffic, including ephemeral return ports.

Use NACLs for coarse subnet guardrails, not as a substitute for carefully designed security groups. Overly complex NACLs are a frequent cause of confusing asymmetric failures.

## 4. DNS and DHCP

VPC DNS settings control whether instances can use AWS-provided DNS resolution and DNS hostnames. DHCP option sets can influence domain name and DNS server configuration for instances. Private hosted zones and Route 53 Resolver endpoints/rules extend name resolution across VPCs and hybrid networks.

Troubleshooting DNS:
1. Confirm the instance's resolver configuration.
2. Test name resolution from the workload.
3. Check VPC DNS support and hostname settings.
4. Inspect private hosted-zone associations and record values.
5. Inspect Resolver rules, endpoints and forwarding targets.
6. Verify security group/NACL paths for DNS traffic.
7. Compare resolution from a second subnet or VPC.

A successful DNS lookup proves only that a name resolved; it does not prove the destination is reachable.

## 5. VPC endpoints and private AWS service access

### 5.1 Gateway endpoints

Gateway endpoints are available for supported services such as S3 and DynamoDB. They add routes to route tables and do not use endpoint ENIs or hourly endpoint charges. Endpoint policies can further restrict access.

### 5.2 Interface endpoints / AWS PrivateLink

Interface endpoints create elastic network interfaces in selected subnets and use private IP addresses. Private DNS can make standard service names resolve to endpoint addresses within the VPC. Security groups on endpoint ENIs must permit required inbound traffic from clients.

Use interface endpoints when workloads must reach supported AWS services privately without relying on NAT or public internet paths. Evaluate hourly and data-processing costs, AZ coverage, DNS behaviour and endpoint policies.

### 5.3 Endpoint policy is an additional authorization layer

An endpoint policy does not grant the caller permission to use the service. IAM and resource policies still apply. A restrictive endpoint policy can block a request that would otherwise be allowed.

## 6. VPC connectivity patterns

### 6.1 VPC peering

Peering connects two VPCs with non-overlapping CIDRs. It is not transitive: a VPC cannot use one peering connection to route through another VPC to a third. Update both sides' route tables and security controls. DNS resolution options may be needed for private hostnames.

### 6.2 Transit Gateway

Transit Gateway is a regional hub for connecting many VPCs and on-premises networks. Route tables and attachments control segmentation. Use separate TGW route tables for environments or trust zones; do not assume every attached network should communicate with every other network.

### 6.3 Site-to-Site VPN and Direct Connect

Site-to-Site VPN uses IPsec tunnels over the internet. Direct Connect provides dedicated connectivity to AWS but is not encryption by default. Many architectures combine Direct Connect with VPN for encryption or resiliency. Plan BGP, route propagation, failover, MTU and overlapping CIDRs.

### 6.4 Centralised inspection

A hub-and-spoke design can route traffic through network firewalls or third-party appliances. Consider symmetric routing, appliance health, fail-open/fail-closed behaviour, throughput, scaling, AZ failure and route propagation. Stateful appliances can break if forward and return paths traverse different devices.

## 7. Load balancers, containers and VPC networking

An Application Load Balancer or Network Load Balancer is placed in selected subnets and uses security groups where supported. For EKS, the VPC CNI assigns pod IP addresses from VPC networking resources in common configurations. Pod density can therefore be constrained by subnet IP capacity and ENI limits, not only CPU and memory.

When pods cannot obtain IPs, inspect subnet free addresses, CNI logs, ENI/IP limits, prefix delegation configuration and node instance type. Do not respond by blindly adding larger nodes without understanding address exhaustion.

## 8. Observability and troubleshooting

Useful telemetry:
- VPC Flow Logs for accepted/rejected network flow metadata.
- Route table and network interface inspection.
- Reachability Analyzer for supported configuration-path analysis.
- CloudTrail for API changes to network configuration.
- DNS query logging where enabled.
- Load balancer access logs and target health.
- Host-level tools such as `ip route`, `ss`, `dig`, `curl`, `traceroute` and packet capture where authorised.

### Repeatable packet-path runbook

For a failed connection, record source IP/ENI/subnet, destination IP/port, protocol, timestamp and expected direction. Then:
1. Resolve DNS and confirm the actual destination IP.
2. Inspect source route table and effective route.
3. Inspect source security group egress.
4. Inspect source and destination subnet NACLs in both directions.
5. Inspect intermediate route targets and attachment state.
6. Inspect destination security group ingress.
7. Check host firewall, listener and process.
8. Check return route and asymmetric routing.
9. Correlate Flow Logs and application logs.

Common cases:
- **Public EC2 unreachable:** missing public IP, missing IGW route, security group, NACL, host firewall or no listener.
- **Private EC2 cannot download packages:** no NAT route, NAT failure, DNS issue, egress restriction or missing endpoint.
- **One AZ fails:** subnet association, NAT/endpoint AZ coverage, target health or AZ-specific route.
- **S3 access fails after endpoint creation:** endpoint route/policy, bucket policy, IAM policy or DNS path.
- **VPN is up but traffic fails:** BGP/route propagation, overlapping CIDR, security controls, MTU or asymmetric return path.

## 9. Console lab: build and inspect a low-cost VPC

This lab creates networking only; it does not launch compute or create NAT Gateways.

1. Open the VPC Console in the chosen Region.
2. Create a VPC with an IPv4 CIDR such as `10.20.0.0/16` (choose a range that does not overlap existing networks).
3. Create two public and two private subnets, one pair per AZ. Use small lab CIDRs and leave room for growth.
4. Attach an Internet Gateway.
5. Create a public route table with the VPC local route and `0.0.0.0/0` to the IGW.
6. Associate only public subnets with that route table.
7. Create a private route table with only the local route. Do not add NAT for this cost-conscious exercise.
8. Associate private subnets with the private route table.
9. Inspect subnet route-table associations and available IPv4 addresses.
10. Enable Flow Logs only if you understand the destination and charges.

**Expected result:** Public subnets have an IGW default route; private subnets do not. Neither subnet is automatically reachable from the internet without the appropriate address and security controls.

**Cleanup:** Delete dependent resources in reverse order: Flow Logs, route table associations/routes, route tables, subnets, IGW attachment/IGW and VPC. Confirm no shared resources depend on them.

## 10. Terraform lab: two-AZ VPC baseline

This is a network foundation only. It deliberately omits NAT Gateways to avoid recurring cost. Private subnets therefore have no general internet egress.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
provider "aws" { region = "us-east-1" }

variable "name" { type = string, default = "network-lab" }
variable "vpc_cidr" { type = string, default = "10.20.0.0/16" }

data "aws_availability_zones" "available" { state = "available" }

resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = var.name }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags = { Name = "${var.name}-igw" }
}

locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 2)
  subnets = {
    public_a  = { az = local.azs[0], cidr = "10.20.1.0/24", public = true }
    public_b  = { az = local.azs[1], cidr = "10.20.2.0/24", public = true }
    private_a = { az = local.azs[0], cidr = "10.20.11.0/24", public = false }
    private_b = { az = local.azs[1], cidr = "10.20.12.0/24", public = false }
  }
}

resource "aws_subnet" "this" {
  for_each                = local.subnets
  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.value.az
  cidr_block              = each.value.cidr
  map_public_ip_on_launch = each.value.public
  tags = { Name = "${var.name}-${each.key}" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  tags = { Name = "${var.name}-public" }
}
resource "aws_route" "public_default" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.this.id
}
resource "aws_route_table_association" "public" {
  for_each       = { for k, v in local.subnets : k => v if v.public }
  subnet_id      = aws_subnet.this[each.key].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table" "private" {
  for_each = { for k, v in local.subnets : k => v if !v.public }
  vpc_id   = aws_vpc.this.id
  tags     = { Name = "${var.name}-${each.key}" }
}
resource "aws_route_table_association" "private" {
  for_each       = aws_route_table.private
  subnet_id      = aws_subnet.this[each.key].id
  route_table_id = each.value.id
}

output "vpc_id" { value = aws_vpc.this.id }
output "subnet_ids" { value = { for k, v in aws_subnet.this : k => v.id } }
```

Run `terraform init`, `terraform fmt -check`, `terraform validate`, inspect `terraform plan`, then apply only in a disposable account. Commit the provider lock file. Verify route-table associations in the Console. Destroy after the lab. This is an instructional baseline, not a complete production network module.

## 11. Production network design checklist

- CIDRs do not overlap with current or planned networks.
- Workloads are spread across AZs where required.
- Public ingress is limited to intended entry points.
- Application and data tiers have separate security groups.
- Egress paths are explicit and monitored.
- NAT and endpoints have AZ-resilient designs where availability requires it.
- VPC endpoints and endpoint policies are reviewed for data exfiltration paths.
- Flow Logs are enabled according to security and retention requirements.
- Hybrid routing, DNS and failover are tested.
- IPv6 is either intentionally supported or intentionally disabled.
- Route changes are reviewed as production code.
- Network costs (NAT processing, inter-AZ transfer, endpoints, Transit Gateway and data transfer) are measured.

## 12. Interview and design questions

**Why is a subnet public?** Its associated route table has a route to an Internet Gateway; public IP assignment and security controls are additional requirements for internet reachability.

**Security group vs NACL?** Security groups are stateful and attached to ENIs; NACLs are stateless subnet-level filters with ordered allow/deny rules.

**Why use one NAT per AZ?** To reduce cross-AZ dependency, improve AZ failure isolation and avoid cross-AZ data transfer for private egress.

**Is VPC peering transitive?** No. Use Transit Gateway or another deliberate routing architecture for hub-and-spoke connectivity.

**Why can a private subnet access S3 without NAT?** A gateway endpoint can install a route for S3 traffic and provide a private service path, subject to endpoint and service authorization.

**How do you troubleshoot a timeout?** Trace DNS, source route, security group egress, NACL both directions, intermediate target, destination security group/listener and return route; correlate Flow Logs.

## 13. Official references

- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
- [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [Terraform AWS VPC resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
