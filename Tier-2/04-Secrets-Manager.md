# AWS Secrets Manager — Complete DevOps Engineering Guide

> **Outcome:** Understand secret lifecycle and rotation, design IAM/KMS access, integrate applications and CI/CD, create and rotate secrets through Console and Terraform, and troubleshoot authentication failures without leaking credentials.

## 1. Purpose and mental model

AWS Secrets Manager stores, retrieves, rotates and audits sensitive values such as database credentials, API keys and service tokens. It is designed for applications and automation that need controlled runtime access to secrets. It is not a general configuration database for every setting; non-sensitive configuration may belong in Systems Manager Parameter Store or an application configuration system.

A secret has metadata and one or more versions. Each version contains a secret value and version stages such as:
- `AWSCURRENT`: version clients normally retrieve.
- `AWSPREVIOUS`: previous version, useful during controlled rollback.
- `AWSPENDING`: candidate version during rotation.

A rotation workflow creates a new version, updates the target system, tests the new credential, and moves staging labels. Applications should retrieve the current version and handle cache/refresh behavior deliberately.

## 2. Secrets Manager vs Parameter Store

| Capability | Secrets Manager | SSM Parameter Store |
|---|---|---|
| Primary purpose | Secret lifecycle and rotation | Configuration and parameter hierarchy; SecureString for secrets |
| Rotation | Built-in rotation workflows for supported patterns | No equivalent native managed rotation workflow for all use cases |
| Versioning | Version IDs and staging labels | Parameter versions |
| Cross-account access | Resource policies and KMS policy patterns | Supported sharing patterns, with different controls |
| Cost | Per-secret and API usage charges | Standard parameters have different pricing; advanced tiers add cost |
| Best fit | Credentials needing managed lifecycle/rotation | App configuration and simpler encrypted values |

Choose based on rotation, sharing, lifecycle and cost requirements. Do not place every environment variable in Secrets Manager without a reason; API retrieval and secret-count costs can accumulate.

## 3. Secret lifecycle and versioning

Typical lifecycle:
1. Create secret metadata and initial value.
2. Grant only the intended workload role permission to retrieve it.
3. Application calls GetSecretValue at runtime.
4. Application caches value for a bounded period to avoid API calls on every request.
5. Rotation creates a pending version and updates the target credential.
6. Rotation tests the pending credential.
7. Version labels move so the new value becomes current.
8. Application refreshes its cache and uses the new credential.

**Rotation is a distributed transaction problem.** The secret store and target system must remain consistent. If rotation updates the DB but fails before staging labels move, or vice versa, recovery logic must be understood. Test rotation against a disposable database and make the app tolerate credential transition windows.

## 4. Rotation models

- **Single-user rotation:** changes password for one database user. Simpler but may have a brief credential transition risk.
- **Alternating-user rotation:** alternates between two database users so one valid user remains available while the other is updated. Requires database grants and application behavior to support both identities.
- **Custom rotation:** Lambda workflow for APIs or systems not covered by managed templates.

Rotation Lambda requires narrowly scoped access to Secrets Manager, target database/API and network. If the database is in private subnets, the function needs appropriate VPC networking and DNS/egress path. Rotation schedules are not a substitute for verifying successful rotation.

## 5. IAM, resource policies and KMS

Three authorization layers commonly matter:
1. Workload IAM role must allow `secretsmanager:GetSecretValue` on the exact secret ARN.
2. If a customer-managed KMS key encrypts the secret, the caller must also be allowed to decrypt through the key policy/IAM permissions and grant path.
3. A secret resource policy may allow or deny cross-account access and must not unintentionally expose the secret.

Use secret ARNs, not broad `*`, and account for the generated suffix in secret ARNs. Do not confuse permission to describe metadata with permission to retrieve secret value.

For cross-account retrieval, the owning account's resource policy and KMS key policy must trust the consumer account/role; the consumer role also needs identity permission. Validate both accounts' policies and organization guardrails.

## 6. Application integration and caching

Applications should:
- Retrieve at startup or on a controlled refresh interval, not on every request.
- Cache secret values in memory with bounded TTL and jitter.
- Refresh on authentication failure carefully, with retry limits.
- Avoid printing values in logs, traces, exception messages or metrics labels.
- Use SDK default credential provider chains; never hard-code AWS access keys.
- Handle rotation by reopening connection pools or reconnecting with new credentials.
- Use separate secrets for dev/test/prod and different workload identities.

