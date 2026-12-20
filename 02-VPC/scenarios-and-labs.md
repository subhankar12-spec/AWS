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