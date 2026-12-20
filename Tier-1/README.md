# Tier 1 — Core AWS Engineering Handbooks

Tier 1 contains the foundational services expected of a DevOps, Cloud or Platform Engineer. These are the services on which most AWS architectures depend.

## Study standard

Each service is a standalone handbook. It combines the former handbook, labs, scenarios and interview material into one learning path. The goal is to make each guide a serious primary study resource—not a short revision sheet.

Every guide should cover:

1. First-principles mental model, terminology and architecture.
2. Service internals, request/data/control flows and important limits.
3. Production design patterns, failure domains, security boundaries and trade-offs.
4. AWS Console lab with prerequisites, exact configuration intent, validation and cleanup.
5. Terraform implementation with provider constraints, variables, outputs, deployment, verification and destroy guidance.
6. AWS CLI workflows with explanations and expected observations.
7. Monitoring, logging, audit, troubleshooting and incident runbooks.
8. Cost drivers, scaling, resilience, backup/recovery and operational ownership.
9. Interview questions with reasoned answers and senior-level design scenarios.
10. Production readiness checklist and official references.

## Services

| Guide | Service | Why it matters |
|---|---|---|
| [01 — IAM](01-IAM.md) | Identity and Access Management | Authentication, authorization, workload identity and least privilege |
| [02 — VPC](02-VPC.md) | Virtual Private Cloud | Network isolation, routing, connectivity and traffic control |
| [03 — EC2](03-EC2.md) | Elastic Compute Cloud | Compute, storage, bootstrapping and instance operations |
| [04 — S3](04-S3.md) | Simple Storage Service | Durable object storage, data protection and access control |
| [05 — Elastic Load Balancing](05-ELB.md) | ALB, NLB and GWLB | Traffic distribution, health checks and ingress |
| [06 — Auto Scaling](06-Auto-Scaling.md) | EC2 Auto Scaling | Fleet lifecycle, capacity and resilient deployments |
| [07 — ECR](07-ECR.md) | Elastic Container Registry | Container image lifecycle, security and delivery |
| [08 — EKS](08-EKS.md) | Elastic Kubernetes Service | Managed Kubernetes architecture and operations |
| [09 — CloudWatch](09-CloudWatch.md) | Amazon CloudWatch | Metrics, logs, alarms and operational observability |
| [10 — CloudTrail](10-CloudTrail.md) | AWS CloudTrail | API audit, governance and incident investigation |
| [11 — Systems Manager](11-Systems-Manager.md) | AWS Systems Manager | Fleet management, patching, automation and secure access |
| [12 — KMS](12-KMS.md) | Key Management Service | Encryption, key policy and cryptographic authorization |

## How to study

- Read the mental model before memorizing service features.
- Draw the architecture and explain every trust/network boundary.
- Complete the lab in a disposable sandbox; verify the expected outcome.
- Run Terraform through `fmt`, `validate`, `plan`, `apply`, verification and controlled cleanup.
- Reproduce at least one failure scenario and diagnose it from evidence.
- Answer interview questions aloud, explaining trade-offs rather than reciting definitions.
- Revisit official AWS documentation for changing quotas, defaults, pricing and provider schemas.

## Lab safety and production distinction

Examples are educational starting points, not universal production blueprints. Production designs must account for account boundaries, organizational guardrails, threat model, compliance, availability targets, recovery objectives, observability, operational ownership and cost. Never run destructive labs in a production account. Review Terraform plans before applying and inspect resources before destroying them.

**Production standard** means the pattern is suitable as a baseline for a reviewed production design, subject to environment-specific requirements. **Lab-only** means a simplification made to reduce setup time or cost; it must not be copied into production without redesign.

## Quality note

A handbook can prepare you deeply, but no document guarantees passing every interview. Use the guides alongside hands-on practice, current AWS documentation and the ability to explain decisions under changing constraints.
