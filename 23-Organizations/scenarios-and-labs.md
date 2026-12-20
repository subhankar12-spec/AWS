# Organizations — Production Scenarios and Hands-on Labs

## Scenario 1 — Primary incident
**Symptom:** AccessDenied appears across accounts after a change: inspect root/OU/account SCP inheritance, explicit denies, permission boundaries, resource policies and service assumptions. Test in a sandbox OU and preserve recovery access.

Establish impact/time window; inspect events and recent deployments; verify identity/resource/KMS policies and network path; correlate metrics/logs; test from actual consumer context. Mitigate with smallest reversible change. Preserve evidence; do not use broad permissions or disable security. Add alarms and regression checks.

## Scenario 2 — Security review
A workload needs access from another account/runtime. Design trust/resource policies, scope actions/resources, use encryption and audit. Demonstrate allowed and denied requests; explain SCP and KMS effects.

## Scenario 3 — Capacity and cost
Traffic rises and throttling or charges increase. Establish baseline/peak demand, inspect quotas and metrics, identify hot spots, compare scaling/caching/batching/architecture alternatives and estimate cost.

## Lab 1 — Read-only discovery
Run `aws sts get-caller-identity` and `aws configure list`. Identify region, resource IDs, dependencies, encryption and access policies with describe/list commands. Inspect CloudTrail and CloudWatch metrics. Record request path, security boundary and cost drivers. Validation: explain path and three failure points. Cleanup: none.

## Lab 2 — Terraform lifecycle
Define provider/account/region explicitly and dedicated state. Add resource, least-privilege policy, encryption and logging. Run `terraform fmt`, `terraform validate`, `terraform plan`; inspect destructive changes. Apply only lab-owned resources, verify by CLI and consumer test, then destroy only lab resources. Ensure no credentials in source/state and no orphaned billable resources.

## Lab 3 — Failure injection
Capture baseline metrics/logs; introduce one reversible fault in a dedicated test resource; observe alarms; identify failing layer; restore and validate end-to-end; write incident report. Never inject faults into shared/production resources without approved game day.

## Lab 4 — Runbook
Document customer symptoms, dashboards, first five checks, safe mitigations, rollback, escalation owner, recovery validation, evidence, quota and cost checks.

## Completion criteria
Explain architecture/trade-offs, show secure Terraform and CLI verification, diagnose incident from evidence, demonstrate rollback/restore and identify a lab-only shortcut.
