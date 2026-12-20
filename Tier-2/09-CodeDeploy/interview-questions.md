# AWS CodeDeploy — Interview Questions and Answers

1. What is CodeDeploy? — Deployment coordination for supported targets.
2. What is AppSpec? — Deployment specification for files, hooks and target configuration.
3. What is lifecycle hook? — Script/action invoked at a deployment phase.
4. What is deployment group? — Defines targets, service role and deployment settings.
5. What is blue/green? — Deploy parallel environment then shift traffic after validation.
6. What is canary? — Shift small traffic percentage before expanding.
7. What is linear deployment? — Gradual traffic shift in increments.
8. Why use load-balancer health checks? — Validate targets and control traffic movement.
9. What is CodeDeploy agent? — Agent coordinating EC2/on-premises deployments.
10. What if agent is offline? — Inspect service, network, logs and instance permissions.
11. Why idempotent hooks? — Retries should not corrupt state or repeat unsafe actions.
12. What is rollback? — Return to prior revision/traffic state where supported.
13. What is minimum healthy hosts? — Availability threshold during instance deployments.
14. How deploy Lambda? — Use alias and supported traffic-shifting integration.
15. How deploy ECS? — Use ECS integration with listener/target groups.
16. What is in-place deployment? — Update existing instances rather than parallel replacement.
17. Why backward-compatible DB migrations? — App rollback cannot safely undo all schema changes.
18. How debug failed hook? — Review lifecycle event, script exit, logs and timeout.
19. How validate release? — Smoke tests, target health and SLO signals.
20. When choose blue/green? — When rapid rollback and parallel environments justify cost/complexity.

## Senior-level discussion

Draw the request flow, identify trust boundaries, explain failure and retry semantics, name the metrics that prove health, estimate cost and defend one alternative design. Describe how you would validate it safely in a sandbox.
