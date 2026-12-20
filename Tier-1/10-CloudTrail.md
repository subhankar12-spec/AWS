# AWS CloudTrail — Audit, Governance and Incident Investigation Handbook

> Standalone guide to API audit coverage, organization trails, secure log storage and forensic investigation.



---

# Consolidated source 1

# AWS CloudTrail — Production Engineering Handbook

## 1. Purpose

CloudTrail records AWS account activity and API events, helping security, operations, compliance and incident response teams understand who did what, when, from where and against which resources. CloudTrail is an audit source, not a real-time packet capture or complete application log.

## 2. Event categories

- **Management events:** control-plane operations such as creating instances, changing IAM policies or modifying buckets. Read and write management events can be selected.
- **Data events:** high-volume resource operations such as S3 object access and Lambda invocation for supported resources. They are not necessarily enabled by default and can incur additional charges.
- **Network activity events:** supported network-related API activity categories, depending on service and configuration.
- **Insights events:** detect unusual API activity patterns for supported event types/configurations.

Event History provides recent management event lookup in the console/CLI. A trail delivers selected events to S3 and optionally CloudWatch Logs. Organization trails centralize coverage across accounts. CloudTrail Lake provides managed event data stores and SQL-like querying capabilities.

## 3. Trail architecture

Production audit architecture commonly uses a dedicated log archive/security account. Organization trail captures events across member accounts and Regions, writes to a protected S3 bucket with encryption, retention and restricted deletion. CloudWatch Logs integration can support alerting and investigation.

Design:
- Multi-Region coverage where appropriate.
- Global service events included.
- Organization trail for account-wide governance.
- Separate read/write selectors and data event scope.
- Central S3 bucket with restrictive policy.
- KMS encryption and key governance.
- Log file validation/integrity where required.
- Lifecycle/retention aligned with compliance.
- Alert on trail stop/delete/config changes.

## 4. Event fields and interpretation

Events include eventTime, eventSource, eventName, AWS region, sourceIPAddress, userAgent, userIdentity, requestParameters, responseElements, errorCode, errorMessage and resources where available.

Interpret identity carefully:
- IAM user identity.
- Assumed-role session.
- Federated identity.
- AWS service principal/service role.
- Root identity.
- Session issuer and session context.

A role session name is not a verified human identity by itself. Correlate federation logs, source identity, session tags, identity provider and organization context.

## 5. Incident investigation

For an unexpected change:
1. Define time window and affected account/Region/resource.
2. Search eventName/resourceName/userName/AccessDenied or relevant API.
3. Identify principal/session issuer and source IP/user agent.
4. Inspect request parameters and response/error.
5. Correlate STS AssumeRole events and downstream API events.
6. Correlate CloudWatch/application/network telemetry.
7. Preserve original event records and chain of custody.
8. Contain compromised access using approved process.
9. Document timeline, impact and remediation.

Event History is useful but not sufficient for every investigation. Data events may be absent if not enabled at the time. CloudTrail does not retroactively reconstruct unrecorded activity.

## 6. Security and integrity

Protect trail configuration, destination bucket, KMS key and log access. Restrict Put/Delete lifecycle and bucket policy changes. Enable log file validation when integrity verification is required and understand validation workflow. Use S3 Object Lock or separate security account where stronger immutability is needed.

CloudTrail delivery is not instantaneous; allow for delivery delay. Do not build incident response around assumptions of zero-latency event delivery. CloudTrail logs are not a replacement for service-specific data-plane logs or application telemetry.

## 7. Alerting and detection

Examples of high-value events:
- StopLogging/DeleteTrail/UpdateTrail.
- IAM policy/trust changes and access key creation.
- Root account activity.
- KMS key disable/schedule deletion/policy changes.
- Security group or network exposure changes.
- S3 public-access/bucket policy changes.
- CloudTrail destination or encryption changes.
- Organization/account security configuration changes.

Use EventBridge and CloudWatch Logs metric filters/alarms for relevant event patterns. Detection should include context and reduce false positives. Alert on both event and absence of expected audit coverage.

## 8. Data events and cost

Data events can be high volume and cost-bearing. Scope to sensitive buckets, functions or resources. Use advanced event selectors carefully. Confirm whether read/write events are required. CloudTrail Lake has event data store retention and ingestion/query cost considerations. Set retention and query practices deliberately.

