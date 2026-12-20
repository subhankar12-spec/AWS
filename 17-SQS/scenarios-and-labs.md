# SQS — Production Scenarios and Hands-on Labs

## Scenario 1 — Primary incident
**Symptom:** Queue depth rises while consumers appear healthy. Compare visible/in-flight counts, oldest-message age, receive/delete rates, processing time, throttles, downstream saturation, visibility timeout and DLQ growth. Scale only when dependencies can absorb it.

**Investigation:** establish impact and time window; inspect service events and recent deployments; verify identity/resource/KMS policies and network path; correlate metrics and logs; test from the actual consumer context.

**Mitigation:** choose the smallest reversible change. Preserve evidence; do not respond with broad permissions or by disabling security controls.

**Prevention:** add an alarm or deployment assertion, document the runbook and test the failure mode in an isolated environment.

## Scenario 2 — Security review
A workload needs access from a separate account or runtime. Design the trust and resource-policy boundary, restrict actions/resources, use encryption and audit access. Demonstrate an allowed request and a denied request. Explain SCP and KMS effects.

## Scenario 3 — Capacity and cost
Traffic grows and the service throttles or costs rise. Establish baseline/peak demand, inspect quotas and per-resource metrics, identify hot spots or inefficient request patterns, then compare scaling, caching, batching and architecture alternatives. Estimate cost before changing.

## Lab 1 — Read-only discovery
- Run `aws sts get-caller-identity` and `aws configure list`.
- Identify region, resource IDs, dependencies, encryption and access policies with relevant describe/list commands.
- Inspect CloudTrail events and CloudWatch metrics where available.
- Record request path, security boundary and cost drivers.

**Validation:** explain the request path and identify three failure points. **Cleanup:** none.

## Lab 2 — Terraform lifecycle
- Define provider/account/region explicitly and use a dedicated state backend.
- Add the resource, least-privilege role/policy, encryption and logging.
- Run `terraform fmt`, `terraform validate`, `terraform plan`; inspect destructive changes.
- Apply only to lab-owned resources; verify using CLI and a consumer-side test.
- Change one setting, review/apply the plan, then destroy lab-owned resources.

**Validation:** no credentials in source/state outputs, no unintended public exposure and no orphaned billable resources.

## Lab 3 — Failure injection and recovery
Capture baseline metrics/logs; introduce one reversible fault in a dedicated test resource; observe alarms; identify the failing layer; restore and validate end-to-end behavior; write an incident report with evidence and prevention.

**Production warning:** never inject faults into shared/production resources without an approved game-day plan.

## Lab 4 — Operations runbook
Document customer symptoms, dashboard links, first five checks, safe mitigations, rollback, escalation owner, recovery validation, evidence, quota and cost checks.

## Completion criteria
- Explain architecture and trade-offs without notes.
- Show a secure Terraform plan and CLI verification.
- Diagnose the primary incident from evidence.
- Demonstrate safe rollback/restore.
- Explain cost drivers and one lab-only shortcut that must not reach production.