If a secret is revoked or rotated, existing authenticated sessions may continue until closed. Credential rotation does not necessarily terminate old DB sessions. Security design must include target-system session behavior.

## 7. Console lab: create a secret and test access

1. Open **Secrets Manager → Secrets → Store a new secret**.
2. Choose **Other type of secret** for a generic lab value; do not use a real password or production key.
3. Add a key/value pair such as `username=lab-app`, `password=temporary-random-value`.
4. Choose an AWS-managed key for a basic lab, or a customer-managed key if you specifically want to study KMS policy dependencies.
5. Name it `lab/app/database`, add owner/environment tags, and store it.
6. Open the secret details and note the ARN. Do not copy the value into notes or screenshots.
7. Create a test IAM role for a workload and attach a policy allowing only `secretsmanager:GetSecretValue` on this secret ARN.
8. From a role-assumed CLI session, run `aws secretsmanager get-secret-value --secret-id SECRET_ARN`; verify access. Avoid exposing output in shared terminals or shell history.
9. Remove the permission and verify the call is denied.
10. Re-add access, create a new version and inspect staging labels.
11. If testing rotation, use a supported disposable database and follow the engine-specific rotation setup. Do not enable rotation against a production credential as a learning exercise.
12. Delete the lab secret using an appropriate recovery window; understand that scheduled deletion is delayed and recovery behavior is configurable.

## 8. Terraform lab: secret, KMS and least-privilege role

The value below is a placeholder for learning only. Terraform state can contain secret values even when variables are marked sensitive. For production, prefer an external secret bootstrap process or a controlled deployment workflow that does not commit values and protects state with encryption and access controls.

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
variable "secret_value" {
  type      = string
  sensitive = true
}

resource "aws_secretsmanager_secret" "app" {
  name                    = "lab/app/database"
  description             = "Disposable application secret"
  recovery_window_in_days = 7

  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}

resource "aws_secretsmanager_secret_version" "app" {
  secret_id = aws_secretsmanager_secret.app.id
  secret_string = jsonencode({
    username = "lab-app"
    password = var.secret_value
  })
}

data "aws_iam_policy_document" "read_secret" {
  statement {
    effect    = "Allow"
    actions   = ["secretsmanager:GetSecretValue"]
    resources = [aws_secretsmanager_secret.app.arn]
  }
}

resource "aws_iam_policy" "read_secret" {
  name   = "lab-read-app-secret"
  policy = data.aws_iam_policy_document.read_secret.json
}

output "secret_arn" {
  value = aws_secretsmanager_secret.app.arn
}
```

Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`. Test role access using an assumed role in a separate session. Then destroy and confirm the secret is scheduled for deletion as expected. A production module should also consider customer-managed KMS key policy, resource policy, rotation schedule/Lambda, CloudWatch alarms and access logging.

## 9. CLI and SDK examples

```bash
aws secretsmanager describe-secret --secret-id SECRET_ARN
aws secretsmanager get-secret-value --secret-id SECRET_ARN
aws secretsmanager list-secret-version-ids --secret-id SECRET_ARN
aws secretsmanager rotate-secret --secret-id SECRET_ARN
aws secretsmanager cancel-rotate-secret --secret-id SECRET_ARN
```

Avoid putting returned values into terminal transcripts, tickets or CI logs. In application code, use the AWS SDK and default credential chain. Use Secrets Manager caching libraries where supported, understanding cache TTL and refresh semantics.

## 10. Monitoring and troubleshooting

Monitor secret access patterns, rotation status, Lambda errors/duration/throttles, target DB authentication failures, KMS access denials and application auth failures. CloudTrail records Secrets Manager API activity; protect audit logs.

| Symptom | Likely cause | Investigation |
|---|---|---|
| AccessDenied on GetSecretValue | IAM/resource policy/explicit deny | Inspect role session, secret ARN, SCP and resource policy. |
| KMS Decrypt denied | Key policy or grant missing | Check key policy, caller permission and encryption key. |
| Rotation stuck | Lambda error, DB auth/network, staging labels | Inspect rotation Lambda logs and secret version stages. |
| App keeps old password | Cache not refreshed or pool not recreated | Inspect cache TTL and connection lifecycle. |
| Cross-account read fails | Resource policy/KMS trust missing | Validate both account policies and key access. |
| Secret not found | Wrong Region/name/ARN or scheduled deletion | Check Region, ARN suffix and deletion state. |
| API throttling/cost spike | Fetch on every request or retry loop | Add bounded cache, jitter and retry policy. |

