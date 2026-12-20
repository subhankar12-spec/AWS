# AWS — DevOps and Cloud Engineering Handbook

Production-oriented AWS study material for DevOps, Cloud and Platform Engineers. The goal is to design, implement, secure, operate and troubleshoot real systems—not memorize service definitions.

## Tier 1 — Core AWS services

Tier 1 is the foundation and the highest-priority study section. It contains one standalone, consolidated engineering handbook per service.

**[Open the Tier 1 handbook index](./Tier-1/README.md)**

Services: IAM, VPC, EC2, S3, Elastic Load Balancing, EC2 Auto Scaling, ECR, EKS, CloudWatch, CloudTrail, Systems Manager and KMS.

Each service handbook consolidates concepts, architecture, Console and CLI labs, Terraform, security, operational runbooks, interview Q&A, production scenarios and readiness checks.

## Tier 2 — Additional AWS services

**[Open the Tier 2 handbook index](./Tier-2/README.md)**

Services include Route 53, RDS, DynamoDB, Secrets Manager, SQS, SNS, Lambda, CodeBuild, CodeDeploy, CodePipeline, Organizations, AWS Config, AWS Backup and CloudFront.

## Cross-service architecture and interview practice

- [Production architecture patterns](./architecture-patterns.md) — how AWS services work together in real platforms.
- [Interview preparation framework](./interview-preparation.md) — design, troubleshooting and operational interview practice.

## Documentation principles

- Separate production standards from lab-only shortcuts.
- Prefer temporary credentials, least privilege, private networking and automation.
- Explain trade-offs rather than presenting every feature as universally correct.
- Use placeholders; never commit credentials or private customer data.
- Validate service behavior, quotas, pricing and provider schemas against current official documentation.
- Include cost and cleanup guidance before billable labs.

## Study workflow

Read one service handbook, draw its architecture and request flow from memory, answer interview questions aloud, solve production scenarios, then complete the labs in an authorized sandbox. Finish by explaining the design as if presenting it in a production architecture review.

## Official references

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/)
