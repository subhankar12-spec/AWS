# AWS Systems Manager — Fleet Operations and Secure Access Handbook

> Standalone guide to managed-node operations, Session Manager, patching, automation and hybrid fleet management.



---

# Consolidated source 1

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


---

# Consolidated source 2

# AWS Systems Manager — Interview Questions and Answers

1. **What is Systems Manager?** AWS fleet operations service for managed nodes, remote access, commands, patching, inventory and automation.
2. **What makes a node managed?** Supported SSM Agent, identity/permissions and network connectivity/registration.
3. **How does SSM Agent authenticate?** EC2 instance profile or hybrid activation identity using temporary/registered credentials.
4. **What is Session Manager?** Interactive access without opening inbound SSH/RDP, with configurable logging and controls.
5. **Does Session Manager eliminate host security?** No; OS hardening, identity and application controls remain necessary.
6. **What is Run Command?** Executes SSM documents on selected managed nodes with concurrency/error controls.
7. **Why should commands be idempotent?** Retries/partial execution can repeat actions; idempotency prevents harmful duplicate effects.
8. **What is State Manager?** Maintains desired configuration through scheduled associations.
9. **What is Patch Manager?** Orchestrates OS patching using baselines, maintenance windows and documents.
10. **What is a patch baseline?** Rules defining approved patches and approval behavior for supported OS.
11. **What is a maintenance window?** Scheduled time window for controlled operational tasks.
12. **What is Inventory?** Collects metadata about software/configuration on managed nodes.
13. **What is compliance?** Reporting on patch and association compliance state.
14. **What is SSM Automation?** Multi-step workflows for operational tasks and resource automation.
15. **How to safely patch production?** Canary rings, approval delay, maintenance window, concurrency, reboot plan, pre/post checks and rollback.
16. **Why is node offline?** Agent, role, endpoint/DNS/network, clock, registration or Region issue.
17. **Why does Session Manager fail?** Missing StartSession permission, managed-node status, document restriction, endpoint or log/KMS issue.
18. **How to avoid bastion hosts?** Session Manager with private connectivity and controlled IAM/session logging.
19. **What is Parameter Store?** Hierarchical parameter/configuration store, with SecureString encrypted by KMS.
20. **Parameter Store versus Secrets Manager?** Parameter Store is configuration/parameter service; Secrets Manager offers richer secret lifecycle and rotation capabilities.
21. **What is SecureString?** Parameter Store value encrypted with KMS; access requires IAM and key authorization.
22. **Why can GetParameter fail with decryption?** Missing ssm:GetParameter or kms:Decrypt/key policy/conditions.
23. **How do private nodes reach SSM?** NAT or interface endpoints for required SSM services, plus DNS/SG/policy and dependencies.
24. **Why can SSM node be online but Run Command fail?** Document permissions, target selection, agent execution, OS command or concurrency issues.
25. **How do you restrict sessions?** IAM conditions, approved documents, tag targeting, logging and port-forwarding controls.
26. **What are hybrid managed nodes?** On-premises/other-cloud machines registered using SSM hybrid activation.
27. **How to scale Run Command safely?** Canary, max concurrency, max errors, output capture and rollback.
28. **How to avoid configuration drift?** State Manager or a single authoritative config tool with clear ownership.
29. **How to audit SSM?** CloudTrail API events plus configured session content logs and command output.
30. **Design fleet management.** Managed identities, agent lifecycle, endpoints, session governance, patch rings, inventory, automation, audit and compliance.


---

# Consolidated source 3

# Systems Manager — Production Scenarios and Hands-on Labs

## Scenarios
1. **EC2 is running but SSM offline:** Check agent service/version, instance role, endpoint DNS/routes, Region and time.
2. **Session starts but audit log missing:** Check session preferences, destination permissions, KMS and logging configuration; do not assume all sessions are automatically recorded.
3. **Run Command failed on subset:** Compare OS, agent, document permissions, target tags, concurrency, output and network.
4. **Patch job reboots unexpectedly:** Review baseline, reboot option, maintenance window and application HA/drain procedure.
5. **Parameter Store SecureString denied:** Verify parameter path/ARN, ssm:GetParameter, kms:Decrypt, key policy and caller.
6. **State Manager causes configuration conflict:** Identify competing agents/associations and establish one source of truth per setting.
7. **Automation impacts too many nodes:** Add target constraints, approval, concurrency/error threshold and canary stage.
8. **Private subnet node cannot register:** Check required SSM interface endpoints, private DNS, endpoint SG and IAM.

## Labs
Most SSM features have free/paid boundaries depending on capability and node type; verify current pricing. Use a disposable EC2 or local design exercise. EC2 itself incurs charges.

