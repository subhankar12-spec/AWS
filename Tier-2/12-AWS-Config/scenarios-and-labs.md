# AWS Config — Production Scenarios and Hands-on Labs

> Use an authorized sandbox, budget alert, least-privilege role and disposable resources. Never inject faults into shared or production systems.

## Scenario — Recorder stopped; resource type not recorded; delivery bucket policy denies writes; rule evaluation delayed; aggregator authorization missing; remediation loop/destructive correction.

**Triage:** Establish impact and start time. Identify affected resource, principal, request ID and recent changes. Inspect service events, CloudTrail, CloudWatch metrics/logs and application telemetry. Reproduce safely and change one variable at a time.

**Operational signals:** Check recorder status, resource coverage, delivery channel, rule evaluation status, aggregator authorization and Region scope. Distinguish NON_COMPLIANT from NOT_APPLICABLE and evaluation errors. Auto-remediation must be idempotent and safe.

## Lab 1 — Baseline and validation

1. Read [official documentation](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html).
2. Create or identify a disposable resource using the smallest suitable configuration.
3. Apply a dedicated IAM role with only required actions.
4. Configure encryption, logging and network access deliberately.
5. Execute a happy-path request and capture CLI/API evidence.
6. Run a negative test and verify expected denial/failure.
7. Record configuration, metrics and audit evidence.

## Lab 2 — Controlled failure injection

1. Save a known-good baseline.
2. Introduce one reversible fault from the scenario above.
3. Predict the symptom and metric/log that should change.
4. Diagnose from evidence, restore baseline and prove recovery.
5. Write an incident timeline and preventive action.

## Lab 3 — Terraform workflow

1. Model resource and dependencies with variables/outputs.
2. Keep secrets out of source, plans and state; protect remote state.
3. Run `terraform fmt -check`, `terraform validate` and inspect `terraform plan`.
4. Review replacements, public exposure, IAM scope and cost before apply.
5. Re-run plan to verify drift is absent.
6. Destroy disposable resources and verify no billable dependencies remain.

## Lab 4 — Operational runbook

Document symptoms, severity, owner, dashboards, diagnostic commands, mitigation/rollback, recovery validation and escalation. State explicitly what the service does not guarantee.

## Completion criteria

- Draw request/data flow and trust boundaries.
- Explain consistency, retry, delivery and failover behavior.
- Identify key metrics and audit evidence.
- Estimate major cost drivers.
- Restore baseline and verify cleanup.
