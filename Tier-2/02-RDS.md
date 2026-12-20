# Amazon RDS — Complete DevOps Engineering Guide

> **Outcome:** Understand managed relational database architecture, choose engines and deployment modes, design HA/DR and security, operate backups and upgrades, deploy a secure database from the Console and Terraform, and troubleshoot common production incidents.

## 1. What RDS manages—and what it does not

Amazon RDS is a managed relational database service for engines including PostgreSQL, MySQL, MariaDB, Oracle and SQL Server, plus Amazon Aurora as a separate RDS database engine family. AWS manages much of the infrastructure lifecycle: provisioning, underlying host maintenance, automated backups, patching options, monitoring integration and managed failover capabilities.

You still own:
- Schema design, indexes, query plans and SQL correctness.
- Database users, grants and application credentials.
- Connection pooling, retry behavior and transaction design.
- Capacity planning, storage growth and workload testing.
- Backup retention choices and restore validation.
- Parameter/option groups, maintenance windows and upgrade compatibility.
- Network exposure, encryption keys and access governance.

Managed database does not mean no DBA or operational responsibility.

## 2. RDS architecture

A DB instance is provisioned in a VPC subnet group. The subnet group spans at least two Availability Zones for Multi-AZ deployments. The DB instance has network interfaces and security-group controls; clients connect using the endpoint and port, not a fixed IP.

Important objects:
- **DB instance:** compute, engine, storage and configuration.
- **DB subnet group:** subnets where RDS can place interfaces.
- **Security group:** network-level inbound/outbound rules.
- **Parameter group:** engine configuration parameters.
- **Option group:** additional engine features for engines that use it.
- **Automated backup:** point-in-time recovery data retained for configured days.
- **Manual snapshot:** user-created recovery point retained until deleted.
- **Read replica:** asynchronous replication for read scaling or DR patterns where supported.
- **Multi-AZ:** high availability using synchronous or service-managed standby architecture depending on deployment type; it is not a read-scaling feature.
- **RDS Proxy:** managed connection pooling/proxy for supported engines and use cases.

### Multi-AZ deployment types

Traditional Multi-AZ DB instance deployment maintains a standby in another AZ for failover. The standby is not a normal read endpoint. Multi-AZ DB cluster deployments use a different architecture with a writer and readable instances across AZs; verify engine and feature support before selecting.

**Interview trap:** Multi-AZ is primarily availability. Read replicas are primarily read scaling and can support DR. They are not interchangeable.

## 3. Networking and connection path

1. Application resolves the RDS endpoint using DNS.
2. Traffic traverses the VPC routing path.
3. RDS security group evaluates inbound database port from the application security group or approved CIDR.
4. Database authentication and engine authorization occur after the TCP connection is established.
5. TLS protects the database connection when configured and validated by the client.

Production rules:
- Keep databases private unless there is a documented, approved reason otherwise.
- Place application and database in deliberate subnets; use DB subnet groups spanning AZs.
- Permit database port from the application security group, not `0.0.0.0/0`.
- Use VPC DNS and endpoint hostnames; do not hard-code instance IP addresses.
- Confirm route tables, NACLs, DNS, SG, client TLS and DB authentication separately.
- For on-premises access, design VPN/Direct Connect routing, DNS resolution and narrow security-group rules.

## 4. Storage, performance and scaling

Storage types and capabilities depend on engine, Region and instance class. Know the differences between general-purpose SSD and provisioned IOPS storage, storage throughput, baseline/burst behavior where applicable, and maximum storage limits.

Performance dimensions:
- CPU and memory pressure.
- Read/write IOPS, throughput and latency.
- Free storage and storage growth.
- Connection count and connection churn.
- Lock waits, long-running transactions and deadlocks.
- Slow queries, missing indexes and poor execution plans.
- Replication lag for replicas.
- Buffer/cache hit behavior.

Storage autoscaling can grow allocated storage when thresholds are met, but it is not a substitute for capacity forecasting. You generally cannot rely on shrinking allocated storage in place; design migration/restore strategies for major downsizing.

Vertical scaling changes instance class and may cause interruption/failover. Read replicas scale read workloads only when the application can route read-only traffic safely. Caching can reduce database load but introduces invalidation and consistency trade-offs.

## 5. Backups, PITR and recovery

Automated backups support point-in-time recovery within the retention window. Manual snapshots persist until explicitly deleted. Snapshot copies can support cross-Region or cross-account recovery subject to service and KMS constraints.

