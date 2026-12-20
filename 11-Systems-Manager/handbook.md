# AWS Systems Manager — Production Engineering Handbook

## 1. Purpose and architecture

AWS Systems Manager (SSM) provides centralized operations for EC2 and supported hybrid managed nodes. It enables remote administration, command execution, patching, inventory, automation and parameter management without requiring broad inbound management ports.

The SSM Agent runs on managed nodes and communicates with Systems Manager endpoints using the node's IAM role/activation identity and network path. Agent version, OS support, DNS, endpoint reachability and IAM permissions all matter.

## 2. Managed nodes and identity

An EC2 instance commonly uses an instance profile with required Systems Manager permissions. Hybrid machines use managed-instance activation/registration workflows. Use least-privilege policies and understand which SSM features require additional permissions.

SSM managed node status is not proof that every feature works. Session Manager, Run Command, inventory and patching have distinct permissions and dependencies.

## 3. Session Manager

Session Manager provides interactive shell access without opening inbound SSH/RDP ports or managing bastion hosts. It supports session logging to S3/CloudWatch Logs when configured. Logging behavior and encryption depend on session/document configuration and platform support.

Production controls:
- Restrict who can start sessions and which documents/targets they can use.
- Require approved session preferences and logging.
- Protect log destinations and KMS keys.
- Use tags/resource conditions for target selection.
- Audit StartSession/TerminateSession events.
- Limit port forwarding and SSH-over-SSM features where policy requires.

Session Manager does not remove the need for host hardening or application-level access controls.

## 4. Run Command

Run Command executes documents on managed nodes at scale. Use approved documents, parameters, concurrency and error thresholds. Avoid unreviewed shell scripts run across all production hosts.

Use idempotent commands and staged targeting: canary, small ring, broader fleet. Record output and failures. Commands may be retried or execute on multiple targets; scripts should tolerate repetition.

## 5. State Manager

State Manager maintains desired node configuration through associations. It can enforce configuration drift correction and scheduled execution. Define association targets, schedule, compliance and failure behavior. Avoid conflicting associations or configuration management systems fighting over the same files/packages.

## 6. Patch Manager

Patch Manager helps orchestrate patching using patch baselines, maintenance windows and SSM documents. A production patch strategy includes:
- OS/application support matrix.
- Patch baseline and approval delay.
- Maintenance windows and concurrency.
- Reboot behavior.
- Pre/post checks.
- Canary rings and rollback/recovery.
- Compliance reporting and exception expiry.

Patching is not simply applying all available updates immediately. Kernel, database and application compatibility must be tested.

## 7. Inventory and compliance

Inventory collects software and configuration metadata from managed nodes. Compliance summarizes patch and association status. Use these for fleet hygiene and audit, while protecting collected metadata as sensitive operational data.

## 8. Automation and maintenance windows

SSM Automation runs multi-step operational workflows. Maintenance Windows schedule tasks against target fleets. Use change approvals, least privilege, rate controls, timeouts and rollback steps. Prefer prebuilt AWS documents where appropriate but review their permissions and side effects.

Automation should be idempotent, observable and safe under partial failure. Do not build an automation that assumes all target nodes succeed.

## 9. Parameter Store and secrets

Parameter Store stores configuration parameters and supports SecureString encryption using KMS. It is useful for configuration and some secret workflows, but Secrets Manager is often a better fit for secret lifecycle/rotation features. Scope GetParameter/GetParametersByPath and KMS decrypt carefully; path hierarchy permissions can expose descendants.

Do not place secrets in plaintext parameters, user data, logs or shell command history. Protect KMS key policies and audit reads where required.

## 10. Network architecture

Managed nodes need outbound connectivity to required SSM service endpoints. In private subnets, use interface VPC endpoints for relevant Systems Manager services, with DNS, endpoint SG and endpoint policy configured. Some workflows need additional endpoints such as S3, KMS, CloudWatch Logs or other service dependencies.

A managed node can show offline if agent is stopped, role is missing, DNS fails or endpoints/routes are unavailable. Separate network failures from authorization failures.

## 11. Troubleshooting

- Node not managed: agent status/version, instance profile, endpoint DNS/routes, clock, registration and Region.
- Session fails: StartSession permission, target managed status, session document, endpoint access and logging/KMS config.
- Run Command fails: document permissions, target selection, agent, concurrency, command output and OS shell behavior.
- Patch compliance missing: baseline, maintenance window, agent, repository access and reboot state.
- Parameter access denied: caller identity, parameter ARN/path, IAM, KMS key policy and decryption context.
- Automation stuck: execution step, service role, rate limit, approval or dependency timeout.

## 12. Governance and cost

Use tags and resource groups for targeting. Separate operator, patch admin, automation and parameter access roles. CloudTrail audits SSM API activity; session content logging requires explicit configuration. Costs may apply to advanced parameters, automation, patch/managed features, log storage and data transfer; check current pricing and feature tiers.

## 13. Production checklist

- Agent lifecycle managed and monitored.
- Node role least privilege.
- Private endpoint/DNS path tested.
- Session access controlled and logged.
- Run Command staged with concurrency/error limits.
- State Manager associations have clear ownership.
- Patch baseline/window and reboot strategy documented.
- Inventory/compliance reporting enabled.
- Parameter Store paths and KMS access scoped.
- Automation idempotent with approvals/rollback.
- CloudTrail and log retention configured.

## Official references
- [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager.html)
- [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)