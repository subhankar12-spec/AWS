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


## Revised depth contract (v2)

The existing guides are a starting consolidation, not the finished Tier 1 curriculum. The v2 revision will rebuild the service chapters around engineering competence rather than document length. Each chapter must explain not only what a feature is, but why it exists, how it behaves under load and failure, how to design it safely, how to operate it, and how to prove the configuration works.

### Required coverage in every service chapter

1. **First principles:** problem solved, service boundaries, core resource model, terminology, regional/global scope, control plane vs data plane where relevant.
2. **Architecture and internals:** request lifecycle, data/control flows, dependencies, consistency and delivery semantics, state transitions, failure domains, service integrations.
3. **Configuration mastery:** every major configuration dimension, defaults, interactions, constraints, quotas, scaling limits and operational consequences. Explain what changes when a setting is changed.
4. **Production design:** reference architectures, multi-AZ/Region decisions, HA/DR, isolation, security boundaries, least privilege, encryption, networking, compliance and cost trade-offs.
5. **Day-2 operations:** deployment/change strategy, upgrades, patching, capacity, backup/restore, monitoring, logging, audit, SLOs, alert design, runbooks and ownership.
6. **Failure engineering:** symptom → hypotheses → evidence → diagnosis → safe remediation → verification. Include realistic incidents, misleading symptoms and rollback paths.
7. **AWS Console lab:** prerequisites, exact navigation and values, rationale for each setting, validation evidence, expected results, cleanup and cost risks.
8. **Terraform lab:** complete coherent project, pinned provider constraints, variables, locals, resources, outputs, dependencies, validation commands, plan review, apply, verification, drift/change handling and destroy. Mark anything not executed as unvalidated.
9. **CLI and automation:** common operational commands with flags explained, expected output shape, scripting patterns, idempotency and safe automation practices.
10. **Interview and design practice:** fundamentals, scenario questions, troubleshooting questions and senior-level trade-off discussions with reasoned answers—not one-line definitions.
11. **Knowledge boundaries:** adjacent services and topics a DevOps engineer should understand, plus clearly marked specialist areas that need separate study.
12. **References:** official AWS service docs, API/CLI references, quotas, pricing and Terraform Registry documentation.

### Depth and quality gates

- No generic section should be copied unchanged across services where service-specific behavior matters.
- Every major feature must include its operational consequence and at least one realistic use case or failure mode.
- Every lab must state prerequisites, validation and cleanup. A command without an explanation or expected observation is incomplete.
- Terraform must be internally consistent. Syntax/provider validation must be reported honestly; unexecuted examples must be labelled unvalidated.
- Production patterns and lab-only shortcuts must be visibly separated.
- Interview answers must explain the reasoning and trade-offs expected from an engineer with production responsibility.
- Do not claim a guide is complete because it is long. Review for missing concepts, incorrect assumptions, broken links, unsafe defaults and unexplained jargon.

### Scope note

The target is broad DevOps/Cloud Engineer competence for each core service, not every specialist feature or every AWS certification objective. The chapter must identify advanced specialist topics explicitly rather than implying they are covered. No handbook can guarantee a particular interview outcome.


---

## v2 engineering revision status

The v2 branch is a deeper revision of the merged Tier 1 baseline. It adds service-specific engineering chapters, operational runbooks, additional Console exercises and Terraform reference implementations. The goal is to make Tier 1 materially more rigorous than the current Tier 2 material.

### v2 review principles
- Treat each service as an engineering system with lifecycle, dependencies, failure modes, security and operational ownership.
- Explain the actual request/data/control path rather than relying on feature lists.
- Include practical Console steps with validation and cleanup.
- Include Terraform examples that show resource relationships and deployment workflow.
- Separate lab simplifications from production architecture.
- Include incident runbooks and senior-level design questions.
- Never label code as validated unless it has been executed against the stated Terraform/provider versions and AWS service behavior.

### Validation status
The Terraform examples in this revision are **not yet execution-validated**. The current working environment does not have the Terraform CLI installed, and no AWS apply has been performed. Treat the HCL as a reviewable learning implementation, not as verified production code. Before this revision is marked ready:
1. Run terraform fmt and terraform validate for each self-contained example.
2. Resolve provider schema/deprecation warnings against the pinned provider.
3. Review IAM policies, trust relationships and destructive lifecycle behavior.
4. Apply the labs in a disposable AWS account where cost permits.
5. Capture expected outputs and verify cleanup.
6. Check internal Markdown links, code fences and heading structure.
7. Review service-specific coverage against current AWS documentation.

### Important production distinction
A low-cost lab may intentionally omit multi-AZ NAT, private-only endpoints, central logging, WAF, organization controls, backup isolation or production-grade access boundaries. Such omissions must be called out and must not be copied into production without design review. The guides describe production considerations but do not replace threat modelling, architecture review, compliance requirements or service-specific AWS documentation.
