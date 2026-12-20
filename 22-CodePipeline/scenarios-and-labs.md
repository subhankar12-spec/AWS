# CodePipeline — Production Scenarios and Hands-on Labs

## Scenario 1 — Primary incident
**Symptom:** Pipeline succeeds but production runs wrong release: trace source revision, artifact identity, action inputs/outputs, deploy account/region, downstream status and post-deploy health. Green orchestration is not application correctness.

Establish impact/time window; inspect service events and deployments; verify identity/resource/KMS policies and network path; correlate metrics/logs; test from the actual consumer context. Mitigate with the smallest reversible change. Preserve evidence; do not use broad permissions or disable security controls. Add an alarm/assertion and regression test.

## Scenario 2 — Security review
A workload needs access from another account or runtime. Design trust/resource policies, scope actions/resources, use encryption and audit access. Demonstrate allowed and denied requests; explain SCP and KMS effects.

## Scenario 3 — Capacity and cost
Traffic grows and throttling or charges rise. Establish baseline/peak demand, inspect quotas and metrics, identify hot spots or inefficient patterns, compare scaling/caching/batching/architecture alternatives, and estimate cost before changing.

## Lab 1 — Read-only discovery
- Run `aws sts get-caller-identity` and `aws configure list`.
- Identify region, resource IDs, dependencies, encryption and access policies using describe/list commands.
- Inspect CloudTrail and CloudWatch metrics where available.
- Record request path, security boundary and cost drivers.
Validation: explain the request path and identify three failure points. Cleanup: none.

## Lab 2 — Terraform lifecycle
- Define provider/account/region explicitly and use dedicated state.
- Add resource, least-privilege role/policy, encryption and logging.
- Run `terraform fmt`, `terraform validate`, `terraform plan`; inspect destructive changes.
- Apply only to lab-owned resources; verify with CLI and consumer test.
- Change one setting, review/apply, then destroy lab-owned resources.
Validation: no credentials in source/state outputs, no unintended public exposure and no orphaned billable resources.

## Lab 3 — Failure injection
Capture baseline metrics/logs; introduce one reversible fault in a dedicated test resource; observe alarms; identify the failing layer; restore and validate end-to-end behavior; write an incident report with evidence and prevention. Never inject faults into shared/production resources without an approved game-day plan.

## Lab 4 — Operations runbook
Document customer symptoms, dashboards, first five checks, safe mitigations, rollback, escalation owner, recovery validation, evidence, quota and cost checks.

## Completion criteria
Explain architecture/trade-offs, show secure Terraform and CLI verification, diagnose the incident from evidence, demonstrate rollback/restore and identify a lab-only shortcut.