## 9. Terraform and operations

Manage trails, event selectors, S3 bucket policies, KMS key policy, CloudWatch Logs roles and organization settings as code with protected review. Avoid a circular permission dependency where trail cannot write because bucket/key policy is incomplete. Validate event delivery after changes.

## 10. Production checklist

- Multi-Region/org coverage as required.
- Management read/write selection deliberate.
- Data events enabled for sensitive resources.
- Central log archive account.
- S3 bucket policy prevents unauthorized access/deletion.
- Encryption and key policy validated.
- Log validation/immutability per requirements.
- Trail tampering alerts.
- Retention and cost reviewed.
- Investigation runbook and access tested.

## Official references
- [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html)
- [Data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Organization trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
- [Log file validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)


---

# Consolidated source 2

# AWS CloudTrail — Interview Questions and Answers

1. **What is CloudTrail?** Audit service recording AWS account/API activity.
2. **Management versus data events?** Management events record control-plane operations; data events record selected high-volume resource operations.
3. **Are S3 object reads always in Event History?** No. S3 object API data events need appropriate data-event configuration.
4. **What is a trail?** Configuration delivering selected events to destinations such as S3 and optionally CloudWatch Logs.
5. **What is organization trail?** Trail configured to collect events across an AWS Organization's accounts.
6. **What is Event History?** Recent management event lookup experience; not a replacement for long-term trail architecture.
7. **What is CloudTrail Lake?** Managed event data store and query capability for CloudTrail events.
8. **What are Insights events?** Detection of unusual API activity patterns for supported event types.
9. **What does Multi-Region trail mean?** Captures events across enabled Regions according to trail configuration.
10. **What are global service events?** Events from global services such as IAM, captured according to trail settings.
11. **What fields help identify caller?** userIdentity, session issuer, source IP, user agent, event time and request parameters.
12. **How to trace AssumeRole?** Find STS AssumeRole event and correlate role session identity with subsequent API calls.
13. **Is role session name proof of user identity?** No; correlate with trusted IdP/session context and source identity.
14. **What is log file validation?** Mechanism to verify delivered log file integrity using digest files.
15. **Does CloudTrail deliver instantly?** No; delivery has latency and should not be treated as synchronous.
16. **How do you protect logs?** Dedicated archive account, restrictive bucket/key policies, encryption, immutability and monitored config.
17. **How to detect trail tampering?** Alert on StopLogging, DeleteTrail, UpdateTrail and destination/config changes.
18. **How to investigate unauthorized S3 deletion?** Ensure data events were enabled, search DeleteObject/version APIs, identify principal and correlate with bucket/versioning logs.
19. **Why might event be missing?** Wrong account/Region/time, event selector exclusion, data events disabled, delivery delay or lookup scope.
20. **CloudTrail versus CloudWatch?** CloudTrail records AWS API activity; CloudWatch handles metrics/logs/alarms and operational telemetry.
21. **CloudTrail versus Config?** CloudTrail records API events; Config tracks resource configuration state/history and compliance evaluations.
22. **How to centralize logs?** Organization trail to security account S3 with encryption, restricted policy and lifecycle.
23. **What are advanced event selectors?** Flexible filters for selecting data/network event categories and resources.
24. **Why scope data events?** High volume and potential charges; prioritize sensitive resources and audit needs.
25. **How to respond to compromised access key?** Identify activity, contain key/role, preserve evidence, rotate dependencies and investigate downstream actions.
26. **What should be alerted for KMS?** Key disable/delete scheduling, policy/grant changes and suspicious decrypt/usage patterns as appropriate.
27. **How to ensure audit coverage?** Validate trail status, selectors, destination delivery, encryption, retention and tampering alarms.
28. **Does CloudTrail record application HTTP requests?** Not generally; use application/load balancer logs and tracing.
29. **How to query at scale?** CloudTrail Lake or S3/Athena data lake patterns depending on architecture and cost.
30. **Design an audit platform.** Organization trail, all required Regions, scoped data events, central protected S3, KMS, validation, retention, alerting and tested investigation access.


---

# Consolidated source 3

# CloudTrail — Production Scenarios and Hands-on Labs

## Scenarios
1. **Unexpected IAM policy attached:** Find AttachRolePolicy/PutRolePolicy event, principal/session, source IP, request parameters and related AssumeRole event.
2. **S3 object deleted but no event:** Confirm data event selector existed for bucket/prefix at incident time; CloudTrail cannot reconstruct unrecorded events.
3. **Trail stopped:** Investigate StopLogging/DeleteTrail and identity, restore coverage, alert and assess audit gap.
4. **Events missing in central bucket:** Check organization trail status, S3 bucket policy, KMS key, Region, selector and delivery errors.
5. **Suspicious role assumption:** Correlate STS event, IdP/federation context, session issuer, source IP, user agent and downstream calls.
6. **Log integrity concern:** Validate digest chain and restrict archive account access; preserve evidence.
7. **Data event bill spike:** Review selectors, resource scope, read/write selection and ingestion; preserve required audit coverage.

## Labs
CloudTrail management event history is available, while trail delivery, data events, Lake and log storage can incur charges. Use a sandbox and short retention.

### Lab A — Look up events
```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=CreateAccessKey
```
Inspect CloudTrailEvent JSON carefully; redact identifiers before sharing.

### Lab B — Build an investigation timeline
Choose a harmless test IAM action in sandbox. Record principal, time, API, source IP, request and result. Correlate role assumption with follow-on action.

### Lab C — Audit architecture
Draw member accounts → organization trail → protected S3 archive → KMS → security monitoring. Mark who can read, configure, delete and validate logs.

### Lab D — Detection design
Write event patterns for trail tampering, IAM policy changes and public bucket exposure. Define severity, false-positive context and response owner.

Completion: distinguish management/data events, trace sessions, protect audit data and explain coverage gaps.



---

# Deep engineering extension

## Event types and audit coverage

CloudTrail records AWS API activity. Distinguish:
- **Management events:** control-plane operations such as creating, updating or deleting resources.
- **Data events:** higher-volume data-plane activity such as S3 object access or Lambda invocation; these generally require explicit selectors and can increase cost.
- **Insights events:** supported unusual activity patterns detected by CloudTrail Insights.
- **Network activity events:** supported network-related activity in applicable configurations.

A trail that records management events does not automatically provide a complete record of every object read or application data operation. Define audit requirements by resource and threat model.

## Event anatomy

Important fields include event time, event source, event name, AWS Region, source IP, user agent, request parameters, response elements, error code, request ID and user identity/session context. Treat logs as evidence, not as a complete application narrative. Some fields may be omitted, redacted or service-specific.

For role sessions, correlate the STS AssumeRole event with subsequent events using session identity and available source identity/session details. Record naming conventions for CI jobs and human sessions to improve attribution.

## Organization trail and central log account

For multi-account organizations, use an organization trail where appropriate and deliver logs to a dedicated security/audit account. Protect the destination bucket with restrictive policies, encryption, versioning and appropriate retention/immutability controls. Separate trail administration from the principals being audited.

Monitor changes to:
- Trail creation, update, stop or deletion.
- Event selectors and data-event coverage.
- Destination bucket policies and lifecycle.
- KMS key policies and deletion schedules.
- Organization-level audit configuration.

A trail can be configured correctly but still fail to deliver if bucket policy, KMS policy or destination configuration is wrong.

## Event integrity, retention and analysis

Use log file validation where required to detect modification/deletion of delivered log files; it does not prevent tampering by itself. Combine with S3 versioning/Object Lock, restricted deletion, separate accounts and alerting. Define retention according to regulatory, security and operational needs.

Analyze events using CloudTrail Event History for recent management events, CloudTrail Lake for supported SQL-style analysis and Athena/S3 for long-term data lake queries. Each has different retention, cost and query capabilities.

## Incident investigation workflow

1. Define the incident time window, account, Region, resource and suspected action.
2. Search Event History for relevant event source/name and principal.
3. Expand the event JSON; record request ID, source IP, user agent, error and session.
4. Identify whether data events were enabled for the resource at that time.
5. Correlate role assumption with subsequent API calls.
6. Compare with deployment/change records, Config history and application logs.
7. Determine whether the event succeeded; API invocation is not proof of business impact.
8. Preserve original log objects and relevant query output.
9. Contain compromised identity or resource through approved response procedures.
10. Document coverage gaps and improve selectors/alerts after the incident.

## Terraform engineering notes

Manage trails, event selectors, organization trail configuration where supported, S3 destination, bucket policy, encryption, log file validation and CloudWatch integration as code. Ensure dependencies and policies allow delivery. Avoid creating a trail without verifying its destination permissions and actual delivered files. Use separate audit-account administration and protect state.

## Production readiness checklist

- [ ] Multi-Region and organization coverage matches audit requirements.
- [ ] Management events and required data events are selected deliberately.
- [ ] Central log destination is in a protected audit account.
- [ ] S3 bucket and KMS policies permit delivery but restrict readers/writers.
- [ ] Log integrity validation is enabled where required.
- [ ] Retention and immutability controls meet policy.
- [ ] Trail configuration and destination changes are alerted.
- [ ] Role session attribution is useful for human and CI activity.
- [ ] Incident responders can query and preserve evidence.
- [ ] Cost impact of data events and analytics is understood.

## Official references

- [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html)
- [Data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Organization trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
- [Log file integrity validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)
- [CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html)



---

# Advanced engineering deep dive — audit architecture, event semantics and investigation

## 14. CloudTrail event model

CloudTrail records AWS API activity as events. It is an audit trail of control-plane and selected data-plane activity, not a packet capture, application log or complete record of every action occurring inside an operating system.

Understand event categories:
- Management events: control-plane operations such as creating, modifying or deleting AWS resources and reading configuration.
- Data events: high-volume resource operations such as S3 object access or Lambda invocation, depending on supported services and selectors.
- Network activity events: supported network-related API activity where configured.
- Insights events: unusual API activity patterns detected by CloudTrail Insights when enabled and supported.

Read events versus write events are useful selector concepts for management-event cost and scope. Data events can generate large volumes and should be scoped deliberately.

## 15. Trails, event history and event data stores

Event history provides recent management-event visibility for an account and Region. A trail delivers events to destinations such as S3 and optionally CloudWatch Logs. Organization trails provide centralized collection across member accounts. CloudTrail Lake event data stores support querying and retention of selected event types.

These mechanisms serve different purposes:
- Event history is convenient for recent investigation.
- A trail provides durable log delivery to an S3 destination under customer governance.
- Organization trails centralize collection and reduce configuration drift.
- CloudTrail Lake supports query and analysis workflows with its own retention and pricing model.

Do not confuse a trail with an event data store. Select based on retention, query, compliance, operational and cost requirements.

## 16. Organization-wide audit architecture

A robust multi-account design centralizes audit events in a dedicated log-archive/security account. Restrict write and delete access to the destination bucket, use organization trail configuration, enable log file validation where required, and monitor delivery failures.

Security properties:
- Workload accounts should not be able to delete central audit records.
- Bucket policy should permit only required CloudTrail delivery principals and administrators.
- KMS key policy must permit service delivery and approved readers.
- Retention and lifecycle should meet legal and incident-response needs.
- Access to query logs should be separated from permission to modify logging.
- Changes to trail configuration and destination policy should themselves be monitored.

A trail configured in one account is not sufficient evidence that every account and Region is covered. Validate organization coverage, opt-in Regions, excluded event types and data-event selectors.

## 17. Event integrity and delivery

CloudTrail log file validation can provide digest files that support integrity verification of delivered log files. Enable and verify the feature according to the audit requirement. Integrity validation helps detect alteration or deletion after delivery; it does not prove that all possible activity was captured if selectors or trail coverage were incomplete.

Delivery to S3 and CloudWatch Logs is asynchronous. Do not assume an API call will appear instantly. During an incident, account for event delivery delay and correlate event time with ingestion time where available.

## 18. Event anatomy and investigation

Important fields commonly include eventTime, eventSource, eventName, awsRegion, sourceIPAddress, userAgent, userIdentity, requestParameters, responseElements, errorCode, errorMessage, recipientAccountId and requestID. Field availability varies by event and service.

For assumed roles, inspect session issuer, principal ID, session name and source identity where present. A role ARN alone may not identify the human or workload that initiated the session. Good session naming and source identity improve attribution.

Investigation workflow:
1. Define the incident time window in UTC.
2. Identify affected account, Region and resource.
3. Search by event source/name and resource identifiers.
4. Identify the principal and session chain.
5. Inspect request parameters and response/error fields.
6. Correlate with IAM changes, deployment events, application logs and network evidence.
7. Preserve original log objects and query context.
8. Build a timeline with confidence levels and gaps.
9. Document whether the event was successful, denied or incomplete.
10. Avoid claiming absence of activity unless trail coverage and selectors are verified.

## 19. Management events versus data events

Management events record resource configuration and control-plane operations. Data events record selected operations on data-plane resources and can be high-volume. For example, creating a bucket and reading an object are different event categories.

A common audit gap is enabling management events but not data events for sensitive S3 buckets or Lambda functions. Another mistake is enabling all data events indiscriminately and creating unnecessary cost and noise.

Define data-event selectors by resource type, ARN, prefix and event type where supported. Test that the intended events appear and that unrelated high-volume resources are excluded.

## 20. CloudTrail with EventBridge and response automation

CloudTrail events can be routed through EventBridge for near-real-time detection and automation. Examples include changes to security groups, disabling audit logging, modifying KMS key policies or creating public access paths.

Automated response must be carefully scoped. A rule that automatically reverts every security-group change can break legitimate deployments. Prefer a detection, enrichment and approval workflow for high-impact changes unless the response is deterministic and safe.

EventBridge delivery is not a substitute for durable audit retention. Keep the authoritative trail in a protected destination and use event-driven automation as a response layer.

## 21. CloudTrail cost and data governance

Cost depends on management-event delivery choices, data-event volume, Insights, Lake ingestion/retention/query and destination storage/requests. Data-event selectors should be based on risk and data classification. Retention should match compliance and incident response requirements.

CloudTrail logs may contain sensitive request metadata. Restrict access, encrypt storage, prevent public exposure and apply lifecycle retention. Avoid placing secrets in resource names or API request parameters because audit records may retain those values.

## 22. Operational runbooks

### Runbook — no event appears in CloudTrail
1. Confirm account and Region.
2. Determine whether the action is a supported management or data event.
3. Check trail status and event selectors.
4. Check organization trail coverage and Region configuration.
5. Check delivery destination permissions and KMS key policy.
6. Account for delivery delay.
7. Verify with a controlled test event.
8. Document any coverage gap and remediate selector/configuration.

### Runbook — audit delivery stops
1. Inspect trail status and latest delivery error.
2. Check S3 bucket policy and CloudTrail service principal permissions.
3. Check KMS key state and policy.
4. Check organization trail and delegated administrator configuration.
5. Check CloudWatch Logs role permissions if that destination is used.
6. Restore delivery and verify new objects arrive.
7. Preserve the gap interval and determine whether another source captured the activity.

### Runbook — investigate suspicious role assumption
1. Search AssumeRole/AssumeRoleWithWebIdentity events.
2. Identify source principal, source IP, user agent and target role.
3. Inspect session name, source identity and session tags.
4. Find subsequent API events by assumed-role principal/session.
5. Review trust policy and identity policy changes around the event.
6. Preserve event records and correlate with source-control/identity-provider logs.
7. Revoke access or rotate trust as directed by incident response.
8. Assess actions taken by the session, not only the assumption event.

## 23. Terraform and CLI lab acceptance criteria

A meaningful lab configures a trail to a protected S3 bucket, enables multi-Region management events, log file validation and a deliberate set of data-event selectors. Add a CloudWatch Logs integration or EventBridge rule for one high-risk configuration change. Demonstrate a test event, verify S3 delivery and query the event fields.

Terraform should manage trail, S3 bucket policy, encryption, logging, retention/lifecycle, KMS policy and CloudWatch/EventBridge integration as separate resources. Validate service delivery permissions and avoid broad bucket access. Verify trail status, object delivery and event content after apply. A created trail without observed delivery is not a completed lab.

## 24. Senior-level design questions

- What is the difference between CloudTrail event history, a trail and CloudTrail Lake?
- Why can a management-event-only trail miss an S3 object read?
- How do you build an organization-wide tamper-resistant audit architecture?
- How do you attribute activity performed through several role assumptions?
- What does log file validation prove and what does it not prove?
- How would you respond if an attacker disabled or modified CloudTrail?
- Why should data-event selectors be scoped?
- How do you distinguish API event time from log delivery time?


## 25. Guided AWS Console lab — configure and verify a multi-Region trail

**Objective:** Create a trail that records management events and delivers log files to a protected S3 bucket.

### Console procedure
1. Create a dedicated S3 bucket in a selected log-archive account or a disposable lab account. Keep Block Public Access enabled, enable bucket versioning if required by the retention design, and define a lifecycle/retention policy.
2. Open **CloudTrail → Trails → Create trail**. Name it tier1-lab-trail and select the S3 destination bucket.
3. Enable multi-Region trail coverage. Enable management events and include read and write events for the lab. Understand that data events are configured separately and can be high volume.
4. Enable log file validation if required for the exercise. Configure CloudWatch Logs integration only if you have created the required log group and role permissions.
5. Review data-event selectors. For the lab, scope S3 data events to a dedicated test bucket/prefix rather than all buckets in an account.
6. Create the trail and verify its status. Perform a harmless API operation such as describing a resource or uploading a test object to the selected bucket.
7. Open **CloudTrail → Event history** and locate the management event. Inspect event source, name, Region, identity and request ID.
8. Inspect the S3 destination for delivered log objects after allowing for delivery delay. Verify that the bucket policy permits CloudTrail delivery and does not permit public access.

### Validation and cleanup
Confirm the trail covers the intended Region scope, management event selectors are correct, the test event appears in Event history and log files arrive in S3. Delete the trail and lab bucket only after preserving any evidence you want to retain.


## 26. Terraform lab — protected S3 destination and multi-Region trail

This example creates a dedicated S3 bucket, a bucket policy permitting CloudTrail delivery for the current account, and a multi-Region management-event trail. It is a learning baseline; organization-wide trails and central log archive accounts require cross-account bucket and KMS policy design.

~~~hcl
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
  region = var.region
}
variable "region" {
  type    = string
  default = "us-east-1"
}
variable "bucket_name" {
  type        = string
  description = "Globally unique audit bucket name"
}
data "aws_caller_identity" "current" {}
data "aws_partition" "current" {}
resource "aws_s3_bucket" "audit" {
  bucket = var.bucket_name
}
resource "aws_s3_bucket_public_access_block" "audit" {
  bucket                  = aws_s3_bucket.audit.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_versioning" "audit" {
  bucket = aws_s3_bucket.audit.id
  versioning_configuration {
    status = "Enabled"
  }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "audit" {
  bucket = aws_s3_bucket.audit.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
resource "aws_s3_bucket_policy" "audit" {
  bucket = aws_s3_bucket.audit.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "AWSCloudTrailAclCheck"
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = "s3:GetBucketAcl"
        Resource  = aws_s3_bucket.audit.arn
        Condition = {
          StringEquals = {
            "aws:SourceArn" = format("arn:%s:cloudtrail:%s:%s:trail/tier1-audit-lab", data.aws_partition.current.partition, var.region, data.aws_caller_identity.current.account_id)
          }
        }
      },
      {
        Sid       = "AWSCloudTrailWrite"
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = "s3:PutObject"
        Resource  = format("%s/AWSLogs/%s/*", aws_s3_bucket.audit.arn, data.aws_caller_identity.current.account_id)
        Condition = {
          StringEquals = {
            "s3:x-amz-acl" = "bucket-owner-full-control"
            "aws:SourceArn" = format("arn:%s:cloudtrail:%s:%s:trail/tier1-audit-lab", data.aws_partition.current.partition, var.region, data.aws_caller_identity.current.account_id)
          }
        }
      }
    ]
  })
}
resource "aws_cloudtrail" "audit" {
  name                          = "tier1-audit-lab"
  s3_bucket_name                = aws_s3_bucket.audit.id
  is_multi_region_trail         = true
  enable_log_file_validation    = true
  include_global_service_events = true
  event_selector {
    read_write_type           = "All"
    include_management_events = true
  }
  depends_on = [aws_s3_bucket_policy.audit]
}
output "trail_arn" {
  value = aws_cloudtrail.audit.arn
}
output "audit_bucket" {
  value = aws_s3_bucket.audit.id
}
~~~

### Apply and verify

Run init, fmt, validate and plan. Review the bucket policy's SourceArn, account path and CloudTrail delivery principal. Apply in a disposable account, then use CloudTrail Event history and inspect the S3 bucket after allowing for delivery delay. This lab records management events; it does not enable S3 object-level data events. Data events must be added deliberately and scoped to the required resources.

### Cleanup
Destroy the trail first, then the bucket policy and bucket. Versioning means log objects and versions may need explicit deletion before bucket destruction. Do not use this lab bucket as the organization's only audit archive.
