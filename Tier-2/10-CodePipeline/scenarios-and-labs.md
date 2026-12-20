# AWS CodePipeline — Production Scenarios and Hands-on Labs

> Use an authorized sandbox, budget alert, least-privilege role and disposable resources. Never inject faults into shared or production systems.

## Scenario — Role cannot assume target role, artifact decrypt denied, source connection/webhook failure, stale concurrent execution, approval delay or deployment of untested artifact.

**Triage:** Establish impact and start time. Identify the affected resource, principal, request ID and recent changes. Inspect service events, CloudTrail, CloudWatch metrics/logs and application telemetry. Reproduce with a safe test request and change one variable at a time.

**Operational signals:** Inspect execution, stage/action output, artifact identity, source revision and CloudTrail changes. Define retries and rollback per stage. Green pipeline means configured actions passed, not that the application meets SLOs.

## Lab 1 — Baseline and validation

1. Read [official documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html).
2. Create or identify a disposable resource using the smallest suitable configuration.
3. Apply a dedicated IAM role with only required actions.
4. Configure encryption, logging and network access deliberately.
5. Execute a happy-path request and capture CLI/API evidence.
6. Run one negative test and verify expected denial/failure.
7. Record configuration, metrics and audit evidence.

## Lab 2 — Controlled failure injection

1. Save a known-good baseline.
2. Introduce one reversible fault from the scenario above.
3. Predict the symptom and metric/log that should change.
4. Diagnose from evidence rather than guessing.
5. Restore baseline and prove recovery.
6. Write an incident timeline and preventive action.

## Lab 3 — Terraform workflow

1. Model the resource and dependencies using variables and outputs.
2. Keep secrets out of source, plans and state; protect remote state.
3. Run `terraform fmt -check`, `terraform validate` and inspect `terraform plan`.
4. Review replacements, public exposure, IAM scope and cost before apply.
5. Re-run plan to verify drift is absent.
6. Destroy disposable resources and verify no billable dependencies remain.

## Lab 4 — Runbook

Document symptoms, severity, owner, dashboards, diagnostic commands, mitigation/rollback, recovery validation and escalation. State explicitly what the service does not guarantee.

## Completion criteria

- Draw the request/data flow and trust boundaries.
- Explain consistency, retry, delivery and failover behavior.
- Identify key metrics and audit evidence.
- Estimate major cost drivers.
- Restore baseline and verify cleanup.