### Lab A — Inspect managed nodes
```bash
aws ssm describe-instance-information
aws ssm describe-instance-associations-status --instance-id "$INSTANCE_ID"
aws ssm list-command-invocations --details
```

### Lab B — Session Manager design
Draw operator → IAM role → SSM service → agent → private EC2. Add session logging to protected destination, KMS, approved documents and audit.

### Lab C — Patch rings
Define dev/canary/prod rings, patch baseline approval delay, maintenance windows, concurrency, reboot policy and compliance exception expiry.

### Lab D — Parameter access
Create a least-privilege policy for one parameter path and explain KMS decrypt requirements for SecureString. Do not put actual secrets in lab notes.

Completion: explain agent identity/network, secure sessions, patch governance and parameter encryption.



---

# Deep engineering extension

## Systems Manager operating model

Systems Manager is a control plane for managing supported AWS and hybrid nodes. A managed node must be registered and able to communicate with required Systems Manager endpoints. Agent health, instance role permissions, network path, DNS and account/Region configuration all matter.

Separate operator permissions (who may start a session or run a command) from instance permissions (what the managed node can do). The instance profile should provide only the required Systems Manager and workload permissions.

## Session Manager security architecture

Session Manager can provide interactive access without opening inbound SSH/RDP ports. It can integrate with IAM authorization, session preferences, logging to CloudWatch Logs or S3 and KMS encryption depending on configuration.

Production design:
- Restrict who can start sessions and which instances they can target.
- Control port-forwarding and SSH tunneling features separately.
- Require logging for privileged sessions where policy requires it.
- Protect log destinations and KMS keys.
- Use tags/resource conditions to scope access.
- Ensure operators cannot silently disable session logging or alter the instance role.
- Keep an emergency access path documented and tested.

A Session Manager session is not automatically auditable at command level unless the chosen session type and logging configuration support it. Validate limitations for shell, port-forwarding and SSH sessions.

## Run Command and State Manager

Run Command executes commands across selected managed nodes. State Manager maintains desired associations such as configuration or agent state. Use document versioning, target tags, concurrency/error thresholds, output destinations and approval controls deliberately.

Never run a broad destructive command against `InstanceIds: "*"` or an unreviewed tag selector. Start with a canary target, inspect output, then expand gradually.

## Patch Manager design

Patch baselines define approval behavior for supported operating systems and package types. Maintenance windows define when tasks run; patch groups/tags associate nodes with baselines. Consider reboot behavior, application maintenance windows, dependency ordering, rollback and exception handling.

Patch compliance is not the same as application health. Capture pre/post checks and test patching on a representative fleet before production rollout.

## Automation and change control

Automation documents can orchestrate multi-step operational workflows. Use parameter validation, least-privilege execution roles, approval gates for high-impact steps, idempotency and failure/rollback branches. Keep document versions controlled and audit who changed automation definitions.

## Hybrid activation and managed-node troubleshooting

For on-premises/hybrid nodes, activation registration and credential lifecycle differ from EC2 instance-profile registration. Protect activation codes and registration credentials. Verify supported OS/agent version, endpoint reachability and proxy configuration.

Troubleshooting sequence:
1. Confirm account and Region.
2. Check SSM Agent status and version.
3. Confirm managed-node registration/online status.
4. Verify instance profile or hybrid activation role.
5. Check required endpoint DNS and TCP connectivity, including interface endpoints if private.
6. Inspect agent logs and OS service manager.
7. Confirm operator IAM permissions and target resource conditions.
8. Check KMS/log destination permissions for session logging.
9. Inspect maintenance-window/association execution history.
10. Test against one canary before fleet-wide remediation.

## Terraform engineering notes

Manage IAM instance profiles, endpoint resources/security groups, session preferences, document definitions, associations, maintenance windows and log destinations declaratively. Keep document content versioned and validate schemas. Endpoint deployment may create per-AZ ENIs and costs; plan subnet IP capacity and endpoint security groups.

## Production readiness checklist

- [ ] Managed-node agent health and inventory are monitored.
- [ ] Instance role is least-privilege and separated from operator permissions.
- [ ] Session Manager is the preferred access path where supported.
- [ ] Session logging, encryption and retention meet policy.
- [ ] Port forwarding and SSH tunneling are explicitly governed.
- [ ] Run Command uses controlled targets, concurrency and error thresholds.
- [ ] Patch baselines, windows, reboot and exception processes are documented.
- [ ] Automation documents are versioned, reviewed and least-privilege.
- [ ] Hybrid activation credentials are protected and rotated.
- [ ] Endpoint, DNS, proxy and network requirements are tested.
- [ ] Canary and rollback procedures exist for fleet-wide operations.

## Official references

- [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html)
- [Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html)
- [Systems Manager VPC endpoints](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)

