# AWS Backup — Complete DevOps Engineering Guide

> **Outcome:** Design centralized backup policies and vaults, understand recovery points, lifecycle, cross-account/Region copies and Vault Lock, configure backup and restore through Console and Terraform, and run recovery tests against explicit RPO/RTO targets.

## 1. Backup is a recoverability capability

AWS Backup centralizes backup policy, scheduling, retention, vault storage, copy and restore workflows for supported AWS services. It reduces fragmented per-service backup administration, but does not remove the need to design application consistency, dependencies and recovery orchestration.

A backup architecture includes:
- **Backup plan:** rules for schedule, lifecycle and copy actions.
- **Backup selection:** resources selected by ARN, tags or supported criteria.
- **Backup job:** execution of a backup request.
- **Recovery point:** stored backup representation.
- **Backup vault:** logical container with encryption/access controls.
- **Copy action:** copies recovery points to another Region/account where supported.
- **Restore job:** recreates resources from a recovery point.
- **Vault Lock:** retention enforcement with governance/compliance modes.

Not every AWS resource/service feature is supported identically. Confirm resource support, continuous backup, cross-account copy and restore options for the exact service and Region.

## 2. RPO, RTO and backup strategy

- **RPO (Recovery Point Objective):** maximum acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** maximum acceptable time to restore service.

A daily backup may satisfy a 24-hour RPO but not a 15-minute RPO. A snapshot does not prove an application can be restored within the RTO. Include provisioning, key access, network, DNS, secrets, dependencies, data validation and application startup in recovery timing.

Choose backup frequency and retention from business requirements, not defaults. Protect critical backups in a separate account and Region where appropriate. Replication is not the same as backup: replication can propagate accidental deletion or corruption.

## 3. Plans, selections and lifecycle

A backup plan contains rules with schedule, start window, completion window, lifecycle transitions and copy actions. A selection determines which resources receive the plan. Tag-based selection is convenient but creates a governance dependency: missing/mistyped tags can exclude a critical resource.

Lifecycle can transition recovery points to supported cold storage and expire them after retention. Check resource-specific minimum storage durations and early deletion charges before using cold storage. Ensure lifecycle does not expire the last recovery point needed to meet compliance or RPO.

## 4. Vaults, encryption and isolation

Vaults control access to recovery points and encryption. Use a dedicated backup account where practical. Ensure backup/restore roles and KMS key policies support cross-account and cross-Region operations. Do not delete or disable keys required to decrypt backups.

Vault Lock can enforce WORM-like retention. Governance mode allows authorized bypass under documented controls; compliance mode has stronger irreversibility. Understand minimum/maximum retention and lock configuration before enabling. Do not test compliance-mode lock in a shared or production account.

## 5. Application consistency

A successful backup job does not automatically guarantee application-consistent recovery. Databases and distributed applications may need native integration, quiescing, transaction coordination or service-specific snapshot behavior.

Document restore order:
1. Account/IAM and KMS prerequisites.
2. Network/VPC/subnets/security groups.
3. Secrets, certificates and DNS.
4. Database/storage recovery.
5. Compute/orchestrator resources.
6. Application deployment/configuration.
7. Data integrity checks and traffic cutover.

Test dependencies and permissions in a clean recovery environment.

## 6. Console lab: backup plan and restore

Use a disposable supported resource. Snapshots and retained recovery points can incur storage charges.

1. Open **AWS Backup → Backup vaults** and create `lab-vault`.
2. Select encryption key; use an appropriate test key and understand its policy.
3. Open **Backup plans → Create backup plan** and create a custom plan.
4. Add a schedule and short retention suitable for a disposable lab; avoid excessive retention.
5. Create a resource assignment using a dedicated lab tag such as `Backup=Lab`.
6. Tag one disposable supported resource (e.g. EBS volume or another low-cost supported resource).
7. Run an on-demand backup and inspect job status and recovery point.
8. Restore to a new resource in a test VPC/subnet and inspect restore job.
9. Validate data and access; measure elapsed recovery time.
10. Delete restored test resources and recovery points after confirming retention requirements. Never delete compliance evidence unintentionally.

## 7. Terraform lab: vault, plan and tag selection

This example creates a vault, plan and tag-based selection. Resource support and lifecycle syntax should be checked for the chosen resource type and provider version.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }

resource "aws_backup_vault" "lab" {
  name = "lab-backup-vault"
  tags = { Environment = "lab", ManagedBy = "Terraform" }
}

resource "aws_backup_plan" "lab" {
  name = "lab-daily-backup"
  rule {
    rule_name         = "daily"
    target_vault_name = aws_backup_vault.lab.name
    schedule          = "cron(0 2 * * ? *)"
    start_window      = 60
    completion_window = 180
    lifecycle {
      delete_after = 7
    }
  }
}

