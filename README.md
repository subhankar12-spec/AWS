# AWS — Tier 1 Engineering & Interview Library

Production-oriented AWS study material for DevOps and Cloud Engineers. Learn to design, implement, secure, operate and troubleshoot real systems—not just memorize service definitions.

## Tier 1 sequence

| # | Service | Engineering focus |
|---:|---|---|
| 01 | [IAM](./01-IAM/README.md) | Identity, authorization, federation, workload access |
| 02 | VPC | Subnets, routes, gateways, endpoints, DNS, security |
| 03 | EC2 | Compute, AMIs, EBS, metadata, operations |
| 04 | S3 | Object model, policies, encryption, lifecycle, replication |
| 05 | ELB | ALB/NLB, target groups, health checks, TLS |
| 06 | EC2 Auto Scaling | Capacity, health replacement, lifecycle hooks |
| 07 | ECR | Image lifecycle, scanning, authentication |
| 08 | EKS | Kubernetes control plane, networking, IAM, operations |
| 09 | CloudWatch | Metrics, logs, alarms, dashboards |
| 10 | CloudTrail | Audit events and investigation |
| 11 | Systems Manager | Fleet management, Session Manager, patching |
| 12 | KMS | Key policies, grants, encryption, audit |

## Standard format for each service

1. Detailed engineering handbook: mental model, architecture, internals, integrations, security, reliability, operations and cost.
2. Interview bank: fundamentals through senior-level design and troubleshooting.
3. Production scenario workbook: incident diagnosis and architecture exercises.
4. Hands-on labs: CLI, Terraform, validation, cleanup and cost warnings.
5. Quick reference: commands, decision tables and common failure modes.

## Documentation principles

- Separate production standards from lab-only shortcuts.
- Prefer temporary credentials, least privilege, private networking and automation.
- Explain trade-offs rather than presenting every feature as universally correct.
- Use placeholders; never commit credentials or private customer data.
- Validate behavior, quotas and limits against current official AWS documentation.
- Include cost and cleanup guidance before billable labs.

## Current progress

- [01 — IAM](./01-IAM/README.md): engineering handbook, 60 interview questions, production scenarios and hands-on labs.

## Study workflow

Read the handbook, draw architecture and request flows from memory, answer questions aloud, solve scenarios, then complete labs in an authorized sandbox. Finish by explaining the design as if presenting in a production review.

## Official references

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/)
