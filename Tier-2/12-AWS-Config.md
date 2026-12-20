# AWS Config — Complete DevOps Engineering Guide

> **Outcome:** Understand resource inventory and configuration history, build compliance rules and conformance packs, centralize multi-account visibility, configure recording and delivery through Console and Terraform, and troubleshoot missing resources or failed evaluations.

## 1. What Config provides

AWS Config continuously records supported resource configurations and evaluates them against desired rules. It answers questions such as: what resources exist, how did configuration change, and which resources violate a policy?

Core components:
- **Configuration recorder:** captures supported resource configuration.
- **Configuration item (CI):** point-in-time resource configuration representation.
- **Delivery channel:** sends configuration history/snapshots to destinations such as S3 and notifications through SNS.
- **Config rule:** evaluates resource state against desired configuration.
- **Managed rule:** AWS-provided rule logic.
- **Custom rule:** customer logic, commonly Lambda-backed.
- **Conformance pack:** collection of rules and remediation actions.
- **Aggregator:** central view across accounts and Regions.
- **Remediation:** optional action to correct noncompliance.

Config is primarily detective. It does not prevent every bad change. Use IAM, SCPs, resource policies and deployment controls for preventive enforcement.

## 2. Recorder, coverage and configuration history

The recorder must be enabled and configured for the resource types/recording strategy needed. Not every AWS resource type is supported in every Region. Global resource recording behavior has changed over time; validate current recorder settings rather than assuming every global resource is recorded in every Region.

A configuration item can show relationships, tags, resource properties and capture time. History helps investigate drift and change sequence. It does not necessarily explain who made the API call; use CloudTrail for actor/API audit.

Delivery channel permissions and S3 bucket policy must allow Config to write. Encryption, retention and access controls on the destination are part of the compliance design.

## 3. Rules and compliance states

Rules evaluate recorded resource state:
- **COMPLIANT:** resource meets rule.
- **NON_COMPLIANT:** evaluation found a violation.
- **NOT_APPLICABLE:** rule does not apply to that resource/context.
- **INSUFFICIENT_DATA / evaluation error:** evidence is unavailable or evaluation failed, depending on status/API representation.

Managed rules cover common controls such as encryption, public access and required tags. Custom rules support organization-specific standards. A rule evaluation is asynchronous; a new resource may not be evaluated immediately.

Do not treat NOT_APPLICABLE or missing evaluation as compliant. Compliance reporting needs coverage, recorder status, rule status and exception governance.

## 4. Conformance packs and organization-wide view

Conformance packs package rules and remediation actions for repeatable deployment. Aggregators centralize compliance/inventory across accounts and Regions. Organization-wide Config setup requires authorization and service integration; aggregator visibility does not mean every account/Region has correct recording enabled.

For a multi-account landing zone:
- Enable Config in required accounts/Regions.
- Centralize S3 delivery in a protected log/archive account where appropriate.
- Deploy baseline rules/conformance packs.
- Aggregate findings into security account.
- Route noncompliance to owners and track remediation.
- Keep exceptions documented with expiry and compensating controls.

## 5. Remediation safety

Automatic remediation can be useful but dangerous. A rule that automatically changes SGs, encryption or public access can break production. Start in audit-only mode, validate false positives and ownership, then automate low-risk actions with idempotent documents/Lambda. Use approvals for high-impact changes and monitor remediation failures/loops.

## 6. Console lab: record and evaluate an S3 control

1. Open **AWS Config → Settings** in a disposable account/Region.
2. Enable the configuration recorder and select resource types relevant to the lab.
3. Configure a delivery channel with an S3 bucket and required permissions.
4. Start recording and confirm recorder status is recording.
5. Create a disposable S3 bucket with public access blocked and encryption enabled.
6. Add a managed rule that checks S3 bucket server-side encryption or public access configuration (choose the exact current rule name from the console).
7. Wait for evaluation and inspect resource compliance details.
8. In the disposable bucket, change one setting to create a controlled noncompliance case.
9. Re-evaluate and inspect the result and configuration timeline.
10. Restore secure configuration and verify it returns to compliant.
11. Delete rule, test bucket and any resources created for the lab. Stop/delete recorder only if it was created solely for this exercise.

## 7. Terraform lab: recorder, delivery channel and rule

This example creates a Config recorder and a managed rule for an account/Region. It assumes an S3 bucket exists with an appropriate Config delivery bucket policy and an IAM role trusted by Config. Creating a recorder without a correct delivery channel/permissions leads to recording/delivery errors.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }
variable "config_role_arn" { type = string }
variable "config_bucket_name" { type = string }

resource "aws_config_configuration_recorder" "main" {
  name     = "default"
  role_arn = var.config_role_arn
  recording_group {
    all_supported                 = true
    include_global_resource_types = true
  }
}

resource "aws_config_delivery_channel" "main" {
  name           = "default"
  s3_bucket_name = var.config_bucket_name
  depends_on     = [aws_config_configuration_recorder.main]
}

