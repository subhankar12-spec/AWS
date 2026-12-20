# AWS CodeBuild — Interview Questions and Answers

1. What is CodeBuild? — Managed build/test execution.
2. What is buildspec? — YAML defining phases, commands, artifacts and reports.
3. What are common phases? — install, pre_build, build and post_build.
4. What is the service role? — Role CodeBuild assumes for resources and dependencies.
5. Why separate human and build roles? — Runtime permissions should be independently constrained.
6. What is privileged mode? — Enables Docker daemon use in supported environments; do not enable by default.
7. What is an artifact? — Build output passed to later stages.
8. What is cache? — Reusable data that speeds builds but must not affect correctness.
9. What are batch builds? — Coordinated multiple related build executions.
10. How handle secrets? — Inject from Secrets Manager/Parameter Store; never print values.
11. Why pin build image? — Reproducible controlled toolchain.
12. How debug timeout? — Inspect slow phases, dependency waits and compute sizing.
13. How debug artifact missing? — Check buildspec paths and artifact declarations.
14. What are reports? — Test/coverage outputs surfaced by CodeBuild.
15. Can it build Docker images? — Yes, with supported environment and permissions.
16. How push to ECR? — Build role authenticates and pushes only to approved repository.
17. What is source version? — Exact revision/ref used by a build.
18. How protect PR builds? — Treat source as untrusted and isolate secrets/permissions.
19. What drives cost? — Build minutes and compute plus supporting storage/logs.
20. How improve reproducibility? — Pin dependencies and use deterministic build inputs.

## Senior-level discussion

Draw the request flow, identify trust boundaries, explain failure and retry semantics, name the metrics that prove health, estimate cost and defend one alternative design. Describe how you would validate it safely in a sandbox.
