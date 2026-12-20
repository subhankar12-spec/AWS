# AWS Config — Interview Questions and Answers

1. What is AWS Config? — Resource inventory, configuration history and compliance evaluation.
2. What is a configuration item? — Point-in-time representation of resource configuration.
3. What is a recorder? — Captures supported resource configuration changes.
4. What is a delivery channel? — Configures destinations such as S3 and SNS.
5. Managed vs custom rule? — AWS-provided logic vs customer-authored evaluation.
6. What is a conformance pack? — Collection of Config rules and remediation actions.
7. What is an aggregator? — Central view across accounts and Regions.
8. Does Config prevent changes? — No, it detects/evaluates; preventive guardrails are separate.
9. What does NON_COMPLIANT mean? — Evaluation found resource does not satisfy a rule.
10. What is NOT_APPLICABLE? — Rule does not apply to resource/context.
11. Why missing inventory? — Recorder scope, unsupported type, Region coverage or permissions.
12. How secure delivery bucket? — Restrictive policy, encryption, retention and controlled access.
13. What is remediation? — Action triggered for noncompliance; must be safe/idempotent.
14. Why avoid blind remediation? — It can cause outages, loops or destructive changes.
15. How monitor recorder? — Check recorder state, delivery and evaluation errors.
16. What is organization Config? — Central setup/aggregation across member accounts with authorization.
17. What is custom rule Lambda? — Function evaluating resource configuration against custom logic.
18. How test custom rules? — Unit tests, sample configuration items and sandbox deployment.
19. Config vs CloudTrail? — Config tracks resource state/history; CloudTrail records API activity.
20. Config vs Security Hub? — Config evaluates configuration rules; Security Hub aggregates findings/controls.
21. What drives cost? — Configuration items, evaluations and optional features.
22. How handle drift? — Detect via rules/history, notify owners and remediate through controlled workflow.
23. What are resource relationships? — Recorded relationships among supported resources for inventory context.
24. Why delayed evaluation? — Delivery and rule evaluation are asynchronous.
25. How prove compliance? — Coverage, results, exceptions, evidence retention and validation.

## Senior-level discussion

Draw the request/data flow, identify trust boundaries, explain failure and retry semantics, name metrics that prove health, estimate cost and defend an alternative design. Describe safe sandbox validation.
