# AWS Backup — Interview Questions and Answers

1. What is AWS Backup? — Centralized backup policy, job, vault and restore management.
2. What is a backup plan? — Schedule/rules defining frequency, retention and lifecycle.
3. What is a backup selection? — Resources included by ARN, tags or supported criteria.
4. What is a recovery point? — Stored backup state representing a recoverable resource version.
5. What is a vault? — Container for recovery points with access/encryption controls.
6. Why cross-account copies? — Isolate backups from workload account compromise.
7. Why cross-Region copies? — Support regional DR.
8. What is Vault Lock? — WORM-style retention control in supported modes.
9. Why caution with compliance mode? — Locked retention can become irreversible.
10. What is continuous backup? — Supported point-in-time recovery mode.
11. Backup vs snapshot? — AWS Backup orchestrates policies across supported services; snapshots are service-specific.
12. What is restore testing? — Validate recoverability and measure RTO.
13. Does backup guarantee application consistency? — No, consistency depends on resource/application integration.
14. What is RPO? — Maximum acceptable data loss measured in time.
15. What is RTO? — Maximum acceptable time to restore service.
16. How monitor jobs? — Job status, failure reasons, point age and copy status.
17. What causes copy failure? — Vault policy, IAM, KMS, Region support or organization setup.
18. How protect KMS dependency? — Ensure keys remain enabled and authorized in restore account/Region.
19. What is lifecycle? — Transition/expiry rules where supported.
20. Why tag governance matters? — Missing tags can exclude resources from backup selection.
21. What is restore role? — IAM role used to perform restore operations.
22. Why separate backup account? — Reduces risk that workload credentials delete workloads and backups.
23. What drives cost? — Backup storage, copies, lifecycle, restores and feature charges.
24. How test RTO? — Timed restore including identity, network, secrets and app validation.
25. Backup vs replication? — Backup preserves recovery points; replication can propagate corruption/deletion.

## Senior-level discussion

Draw the request/data flow, identify trust boundaries, explain failure and retry semantics, name metrics that prove health, estimate cost and defend an alternative design. Describe safe sandbox validation.