resource "aws_config_configuration_recorder_status" "main" {
  name       = aws_config_configuration_recorder.main.name
  is_enabled = true
  depends_on = [aws_config_delivery_channel.main]
}

resource "aws_config_config_rule" "s3_encryption" {
  name = "s3-bucket-server-side-encryption-enabled"
  source {
    owner             = "AWS"
    source_identifier = "S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED"
  }
  depends_on = [aws_config_configuration_recorder_status.main]
}
```

The exact rule identifier and recorder schema should be checked against the current provider/service documentation. Production setup must create a Config service role and S3 bucket policy, set retention/encryption, and deploy in every required Region/account. Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; inspect recorder status and rule evaluation; destroy only resources created for the lab.

## 8. CLI and troubleshooting

```bash
aws configservice describe-configuration-recorders
aws configservice describe-configuration-recorder-status
aws configservice describe-delivery-channels
aws configservice describe-config-rules
aws configservice get-compliance-details-by-config-rule --config-rule-name RULE_NAME
aws configservice get-resource-config-history --resource-type AWS::S3::Bucket --resource-id BUCKET_NAME
```

| Symptom | Cause | Investigation |
|---|---|---|
| Resource missing | Recorder scope, unsupported type, wrong Region | Inspect recording strategy and resource coverage. |
| Recorder stopped | Role/bucket permission or service error | Check recorder status, CloudTrail and Config events. |
| Delivery failure | S3 bucket policy/KMS denied | Verify Config role, bucket policy and key permissions. |
| Rule not evaluated | Recorder disabled, trigger/config issue | Check rule source, scope and evaluation status. |
| NOT_APPLICABLE | Resource outside rule scope | Review rule parameters and resource type. |
| Aggregator empty | Account authorization/Region setup missing | Verify organization integration and source authorization. |
| Remediation breaks app | Unsafe automatic correction | Disable action, restore state and add approval/testing. |

## 9. Security, monitoring and cost

Use a dedicated recorder role with required read/config permissions, protect S3 delivery bucket and KMS key, centralize aggregation into security account and restrict access to history. Custom-rule Lambda role should be read-only where possible. Config costs can include configuration items, evaluations, conformance pack features and related S3/SNS/Lambda/KMS. Record only what governance requires, but do not omit required resource types.

## 10. Interview questions

1. **What is Config?** Resource inventory, configuration history and compliance evaluation.
2. **What is configuration item?** Point-in-time representation of resource configuration.
3. **What is recorder?** Captures supported resource configuration changes.
4. **What is delivery channel?** Destination configuration for history/snapshots.
5. **Managed vs custom rule?** AWS-provided evaluator vs customer-authored logic.
6. **What is conformance pack?** Collection of Config rules and remediation.
7. **What is aggregator?** Central multi-account/Region inventory and compliance view.
8. **Does Config prevent changes?** No, detective; preventive controls are separate.
9. **NON_COMPLIANT?** Rule evaluation found a violation.
10. **NOT_APPLICABLE?** Rule does not apply to resource/context.
11. **Why missing resource?** Recorder scope, unsupported type or Region.
12. **Config vs CloudTrail?** Config tracks resource state/history; CloudTrail records API activity.
13. **Why remediation can be dangerous?** It may cause outages, loops or destructive changes.
14. **How secure delivery?** Restricted bucket policy, encryption, retention and access.
15. **How test custom rule?** Sample configuration items, unit tests and sandbox deployment.
16. **What is organization Config?** Centralized deployment/aggregation across accounts with authorization.
17. **How prove compliance?** Recorder coverage, evaluation results, exceptions and evidence retention.
18. **What causes delayed evaluation?** Recording and rule evaluation are asynchronous.

## 11. Senior design exercise

Build a multi-account compliance system for 50 accounts: central recorder strategy, security-account aggregator, conformance packs, S3 evidence retention, owner notifications and controlled remediation. Explain how you distinguish noncompliance from missing telemetry and how you prevent remediation from changing production unexpectedly.

## 12. Production readiness checklist

- [ ] Recorder coverage includes required resource types/Regions.
- [ ] Recorder status and delivery channel healthy.
- [ ] S3 bucket/KMS policies restrict access and protect evidence.
- [ ] Rules and conformance packs match actual controls.
- [ ] NOT_APPLICABLE and evaluation errors not counted as compliant.
- [ ] Aggregator account/Region authorization verified.
- [ ] Remediation tested in audit mode and is idempotent.
- [ ] Exceptions have owner, reason and expiry.
- [ ] Cost and retention reviewed.

## 13. Official references

- [AWS Config Developer Guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)
- [Configuration recorder](https://docs.aws.amazon.com/config/latest/developerguide/manage-recording.html)
- [Rules](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html)
- [Terraform Config recorder](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/config_configuration_recorder)