resource "aws_iam_role" "backup" {
  name = "lab-backup-service-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { Service = "backup.amazonaws.com" }
      Action = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "backup" {
  role       = aws_iam_role.backup.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup"
}

resource "aws_backup_selection" "tagged" {
  name         = "lab-tagged-resources"
  iam_role_arn = aws_iam_role.backup.arn
  plan_id      = aws_backup_plan.lab.id
  selection_tag {
    type  = "STRINGEQUALS"
    key   = "Backup"
    value = "Lab"
  }
}
```

The role policy shown is a managed baseline; production may need additional restore/copy/KMS permissions and service-specific policies. The plan's cron schedule uses UTC. Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; tag a disposable resource, verify assignment/job/recovery point and then clean up.

## 8. CLI and operational checks

```bash
aws backup list-backup-vaults
aws backup list-backup-plans
aws backup list-protected-resources
aws backup list-backup-jobs
aws backup describe-backup-job --backup-job-id JOB_ID
aws backup list-recovery-points-by-backup-vault --backup-vault-name VAULT
aws backup list-restore-jobs
```

Record resource ARN, recovery point ARN, vault, encryption key, job state and timestamps.

## 9. Troubleshooting

| Symptom | Likely cause | Investigation |
|---|---|---|
| Resource not protected | Tag/ARN selection mismatch or unsupported type | Inspect selection and supported resource list. |
| Backup job fails | IAM, service role, resource state | Inspect job status/message and role permissions. |
| Copy fails | Destination vault policy/KMS/Region | Verify target vault, key and cross-account permissions. |
| Restore fails | Key disabled, missing role or resource constraint | Check KMS, restore role, subnet and service limits. |
| Restored app unavailable | Dependencies not restored/configured | Follow full dependency runbook; validate DNS/network/secrets. |
| Backup expires early | Lifecycle/retention misconfiguration | Inspect plan and vault retention controls. |
| Backup exists but data inconsistent | App quiescing/native integration absent | Use application-aware backup strategy and restore tests. |

## 10. Security, monitoring and cost

Monitor backup/restore job failures, last successful recovery point age, copy completion, vault access and restore-test results. Protect vault policy, KMS key, backup account and CloudTrail. Cost includes backup storage, copies, cold storage, restores, feature-specific charges and data transfer. Cross-account copies increase resilience but add storage and transfer.

## 11. Interview questions

1. **What is AWS Backup?** Centralized policy/job/vault/restore management for supported AWS resources.
2. **What is a backup plan?** Schedule and lifecycle rules defining frequency, retention and copy.
3. **What is a selection?** Resources included by ARN/tag criteria.
4. **What is recovery point?** Stored backup state for a resource.
5. **What is vault?** Container for recovery points with access/encryption controls.
6. **Why cross-account copies?** Protect backups from workload-account compromise.
7. **Why cross-Region copies?** Support regional disaster recovery.
8. **What is Vault Lock?** Retention enforcement with governance/compliance modes.
9. **Why caution with compliance mode?** Strong irreversibility; retention cannot be casually shortened/deleted.
10. **Does backup guarantee app consistency?** No; depends on service/application integration.
11. **RPO vs RTO?** Acceptable data loss vs acceptable recovery duration.
12. **Backup vs replication?** Backup preserves recovery points; replication can propagate corruption/deletion.
13. **Why tag governance?** Untagged resources can be excluded from selection.
14. **How test recovery?** Restore in isolated environment, validate dependencies/data and measure RTO.
15. **What causes copy failure?** IAM, vault policy, KMS, account/Region support.
16. **Why separate backup account?** Limits ability of compromised workload credentials to delete backups.
17. **What is lifecycle?** Transition/expiry of recovery points subject to service constraints.
18. **What is restore role?** IAM role used to perform resource restore.

## 12. Senior design exercise

Design backup/DR for a production platform across two Regions: tag-based baseline, critical-resource overrides, cross-account vault, cross-Region copies, KMS key strategy, Vault Lock for regulated datasets, restore testing and RPO/RTO evidence. Explain how to recover if the workload account is compromised or the KMS key is unavailable.

## 13. Production readiness checklist

- [ ] RPO/RTO defined by business owners.
- [ ] Resource coverage verified; tag gaps detected.
- [ ] Backup plan frequency and retention meet requirements.
- [ ] Vault policy and KMS keys protected.
- [ ] Cross-account/Region copies tested.
- [ ] Vault Lock mode and irreversibility reviewed.
- [ ] Application consistency and restore dependencies documented.
- [ ] Restore drills measure actual RTO and data integrity.
- [ ] Backup age/job failure alarms configured.
- [ ] Cost and lifecycle deletion behavior reviewed.

## 14. Official references

- [AWS Backup Developer Guide](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Backup vaults and Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [Cross-account backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/create-cross-account-backup.html)
- [Terraform backup plan](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/backup_plan)