Understand:
- Backup retention window and backup window.
- Transaction-log capture and restore-to-time semantics.
- Snapshot creation/copy duration and storage costs.
- KMS key availability in the restore destination.
- Restore creates a new DB instance; it is not generally an in-place rewind.
- Restored instance requires endpoint cutover, SG/subnet/parameter validation and application testing.
- Backup success is not proof of recoverability.

**RPO** is acceptable data loss measured in time. **RTO** is acceptable time to restore service. Define both with business owners and conduct timed restore drills.

## 6. Security

### Network
Private subnets, SG source references, narrow routing, no public access by default, and explicit hybrid access paths.

### Identity and database authorization
IAM controls AWS API operations; engine users and grants control SQL operations. Some engines support IAM database authentication, but it does not eliminate database authorization. Separate human admin, application runtime and automation identities.

### Encryption
Enable encryption at rest using KMS when creating the database. Review key policy, grants, rotation and cross-account restore requirements. In-transit TLS must be configured and verified by clients. Encryption at rest does not replace SQL permissions or network controls.

### Secrets
Store credentials in Secrets Manager or another approved secret store. Use rotation only when the application and database integration support it. Applications must refresh credentials safely; hard-coded passwords and long-lived static credentials create operational risk.

### Auditing
Use engine audit/log exports and CloudTrail for RDS control-plane API activity. CloudTrail does not record every SQL statement. Protect log destinations and define retention.

## 7. Console lab: private PostgreSQL with Multi-AZ

**Cost warning:** RDS instances, Multi-AZ standby, storage, backups and data transfer can incur meaningful charges. Use a small supported class, short lab duration and budget alert. Confirm current Free Tier eligibility; do not assume Multi-AZ is free.

Prerequisites: a VPC with at least two private subnets in different AZs, application security group, and permission to create RDS resources.

1. Open **RDS → Subnet groups → Create DB subnet group**.
2. Select the VPC and at least two private subnets in distinct AZs.
3. Open **RDS → Databases → Create database**.
4. Select Standard create, PostgreSQL, and a supported development template for a disposable lab.
5. Choose a small instance class and storage type. Set storage autoscaling only with a sensible maximum.
6. Set DB identifier and master credentials. Prefer managed credentials in Secrets Manager where supported.
7. Under Connectivity, choose the VPC, DB subnet group, private access (Public access: No), and a dedicated DB security group.
8. In the security group, allow PostgreSQL TCP 5432 only from the application security group.
9. Enable encryption at rest, backups, deletion protection where appropriate, and log exports relevant to the lab.
10. Choose Multi-AZ only if testing the feature and budget allows. Understand that the selected deployment option changes cost.
11. Create the database and wait for Available.
12. Connect from an authorized client in the VPC. Validate DNS, TCP 5432, TLS certificate verification, authentication and a test query.
13. Test a controlled failover only in a disposable environment and observe endpoint reconnection behavior.
14. Delete the DB instance and choose whether to retain a final snapshot. Delete test subnet group/security group only after confirming nothing else uses them.

## 8. Terraform lab: private PostgreSQL DB instance

This example uses an existing VPC and two private subnets. It creates a subnet group, SG, and encrypted PostgreSQL DB. For a production deployment, store state remotely and protect it; manage credentials through Secrets Manager rather than committing passwords.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

variable "aws_region" { type = string }
variable "vpc_id" { type = string }
variable "private_subnet_ids" {
  type = list(string)
  validation {
    condition     = length(var.private_subnet_ids) >= 2
    error_message = "Provide at least two private subnet IDs across AZs."
  }
}
variable "app_security_group_id" { type = string }
variable "db_name" { type = string }
variable "db_username" { type = string }
variable "db_password" {
  type      = string
  sensitive = true
}

resource "aws_db_subnet_group" "app" {
  name       = "${var.db_name}-subnets"
  subnet_ids = var.private_subnet_ids
  tags = { Name = "${var.db_name}-subnets" }
}

resource "aws_security_group" "db" {
  name        = "${var.db_name}-db"
  description = "PostgreSQL from application tier only"
  vpc_id      = var.vpc_id

  ingress {
    description     = "PostgreSQL from application security group"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "${var.db_name}-db" }
}

