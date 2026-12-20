# Amazon RDS — Interview Questions and Answers

1. What does RDS manage? — Provisioning and supported database operations; customers still own schema, queries, access and recovery validation.
2. Multi-AZ vs read replica? — Multi-AZ is availability/failover; read replicas primarily scale reads and support some DR designs.
3. Does Multi-AZ eliminate downtime? — No; failover takes time and applications must reconnect and retry safely.
4. What is point-in-time recovery? — Restore a new DB instance to a selected time within the backup retention window.
5. Are automated backups the same as snapshots? — Automated backups support retention/PITR; manual snapshots persist until deleted.
6. Why use DB subnet groups? — They define subnets/AZ placement for database network interfaces.
7. Should RDS be public? — Usually no; use private subnets and narrowly scoped application security groups.
8. How should apps authenticate? — Prefer managed secret lifecycle or IAM DB authentication where supported and suitable.
9. What happens to endpoint after failover? — DNS endpoint typically resolves to the new primary; clients must handle DNS and connection refresh.
10. What causes too many connections? — Pool sizing, leaked connections, autoscaling bursts or app concurrency exceeding DB limits.
11. How investigate slow queries? — Use engine metrics, query plans, slow logs and Performance Insights/Database Insights where available.
12. What is storage autoscaling? — Managed increase of allocated storage when configured thresholds are reached, within service limits.
13. Why monitor replica lag? — It affects freshness and read-after-write assumptions.
14. Can read replicas be backups? — No; logical errors and deletes may replicate, so retain independent backups.
15. What is parameter group? — Engine configuration settings applied at DB instance/cluster level depending on engine.
16. What is option group? — Engine-specific feature configuration for supported RDS engines.
17. How protect data at rest? — Enable KMS-backed storage encryption; encryption choice is generally made at creation and migration may be required to change it.
18. How protect in transit? — Require TLS and validate certificates/client configuration.
19. What is a DB proxy used for? — Connection pooling and improved connection management for supported workloads.
20. Why use RDS Proxy with Lambda? — It can reduce connection storms from bursty concurrency, with engine/feature constraints.
21. What is a maintenance window? — A preferred period for certain maintenance activities, not a guarantee of zero impact.
22. What is blue/green deployment for RDS? — A controlled environment transition for supported engines/versions with replication and switchover.
23. How recover from accidental drop? — Restore from snapshot/PITR where available and validate application dependencies.
24. What drives RDS cost? — Compute, storage, IOPS, Multi-AZ, replicas, backups and data transfer.
25. How plan RTO/RPO? — Select backup, Multi-AZ, replica and DR strategy then regularly test recovery time and data loss.

## Senior-level discussion

Explain the request flow, identity, network path, encryption, availability model, quotas, failure semantics, observability and cost. Defend at least one alternative design and describe how you would validate it in a sandbox.
