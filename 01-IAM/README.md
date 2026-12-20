# 01 — AWS Identity and Access Management (IAM)

IAM is first because identity and authorization underpin almost every AWS workload and automation workflow.

## Documents
- [Engineering handbook](./handbook.md) — policy model, identity types, STS, cross-account access, federation, workload identity, governance, troubleshooting and Terraform.
- [Interview questions](./interview-questions.md) — 60 questions from fundamentals through architecture and incident diagnosis.
- [Production scenarios](./scenarios.md) — realistic access failures and design exercises.
- [Hands-on labs](./hands-on-labs.md) — safe CLI/policy exercises, cross-account access, OIDC and EKS workload identity.

## Recommended order
1. Handbook sections 1–7: identities, policy language and evaluation.
2. Sections 8–10: EC2/ECS/EKS identity, CI/CD federation and governance.
3. Interview bank: explain concepts without memorizing paragraphs.
4. Scenario workbook: diagnose from principal, action, resource and context.
5. Labs: implement only in an authorized sandbox.

## Completion standard
You can identify the caller, explain the trust relationship, determine requested action/resource, enumerate relevant policy layers, and prove the cause of an authorization failure without granting broad administrator permissions.