resource "aws_db_instance" "postgres" {
  identifier                 = var.db_name
  engine                     = "postgres"
  engine_version             = "16"
  instance_class             = "db.t4g.micro"
  allocated_storage          = 20
  max_allocated_storage      = 50
  storage_type               = "gp3"
  storage_encrypted          = true
  db_name                    = "appdb"
  username                   = var.db_username
  password                   = var.db_password
  port                       = 5432
  db_subnet_group_name       = aws_db_subnet_group.app.name
  vpc_security_group_ids     = [aws_security_group.db.id]
  publicly_accessible        = false
  multi_az                   = false
  backup_retention_period    = 7
  auto_minor_version_upgrade = true
  deletion_protection        = false
  skip_final_snapshot        = true
  apply_immediately          = false

  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}

output "db_endpoint" {
  value = aws_db_instance.postgres.address
}
output "db_port" {
  value = aws_db_instance.postgres.port
}
```

**Important:** instance class and engine version availability vary by Region and date. Validate before applying. The inline password is shown only to demonstrate the provider argument; it can still enter Terraform state even if marked sensitive. For production, use a supported managed master password/Secrets Manager pattern or a carefully controlled secret workflow, and encrypt/protect remote state.

Run:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
terraform output
# Connect from an authorized host using psql and TLS verification.
terraform destroy
```

## 9. Operational CLI and SQL checks

```bash
aws rds describe-db-instances --db-instance-identifier DB_ID
aws rds describe-events --source-type db-instance --source-identifier DB_ID
aws rds describe-db-snapshots --db-instance-identifier DB_ID
aws rds failover-db-cluster --db-cluster-identifier CLUSTER_ID # cluster deployment only
```

PostgreSQL examples:

```sql
SELECT version();
SELECT now();
SELECT count(*) FROM pg_stat_activity;
SELECT pid, state, wait_event_type, wait_event, query
FROM pg_stat_activity
ORDER BY query_start NULLS LAST;
SELECT * FROM pg_stat_database;
```

Never run disruptive SQL or failover commands against production merely to learn. Validate engine-specific commands and permissions first.

## 10. Monitoring and incident response

Key CloudWatch metrics include CPUUtilization, FreeableMemory, FreeStorageSpace, DatabaseConnections, Read/Write IOPS, latency, throughput and engine-specific metrics. Enhanced Monitoring provides OS-level visibility. Performance Insights/Database Insights availability and pricing depend on current service configuration.

Troubleshooting sequence:
1. Confirm scope: one app, one AZ, one DB, all clients?
2. Check RDS events, status, recent maintenance, failover and parameter changes.
3. Verify DNS resolution and TCP reachability from the same network as the application.
4. Check SG, NACL, route table, subnet and DNS configuration.
5. Check connection count, connection pool behavior, CPU, memory and storage.
6. Inspect slow queries, locks, deadlocks, execution plans and transaction duration.
7. Check authentication, secret rotation and TLS certificate validation.
8. If recovery is needed, compare failover, point-in-time restore and snapshot restore against RPO/RTO.

| Symptom | Common cause | Response |
|---|---|---|
| Connection timeout | SG/NACL/route/DNS/network path | Test from app subnet; verify 5432 and DNS. |
| Connection refused | Wrong endpoint/port, DB unavailable | Check instance state, endpoint and engine listener. |
| Too many connections | Pool leak, bursts, undersized max connections | Inspect sessions; pool and right-size; consider RDS Proxy. |
| High CPU | Query regression, missing index, workload surge | Find top SQL and plans before scaling. |
| High read latency | I/O saturation, cache misses, query plan | Check IOPS/latency and engine stats. |
| Storage full | Growth, logs, temp files, retention | Identify consumers, expand safely and add alarms. |
| Replica lag | Write volume, network, long transactions | Inspect lag and replication health; avoid stale reads. |
| Failover disruption | Client DNS/connection caching and reconnect logic | Use endpoint, retry with backoff, reset pooled connections. |

## 11. RDS vs Aurora vs self-managed database

- **RDS standard engines:** managed relational instances with engine-specific capabilities and familiar instance/storage model.
- **Aurora:** AWS-designed relational engine compatible with selected MySQL/PostgreSQL versions, with a different distributed storage and cluster architecture. Do not assume every RDS feature/limit is identical.
- **Self-managed on EC2:** maximum OS/engine control, but you own patching, backups, HA, failover and operational toil.

Choose based on compatibility, latency, throughput, feature support, operational skills, cost, licensing and recovery requirements—not brand preference.

## 12. Interview questions and model answers

