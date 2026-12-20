# AWS Tier 2 — Production Engineering and Interview Library

Tier 2 extends the Tier 1 foundation into application delivery, managed data, event-driven integration, governance, content delivery and recovery.

## Service index

| # | Service | Handbook | Interview questions | Scenarios and labs |
|---:|---|---|---|---|
| 01 | Route 53 | [Read](./01-Route-53/handbook.md) | [Q&A](./01-Route-53/interview-questions.md) | [Labs](./01-Route-53/scenarios-and-labs.md) |
| 02 | RDS | [Read](./02-RDS/handbook.md) | [Q&A](./02-RDS/interview-questions.md) | [Labs](./02-RDS/scenarios-and-labs.md) |
| 03 | DynamoDB | [Read](./03-DynamoDB/handbook.md) | [Q&A](./03-DynamoDB/interview-questions.md) | [Labs](./03-DynamoDB/scenarios-and-labs.md) |
| 04 | Secrets Manager | [Read](./04-Secrets-Manager/handbook.md) | [Q&A](./04-Secrets-Manager/interview-questions.md) | [Labs](./04-Secrets-Manager/scenarios-and-labs.md) |
| 05 | SQS | [Read](./05-SQS/handbook.md) | [Q&A](./05-SQS/interview-questions.md) | [Labs](./05-SQS/scenarios-and-labs.md) |
| 06 | SNS | [Read](./06-SNS/handbook.md) | [Q&A](./06-SNS/interview-questions.md) | [Labs](./06-SNS/scenarios-and-labs.md) |
| 07 | Lambda | [Read](./07-Lambda/handbook.md) | [Q&A](./07-Lambda/interview-questions.md) | [Labs](./07-Lambda/scenarios-and-labs.md) |
| 08 | CodeBuild | [Read](./08-CodeBuild/handbook.md) | [Q&A](./08-CodeBuild/interview-questions.md) | [Labs](./08-CodeBuild/scenarios-and-labs.md) |
| 09 | CodeDeploy | [Read](./09-CodeDeploy/handbook.md) | [Q&A](./09-CodeDeploy/interview-questions.md) | [Labs](./09-CodeDeploy/scenarios-and-labs.md) |
| 10 | CodePipeline | [Read](./10-CodePipeline/handbook.md) | [Q&A](./10-CodePipeline/interview-questions.md) | [Labs](./10-CodePipeline/scenarios-and-labs.md) |
| 11 | Organizations | [Read](./11-Organizations/handbook.md) | [Q&A](./11-Organizations/interview-questions.md) | [Labs](./11-Organizations/scenarios-and-labs.md) |
| 12 | AWS Config | [Read](./12-AWS-Config/handbook.md) | [Q&A](./12-AWS-Config/interview-questions.md) | [Labs](./12-AWS-Config/scenarios-and-labs.md) |
| 13 | AWS Backup | [Read](./13-AWS-Backup/handbook.md) | [Q&A](./13-AWS-Backup/interview-questions.md) | [Labs](./13-AWS-Backup/scenarios-and-labs.md) |
| 14 | CloudFront | [Read](./14-CloudFront/handbook.md) | [Q&A](./14-CloudFront/interview-questions.md) | [Labs](./14-CloudFront/scenarios-and-labs.md) |

## Cross-service material

- [Architecture patterns](./architecture-patterns.md): DNS, edge delivery, application data, asynchronous messaging, CI/CD, governance and recovery.
- [Interview preparation](./interview-preparation.md): design frameworks, incident prompts and a study sequence.

## Engineering standard

Every design should make explicit: trust boundaries, request/data flow, failure domains, recovery objectives, observability, capacity limits, cost model and operational ownership. Production recommendations are distinguished from disposable lab shortcuts. Verify current quotas, regional availability and pricing in official AWS documentation before implementation.

## Suggested sequence

1. Route 53 and CloudFront — request entry and global delivery.
2. RDS and DynamoDB — managed relational and NoSQL data.
3. Secrets Manager — credential lifecycle and workload integration.
4. SQS, SNS and Lambda — decoupled event processing.
5. CodeBuild, CodeDeploy and CodePipeline — delivery automation.
6. Organizations and Config — account governance and compliance.
7. AWS Backup — recovery engineering.

Complete the handbook, draw the request flow, answer the interview bank aloud, then run labs in a sandbox. For every lab, verify cleanup and inspect billing before leaving resources running.
