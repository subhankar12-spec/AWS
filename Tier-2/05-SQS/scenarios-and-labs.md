# Amazon SQS — Production Scenarios and Hands-on Labs

> Run only in an authorized sandbox. Set a budget alert first. Use placeholders, least-privilege roles and a dedicated test Region. Record resource IDs and clean up billable resources at the end.

## Scenario 1 — Visibility timeout too short causes concurrent duplicate processing; too long delays retries; poison messages cycle; consumer deletes before side effect commits; FIFO message group blocks later messages; queue age grows due to downstream bottleneck.

**Triage:** Establish impact and start time. Identify the affected resource, principal, request ID and recent changes. Inspect service events, CloudTrail, CloudWatch metrics/logs and application telemetry. Reproduce with a safe test request. Change one variable at a time and preserve evidence.

**Expected engineering response:** Monitor ApproximateNumberOfMessagesVisible, NotVisible, Delayed and ApproximateAgeOfOldestMessage. Set visibility timeout above realistic processing time and extend it for long jobs where needed. Set retention and DLQ maxReceiveCount deliberately. Consumers need bounded concurrency, backoff and idempotency.

## Lab 1 — Baseline deployment and validation

1. Read the official service guide: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html
2. Create or identify a disposable resource using the smallest suitable configuration.
3. Apply a dedicated IAM role/policy with only required actions; avoid administrator access.
4. Configure encryption, logging and network access deliberately.
5. Execute a happy-path request and capture the relevant CLI/API response.
6. Execute one negative test (forbidden principal, invalid input or unavailable dependency) and verify expected failure.
7. Record configuration, metrics and audit evidence.

## Lab 2 — Failure injection in a sandbox

1. Create a known-good baseline and save its configuration.
2. Introduce one reversible fault based on the scenario above.
3. Predict the user-visible symptom and the service metric/log that should change.
4. Diagnose from evidence rather than guessing.
5. Restore the original configuration and verify recovery.
6. Write a short incident timeline and preventive action.

Do not inject faults into shared or production resources.

## Lab 3 — Infrastructure as Code

1. Model the resource and dependencies in Terraform using variables and outputs.
2. Keep secrets out of source, plans and state wherever possible; use secure state storage and access controls.
3. Run `terraform fmt -check`, `terraform validate` and inspect `terraform plan`.
4. Apply only after reviewing replacements, public exposure, IAM scope and estimated cost.
5. Re-run plan to confirm drift is absent.
6. Destroy disposable resources and verify no dependent billable resources remain.

## Lab 4 — Operational runbook

Create a runbook with: symptoms, severity, owner, dashboards, exact diagnostic commands, rollback/mitigation, recovery validation, escalation path and cleanup. Include an explicit statement of what the service does not guarantee.

## Completion criteria

- You can draw the request/data flow and identify trust boundaries.
- You can explain the service's failure and retry semantics.
- You can identify the key metrics and audit trail.
- You can estimate major cost drivers.
- You can restore the baseline and prove cleanup.