**Q1. What is RDS?** Managed relational database provisioning and operations; customers still own schema, query performance, authorization and recovery design.

**Q2. Multi-AZ vs read replica?** Multi-AZ improves availability through managed standby/failover. Read replicas serve read workloads and replicate asynchronously in supported configurations.

**Q3. Is Multi-AZ a backup?** No. It protects availability, not logical corruption or accidental deletion. Backups and snapshots are still needed.

**Q4. What is PITR?** Restore a new DB instance to a supported point within the automated backup retention window.

**Q5. Snapshot vs automated backup?** Automated backups support PITR and retention policy; manual snapshots persist until deleted and are useful for durable checkpoints/copying.

**Q6. Why is RDS endpoint DNS-based?** The endpoint abstracts underlying network placement and supports service-managed failover changes. Applications should not pin IPs.

**Q7. Why can an app fail after failover?** Existing TCP sessions break, DNS may be cached, and pools may retain stale connections. Clients need reconnect logic and bounded retries.

**Q8. How do you secure RDS?** Private networking, SG from app tier, encryption at rest/in transit, secret management, least-privilege SQL users, audit logs and tested backups.

**Q9. Does IAM admin grant SQL superuser?** No. AWS API permissions and database engine privileges are separate authorization layers.

**Q10. How troubleshoot high DB CPU?** Identify top SQL, execution plans, locks and workload changes. Scale only after understanding whether the cause is query inefficiency or capacity.

**Q11. What is RDS Proxy?** Managed connection pooling/proxy that can reduce connection pressure and improve resilience for supported engines/workloads.

**Q12. Why use connection pooling?** Database connections consume resources; pooling limits connection churn and concurrency. Pool sizes must be coordinated across all app replicas.

**Q13. How do you plan DR?** Define RPO/RTO, select backups/replication/cross-Region design, protect KMS dependencies, test restore and automate endpoint cutover.

**Q14. Can you reduce allocated storage?** In-place shrinking is generally not the normal path; use migration or restore/rebuild strategies where needed.

**Q15. What is parameter group?** Engine configuration settings applied to instances/clusters; some require reboot and can affect performance/availability.

**Q16. Why can public access still fail?** Public accessibility alone is insufficient: routing, subnet, SG, NACL, DNS and engine authentication must all permit the path.

**Q17. What does FreeStorageSpace alert tell you?** Available storage is falling; correlate growth rate and forecast time-to-full rather than waiting for zero.

**Q18. How would you rotate DB credentials?** Use managed secret rotation where supported, ensure app retrieves fresh credentials, handle overlapping credentials/reconnect and test rollback.

**Q19. What is replication lag?** Delay between source commit and replica visibility; asynchronous replicas may serve stale data.

**Q20. When choose Aurora?** When its architecture/features/performance model fit the workload and compatibility/cost trade-offs are acceptable.

## 13. Senior-level design exercise

Design a production PostgreSQL service for a three-tier application:
- Private DB subnet group across AZs; app SG is the only inbound source.
- Multi-AZ for HA, automated backups and periodic restore drills.
- Secrets Manager with tested rotation and application refresh.
- Encryption with KMS and TLS certificate verification.
- Connection pool sizing across all replicas; RDS Proxy only if justified.
- CloudWatch alarms for storage, connections, latency, CPU and failover events.
- Performance baselines, slow-query analysis and capacity forecasts.
- Cross-Region DR based on measured RPO/RTO and tested KMS/restore dependencies.

Be prepared to explain what happens during AZ failure, a bad schema migration, accidental table deletion, credential rotation and storage exhaustion.

## 14. Production readiness checklist

- [ ] Engine/version and instance family support validated in target Region.
- [ ] DB subnets span required AZs and remain private.
- [ ] Inbound SG only permits approved app security groups.
- [ ] Encryption at rest and TLS in transit configured.
- [ ] Database users and grants follow least privilege.
- [ ] Credentials stored and rotated safely.
- [ ] Automated backups, snapshots and restore tests meet RPO/RTO.
- [ ] Multi-AZ/replica design matches availability vs read-scaling need.
- [ ] Connection pooling and retry behavior load-tested.
- [ ] Metrics, logs, events and alarms cover failure modes.
- [ ] Storage, IOPS, connections and cost forecast reviewed.
- [ ] Maintenance/upgrade and rollback runbooks documented.

## 15. Official documentation

- [Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Backups and restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html)
- [Terraform aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)
