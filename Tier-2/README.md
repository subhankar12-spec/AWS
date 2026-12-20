# AWS Tier 2 — Deep-Dive Service Handbooks

Tier 2 extends the Tier 1 foundation into DNS, managed databases, event-driven integration, CI/CD, governance, content delivery and recovery.

## Service handbooks

Each service is now documented in **one standalone Markdown file**. The file combines fundamentals, architecture, security, Console lab, Terraform lab, CLI, operations, troubleshooting, cost, interview questions and production readiness.

| # | Service | Complete guide |
|---:|---|---|
| 01 | Route 53 | [01-Route-53.md](./01-Route-53.md) |
| 02 | RDS | [02-RDS.md](./02-RDS.md) |
| 03 | DynamoDB | [03-DynamoDB.md](./03-DynamoDB.md) |
| 04 | Secrets Manager | [04-Secrets-Manager.md](./04-Secrets-Manager.md) |
| 05 | SQS | [05-SQS.md](./05-SQS.md) |
| 06 | SNS | [06-SNS.md](./06-SNS.md) |
| 07 | Lambda | [07-Lambda.md](./07-Lambda.md) |
| 08 | CodeBuild | [08-CodeBuild.md](./08-CodeBuild.md) |
| 09 | CodeDeploy | [09-CodeDeploy.md](./09-CodeDeploy.md) |
| 10 | CodePipeline | [10-CodePipeline.md](./10-CodePipeline.md) |
| 11 | Organizations | [11-Organizations.md](./11-Organizations.md) |
| 12 | AWS Config | [12-AWS-Config.md](./12-AWS-Config.md) |
| 13 | AWS Backup | [13-AWS-Backup.md](./13-AWS-Backup.md) |
| 14 | CloudFront | [14-CloudFront.md](./14-CloudFront.md) |

## Cross-service material

- [Architecture patterns](./architecture-patterns.md): DNS, edge delivery, application data, asynchronous messaging, CI/CD, governance and recovery.
- [Interview preparation](./interview-preparation.md): design frameworks, incident prompts and study sequence.

## How to study each service

1. Read the concepts and draw the request/data flow from memory.
2. Explain the security model and identify every trust boundary.
3. Complete the AWS Console lab and verify the result.
4. Recreate the same architecture with Terraform; understand every resource and dependency.
5. Run the CLI checks and troubleshoot at least one controlled failure.
6. Answer the interview questions aloud, including trade-offs and production scenarios.
7. Review cost, quotas, regional support and cleanup before finishing.

## Quality and safety notes

The guides are intended as primary study references, but AWS service behavior, provider schemas, pricing, quotas and supported features evolve. Always validate the current official AWS documentation and Terraform provider schema before production use. Console and Terraform labs are designed for disposable environments; never run destructive exercises in shared or production accounts.

A successful interview answer should connect concepts to a real operational decision: why this service, how it works, how it fails, how it is secured, how it is observed, how it recovers and what it costs.
