# AWS — Tier 1 and Tier 2 Engineering & Interview Library

Production-oriented AWS study material for DevOps and Cloud Engineers. The goal is to design, implement, secure, operate and troubleshoot real systems—not memorize definitions.

## Tier 1 — Deep expertise
| Service | Handbook | Interview bank | Scenarios / labs |
|---|---|---|---|
| IAM | [Read](./01-IAM/handbook.md) | [Read](./01-IAM/interview-questions.md) | [Scenarios](./01-IAM/scenarios.md) · [Labs](./01-IAM/hands-on-labs.md) |
| VPC | [Read](./02-VPC/handbook.md) | [Read](./02-VPC/interview-questions.md) | [Read](./02-VPC/scenarios-and-labs.md) |
| EC2 | [Read](./03-EC2/handbook.md) | [Read](./03-EC2/interview-questions.md) | [Read](./03-EC2/scenarios-and-labs.md) |
| S3 | [Read](./04-S3/handbook.md) | [Read](./04-S3/interview-questions.md) | [Read](./04-S3/scenarios-and-labs.md) |
| ELB | [Read](./05-ELB/handbook.md) | [Read](./05-ELB/interview-questions.md) | [Read](./05-ELB/scenarios-and-labs.md) |
| Auto Scaling | [Read](./06-Auto-Scaling/handbook.md) | [Read](./06-Auto-Scaling/interview-questions.md) | [Read](./06-Auto-Scaling/scenarios-and-labs.md) |
| ECR | [Read](./07-ECR/handbook.md) | [Read](./07-ECR/interview-questions.md) | [Read](./07-ECR/scenarios-and-labs.md) |
| EKS | [Read](./08-EKS/handbook.md) | [Read](./08-EKS/interview-questions.md) | [Read](./08-EKS/scenarios-and-labs.md) |
| CloudWatch | [Read](./09-CloudWatch/handbook.md) | [Read](./09-CloudWatch/interview-questions.md) | [Read](./09-CloudWatch/scenarios-and-labs.md) |
| CloudTrail | [Read](./10-CloudTrail/handbook.md) | [Read](./10-CloudTrail/interview-questions.md) | [Read](./10-CloudTrail/scenarios-and-labs.md) |
| Systems Manager | [Read](./11-Systems-Manager/handbook.md) | [Read](./11-Systems-Manager/interview-questions.md) | [Read](./11-Systems-Manager/scenarios-and-labs.md) |
| KMS | [Read](./12-KMS/handbook.md) | [Read](./12-KMS/interview-questions.md) | [Read](./12-KMS/scenarios-and-labs.md) |

## Tier 2 — Strong working knowledge
| Service | Handbook | Interview bank | Scenarios / labs |
|---|---|---|---|
| Organizations | [Read](./23-Organizations/handbook.md) | [Read](./23-Organizations/interview-questions.md) | [Read](./23-Organizations/scenarios-and-labs.md) |
| Config | [Read](./24-Config/handbook.md) | [Read](./24-Config/interview-questions.md) | [Read](./24-Config/scenarios-and-labs.md) |
| Backup | [Read](./25-Backup/handbook.md) | [Read](./25-Backup/interview-questions.md) | [Read](./25-Backup/scenarios-and-labs.md) |
| CloudFront | [Read](./26-CloudFront/handbook.md) | [Read](./26-CloudFront/interview-questions.md) | [Read](./26-CloudFront/scenarios-and-labs.md) |

## Cross-service architecture and interview practice
- [Production architecture patterns](./architecture-patterns.md)
- [Interview preparation framework](./interview-preparation.md)
- [Tier 2 cross-service architecture patterns](./tier-2-architecture-patterns.md)

## Documentation principles
- Production standards are separated from lab-only shortcuts.
- Prefer short-lived credentials, least privilege, private networking and automation.
- Explain trade-offs, failure modes, observability, recovery and cost.
- Use placeholders; never commit credentials or customer data.
- Validate quotas and service behavior against current AWS documentation.
- Include cost and cleanup guidance before billable labs.

## Study workflow
Read the handbook, draw architecture and request flow from memory, answer questions aloud, solve scenarios, then complete labs in an authorized sandbox. Finish by presenting the design as a production review.

## Official references
- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/)
