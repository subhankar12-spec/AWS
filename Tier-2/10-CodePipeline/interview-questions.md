# AWS CodePipeline — Interview Questions and Answers

1. What is CodePipeline? — Managed release workflow orchestrator.
2. What is a stage? — Logical phase containing actions.
3. What is an action? — Provider integration performing source/build/test/deploy work.
4. What is an artifact? — Named output passed between actions.
5. What is execution mode? — Controls concurrent pipeline execution behavior.
6. What is manual approval? — Human gate before a stage continues.
7. How deploy cross-account? — Action role assumes target role with artifact/KMS access.
8. What is pipeline service role? — Role used to orchestrate actions and access artifacts.
9. Why separate action roles? — Least privilege for each integration/environment.
10. What is source connection? — Managed connection to supported source provider.
11. How secure artifact store? — Private bucket, encryption and scoped access.
12. What causes action failure? — Provider config, role permission, artifact or downstream issue.
13. How debug pipeline? — Inspect execution, action logs, artifacts and CloudTrail.
14. Why immutable artifacts? — Ensure tested bytes are promoted to production.
15. How implement approval? — Documented approver and evidence gate.
16. How deploy across Regions? — Configure supported cross-Region actions and artifact stores/keys.
17. How roll back? — Redeploy known-good artifact with application/data rollback design.
18. Does green pipeline prove app health? — No; post-deploy SLO/synthetic checks are needed.
19. How protect triggers? — Restrict source branch/events and isolate untrusted PRs.
20. What drives cost? — Pipeline type/action usage plus build, storage and target resources.

## Senior-level discussion

Draw the request flow, identify trust boundaries, explain failure and retry semantics, name the metrics that prove health, estimate cost and defend one alternative design. Describe how you would validate it safely in a sandbox.