## 11. Cost and design trade-offs

Cost includes secret storage per month, API calls, rotation Lambda invocations, KMS requests and data transfer where applicable. Caching reduces API volume but introduces stale-secret windows. Long cache TTL reduces cost but can delay response to rotation or revocation.

Do not store non-sensitive feature flags or large configuration documents as secrets by default. Do not use Secrets Manager as a high-throughput data plane.

## 12. Interview questions and model answers

**Q1. Secrets Manager vs Parameter Store?** Secrets Manager focuses on secret lifecycle and rotation; Parameter Store supports hierarchical configuration and encrypted parameters, often at different cost/feature trade-offs.

**Q2. What is AWSCURRENT?** Staging label identifying the version normal retrieval normally returns.

**Q3. Explain rotation.** A workflow creates AWSPENDING, updates the target system, tests credentials, then moves staging labels so the new version becomes AWSCURRENT.

**Q4. Why can rotation break an app?** App caches old values or maintains DB pools with stale credentials; rotation and application refresh must be designed together.

**Q5. Why is Terraform sensitive not enough?** Sensitive suppresses display in many outputs but does not prevent value storage in state or all logs.

**Q6. How do you grant a Lambda access to one secret?** Execution role policy allows GetSecretValue on the exact secret ARN; add KMS decrypt if using a customer-managed key.

**Q7. What is cross-account secret access?** Consumer identity permission plus owner resource policy and KMS key policy/grant must all allow the request.

**Q8. What is alternating-user rotation?** Two database identities alternate to reduce downtime during credential change, requiring suitable DB grants and application compatibility.

**Q9. Why cache secrets?** Reduce API latency/cost and dependency pressure; use bounded TTL and refresh strategy so rotation is observed.

**Q10. Does rotating a password terminate existing DB sessions?** Not necessarily. Existing sessions may remain authenticated until closed; connection lifecycle matters.

**Q11. How investigate rotation failure?** Inspect rotation Lambda logs, VPC connectivity, DB credentials, KMS permissions and secret version labels.

**Q12. What if KMS key is disabled?** Decryption can fail even when Secrets Manager IAM permission is correct; key availability is a critical dependency.

**Q13. How prevent secret leakage in CI?** Use short-lived workload identity, masked variables only as defense-in-depth, no shell tracing/echo, scoped logs and runtime retrieval.

**Q14. When use Parameter Store?** For non-secret configuration or simpler encrypted values when advanced secret rotation/lifecycle is not required.

**Q15. How handle emergency revocation?** Revoke target credential, update secret, force or expire caches and pools, inspect access logs, and validate no old credential use remains.

## 13. Senior-level design exercise

Design a credential strategy for 30 microservices:
- Separate secret per app/environment and least-privilege execution roles.
- Workload identity through IAM roles, not static AWS keys.
- Managed rotation for supported databases; custom workflow only where necessary.
- Cache with bounded TTL and jitter; reconnect pools after refresh.
- KMS key ownership and cross-account policy model.
- CloudTrail audit, rotation alarms and incident runbook.
- Secret bootstrap and Terraform state controls.
Explain blast radius if a service role is compromised and how to rotate without taking all services down.

## 14. Production readiness checklist

- [ ] Secrets separated by application and environment.
- [ ] Workloads use roles, not long-lived AWS access keys.
- [ ] IAM and resource policies scope exact secret ARNs.
- [ ] KMS key policy and recovery dependencies tested.
- [ ] Secret values excluded from Git, logs, plans and artifacts.
- [ ] Rotation workflow tested against disposable target.
- [ ] Application cache/pool refresh behavior validated.
- [ ] Cross-account trust reviewed where used.
- [ ] CloudTrail and rotation alarms enabled.
- [ ] Emergency revocation and recovery runbook documented.

## 15. Official documentation

- [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Rotation overview](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Terraform secret resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret)
