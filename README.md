# AWS — Tier 1 Engineering & Interview Library

Production-oriented AWS study material for DevOps and Cloud Engineers. The goal is to design, implement, secure, operate and troubleshoot real systems—not memorize service definitions.

## Tier 1 service library

| # | Service | Handbook | Interview bank | Scenarios / labs |
|---:|---|---|---|---|
| 01 | IAM | [Read](./01-IAM/handbook.md) | [60 Q&A](./01-IAM/interview-questions.md) | [Open](./01-IAM/scenarios.md) · [Labs](./01-IAM/hands-on-labs.md) |
| 02 | VPC | [Read](./02-VPC/handbook.md) | [Open](./02-VPC/interview-questions.md) | [Open](./02-VPC/scenarios-and-labs.md) |
| 03 | EC2 | [Read](./03-EC2/handbook.md) | [Open](./03-EC2/interview-questions.md) | [Open](./03-EC2/scenarios-and-labs.md) |
| 04 | S3 | [Read](./04-S3/handbook.md) | [Open](./04-S3/interview-questions.md) | [Open](./04-S3/scenarios-and-labs.md) |
| 05 | Elastic Load Balancing | [Read](./05-ELB/handbook.md) | [Open](./05-ELB/interview-questions.md) | [Open](./05-ELB/scenarios-and-labs.md) |
| 06 | EC2 Auto Scaling | [Read](./06-Auto-Scaling/handbook.md) | [Open](./06-Auto-Scaling/interview-questions.md) | [Open](./06-Auto-Scaling/scenarios-and-labs.md) |
| 07 | ECR | [Read](./07-ECR/handbook.md) | [Open](./07-ECR/interview-questions.md) | [Open](./07-ECR/scenarios-and-labs.md) |
| 08 | EKS | [Read](./08-EKS/handbook.md) | [Open](./08-EKS/interview-questions.md) | [Open](./08-EKS/scenarios-and-labs.md) |
| 09 | CloudWatch | [Read](./09-CloudWatch/handbook.md) | [Open](./09-CloudWatch/interview-questions.md) | [Open](./09-CloudWatch/scenarios-and-labs.md) |
| 10 | CloudTrail | [Read](./10-CloudTrail/handbook.md) | [Open](./10-CloudTrail/interview-questions.md) | [Open](./10-CloudTrail/scenarios-and-labs.md) |
| 11 | Systems Manager | [Read](./11-Systems-Manager/handbook.md) | [Open](./11-Systems-Manager/interview-questions.md) | [Open](./11-Systems-Manager/scenarios-and-labs.md) |
| 12 | KMS | [Read](./12-KMS/handbook.md) | [Open](./12-KMS/interview-questions.md) | [Open](./12-KMS/scenarios-and-labs.md) |

Each service folder has a README with its learning sequence.

## Tier 2 service library

- [Tier 2 — 14 additional AWS services](./Tier-2/README.md) — managed databases, DNS, event-driven systems, CI/CD, governance, backup and content delivery.

## Cross-service architecture and interview practice

- [Production architecture patterns](./architecture-patterns.md) — how Tier 1 services work together in real platforms.
- [Interview preparation framework](./interview-preparation.md) — how to answer design, troubleshooting and operational questions.

## Standard format

Each service pack includes:
1. Detailed engineering handbook: mental model, architecture, internals, integrations, security, reliability, operations and cost.
2. Interview bank: fundamentals through senior-level design and troubleshooting.
3. Production scenarios: incident diagnosis and trade-offs.
4. Hands-on labs: CLI/design exercises, validation and cleanup guidance.

## Documentation principles

- Separate production standards from lab-only shortcuts.
- Prefer temporary credentials, least privilege, private networking and automation.
- Explain trade-offs rather than presenting every feature as universally correct.
- Use placeholders; never commit credentials or private customer data.
- Validate service behavior, quotas and limits against current official AWS documentation.
- Include cost and cleanup guidance before billable labs.

## Study workflow

Read one service handbook, draw its architecture and request flow from memory, answer questions aloud, solve scenarios, then complete labs in an authorized sandbox. Finish by explaining the design as if presenting in a production review.

## Official references

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/)