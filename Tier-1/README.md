# Tier 1 — Core AWS Engineering Textbooks

Tier 1 is the foundation of this repository's AWS DevOps and Cloud Engineering curriculum. Each service has one standalone textbook-style guide. The guides are written as continuous learning material rather than a short overview followed by appended "advanced" or "deep-dive" sections.

## Study sequence

| Order | Service | Primary engineering capability |
|---:|---|---|
| 1 | [IAM](01-IAM.md) | Identity, trust, authorization, federation and least privilege |
| 2 | [VPC](02-VPC.md) | Addressing, routing, network boundaries and hybrid connectivity |
| 3 | [EC2](03-EC2.md) | Compute, AMIs, EBS, identity, hardening and fleet operations |
| 4 | [S3](04-S3.md) | Object storage, access control, encryption, lifecycle and recovery |
| 5 | [Elastic Load Balancing](05-ELB.md) | Traffic routing, health checks, TLS and availability |
| 6 | [EC2 Auto Scaling](06-Auto-Scaling.md) | Capacity modelling, scaling policies and instance lifecycle |
| 7 | [ECR](07-ECR.md) | Container registry, image identity and supply-chain security |
| 8 | [EKS](08-EKS.md) | Kubernetes platform operations on AWS |
| 9 | [CloudWatch](09-CloudWatch.md) | Metrics, logs, alarms and service observability |
| 10 | [CloudTrail](10-CloudTrail.md) | Audit coverage and incident investigation |
| 11 | [Systems Manager](11-Systems-Manager.md) | Secure fleet access, patching and automation |
| 12 | [KMS](12-KMS.md) | Key policy, envelope encryption and cryptographic lifecycle |

## What each textbook is expected to teach

Each guide should explain the service from first principles and progress into engineering practice:

1. Mental model, terminology, use cases and service boundaries.
2. Architecture, components, request/data/control flow and integrations.
3. Configuration choices and the trade-offs behind them.
4. Identity, authorization, network and security design.
5. Reliability, scaling, capacity, failure modes and recovery.
6. Monitoring, audit, cost and operational ownership.
7. Console walkthroughs with prerequisites, expected observations and cleanup.
8. AWS CLI workflows for inspection and troubleshooting.
9. Terraform implementation with variables, provider/module assumptions and lifecycle notes.
10. Incident runbooks, production patterns, interview questions and knowledge checks.

## How to study

- Read one chapter end to end before opening the Console.
- Draw the service's request or data path from memory.
- Run the read-only CLI inspection commands first.
- Complete labs only in an authorised disposable account.
- Read every Terraform resource and understand its dependencies before planning or applying.
- Explain the failure modes and recovery process aloud.
- Use official AWS documentation to verify service limits, current defaults, supported versions and pricing.

## Production vs learning labs

A lab is intentionally smaller and cheaper than a production architecture. It may omit multi-account governance, central logging, private connectivity, high availability, security services or disaster recovery. Those omissions must be explicit.

Never copy a lab into production without reviewing identity, network exposure, encryption, logging, backup, availability, quotas, cost, change control and recovery. Do not run destructive commands against production resources.

## Terraform and validation standard

Terraform examples use the HashiCorp AWS provider v6 constraint unless a specific module imposes a stricter minimum. EKS module examples pin the module version and state Kubernetes version assumptions. These examples are educational starting points, not a claim that they have been applied in an AWS account.

Before using any example:
- Install a compatible Terraform version.
- Run `terraform fmt -check` and `terraform validate`.
- Review the exact provider/module versions and commit the dependency lock file.
- Run `terraform plan` and inspect every proposed change.
- Apply only in a disposable account with a cost limit.
- Verify the result in AWS and destroy only after checking dependencies and retained data.

## Version-sensitive topics

AWS service behaviour, EKS supported Kubernetes versions, provider schemas, module inputs, quotas and prices change. EKS examples should be checked against the current [EKS Kubernetes version lifecycle](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) and [Terraform EKS module release](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest) before use.

## Quality and validation status

This rewrite replaces the prior consolidated documents with one coherent guide per service. It removes duplicate source headings and appended extension sections. It is a substantial editorial rebuild, but it is not yet represented as execution-validated:
- Markdown structure and internal links are being checked.
- Terraform CLI/OpenTofu are not installed in the current authoring runtime, so HCL has not been run through `fmt`, `validate` or `plan`.
- Console walkthroughs have not been executed in a live AWS account.
- AWS provider and module version assumptions have been refreshed from current registry documentation, but must still be validated in the learner's environment.

The purpose is to make these guides the primary study references for the listed services—not to promise coverage of every possible interview question or every production architecture.
