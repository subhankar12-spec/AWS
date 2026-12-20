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