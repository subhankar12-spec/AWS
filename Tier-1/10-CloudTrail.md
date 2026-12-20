# AWS CloudTrail: Audit and Incident Investigation Textbook

## 1. Purpose and threat model

CloudTrail records AWS account activity and API events. It is a foundational audit service for security investigations, governance, change attribution and detection. It helps answer who made a request, what action was attempted, when it occurred, from where and against which resource.

CloudTrail is not a complete packet capture, application log or guarantee that every data access is recorded by default. Coverage depends on event category, trail/event data store configuration, selectors, service support and retention.

## 2. Event categories

### 2.1 Management events

Management events record control-plane operations such as creating, updating or deleting AWS resources and reading certain resource configuration. They include read and write management event categories.

Examples include creating a security group, changing an IAM policy, launching an EC2 instance or modifying an EKS cluster. Management event logging is commonly enabled in a trail by default, but verify configuration and multi-Region coverage.

### 2.2 Data events

Data events record data-plane operations on supported resources. Examples include S3 object-level API activity and Lambda function invocation. They can be high volume and may incur additional charges. Enable them selectively for sensitive buckets, functions or resources where the audit requirement justifies the cost.

### 2.3 Network activity events

CloudTrail network activity events can record certain AWS network API activity for supported services and configurations. Understand current service coverage and event selectors; do not assume they replace VPC Flow Logs or firewall telemetry.

### 2.4 Insights events

CloudTrail Insights can identify unusual activity patterns for supported event types, such as unusual API call rates or error rates. It is a detection aid, not a substitute for baseline security monitoring.

## 3. Event anatomy

A CloudTrail event commonly contains:
- `eventTime`: time of the event.
- `eventSource`: service endpoint.
- `eventName`: API operation.
- `awsRegion`: Region.
- `sourceIPAddress`: source address or service-related value.
- `userAgent`: client/tool information.
- `userIdentity`: identity details.
- `requestParameters`: request context, subject to redaction.
- `responseElements`: response details, subject to availability/redaction.
- `errorCode` and `errorMessage`: failure details when present.
- `resources`: resource references where available.
- `recipientAccountId`: account receiving the event.

Identity fields can describe IAM users, assumed roles, federated identities, AWS services or other principal forms. For assumed roles, inspect session issuer, principal ID, session name and source identity where available. The human who initiated a pipeline may not be the identity that directly called the AWS API.

## 4. Trail architecture

A trail delivers events to an S3 bucket and can integrate with CloudWatch Logs. A multi-Region trail captures supported management activity across enabled Regions. An organization trail can centralise collection across AWS Organizations accounts, subject to permissions and configuration.

A production design typically includes:
- A dedicated log archive account.
- An organisation trail.
- Multi-Region management event collection.
- Selective data event selectors for sensitive resources.
- S3 bucket policy restricted to CloudTrail delivery.
- Encryption and log file validation.
- Retention and lifecycle policy.
- CloudWatch Logs or SIEM integration.
- Monitoring for trail stoppage or delivery failure.

Do not store the only audit copy in the same account where workload administrators can delete it.

## 5. S3 destination security and integrity

Protect the destination bucket with:
- Block Public Access.
- Restricted bucket policy allowing CloudTrail delivery.
- Versioning and lifecycle/retention controls as required.
- SSE-S3 or SSE-KMS with correct service permissions.
- Object Lock where immutable retention is required and tested.
- CloudTrail log file validation.

Log file validation uses digest files to help determine whether delivered log files have been modified or deleted after delivery. It supports integrity verification; it does not prevent every account compromise or guarantee that an event was captured if the trail was disabled before the action.

## 6. CloudTrail Lake and analysis

CloudTrail Lake provides event data stores and SQL-based querying for supported event sources and integrations. It can simplify investigations across accounts and event categories. Consider ingestion, retention and query cost. For long-term analytics, export or integrate data according to governance requirements.

For S3 trail logs, Athena can query delivered files using appropriate table definitions and partitions. Choose the query path based on volume, retention, latency and analyst skill.

## 7. Incident investigation workflow

A disciplined investigation:
1. Define incident time window and suspected account/Region.
2. Identify resource, API action and expected actor.
3. Search management events for relevant changes.
4. Search data events if object/function access is in scope and enabled.
5. Identify the principal and assumed-role session.
6. Correlate source IP, user agent, session name, request ID and pipeline/job identifiers.
7. Build a timeline across IAM, EC2, S3, KMS, networking and deployment events.
8. Preserve original evidence and record query parameters.
9. Contain compromised identities/resources through approved incident procedures.
10. Verify containment and document gaps in audit coverage.

CloudTrail is event evidence, not a complete narrative. Correlate with VPC Flow Logs, application logs, IdP logs, CI/CD records, GuardDuty findings and endpoint telemetry.

## 8. Common investigations

### Unexpected access key creation

Search IAM management events for access key creation, identify actor and target user, then inspect subsequent API activity from the new key. Disable/revoke credentials through the incident process, preserve evidence and review privilege escalation paths.

### Security group changed

Search for Authorize/Revoke security group ingress/egress and security group modification events. Identify caller, source IP, request parameters and associated change ticket. Correlate with Flow Logs and exposure monitoring.

### S3 object accessed

Confirm that S3 data events were enabled for the relevant bucket/prefix and period. Search object-level events, identify principal/session and object key, then correlate KMS decrypt activity and application logs. If data events were not enabled, CloudTrail may not contain the object-level evidence.

### Role trust policy changed

Search IAM role update events. Compare the changed trust relationship, identify the actor and determine whether a new principal could assume the role. Inspect STS AssumeRole events and subsequent actions.

## 9. Detection and alerting

Useful high-risk signals include:
- Root user activity.
- Trail stopped or changed.
- Logging destination policy modified.
- IAM policy/trust/boundary changes.
- Access key creation.
- Security group exposure changes.
- KMS key policy or disable/delete scheduling.
- Disabling security services.
- Unusual data access patterns.

Use EventBridge rules, CloudWatch Logs metric filters or a SIEM. Design detections to avoid noisy alerts for approved automation. Alert on logging pipeline failure itself; an audit system that silently stops collecting is a critical incident.

## 10. Console lab: inspect event history

1. Open CloudTrail in a lab account.
2. Review Event history for a known recent management event.
3. Filter by event source and event name.
4. Open the event JSON and identify identity, time, Region, source IP and request parameters.
5. Compare a human console action with a role-based CLI action if available.
6. Inspect trail configuration and verify multi-Region settings.
7. Review data event selectors without enabling broad high-volume logging during the lab.

Event history is useful for recent management event lookup but is not equivalent to a fully configured long-term trail or all data-event collection.

## 11. CLI lab

```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=CreateAccessKey
aws cloudtrail describe-trails --include-shadow-trails
aws cloudtrail get-trail-status --name <trail-arn-or-name>
aws cloudtrail get-event-selectors --trail-name <trail-arn-or-name>
```

Inspect trail status, selectors and destination. Do not change or stop production trails during an investigation.

## 12. Terraform lab: multi-Region trail

This example creates a protected destination bucket and a multi-Region trail for management events. It is a baseline; organisation trails, data events, CloudWatch Logs integration and immutable retention require additional design.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = "us-east-1" }

data "aws_caller_identity" "current" {}
data "aws_region" "current" {}

resource "aws_s3_bucket" "trail" {
  bucket = var.bucket_name
}
variable "bucket_name" { type = string }

resource "aws_s3_bucket_public_access_block" "trail" {
  bucket                  = aws_s3_bucket.trail.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "trail" {
  bucket = aws_s3_bucket.trail.id
  versioning_configuration { status = "Enabled" }
}

resource "aws_s3_bucket_policy" "trail" {
  bucket = aws_s3_bucket.trail.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid = "AWSCloudTrailAclCheck"
        Effect = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action = "s3:GetBucketAcl"
        Resource = aws_s3_bucket.trail.arn
        Condition = { StringEquals = { "aws:SourceArn" = "arn:aws:cloudtrail:${data.aws_region.current.name}:${data.aws_caller_identity.current.account_id}:trail/org-lab-trail" } }
      },
      {
        Sid = "AWSCloudTrailWrite"
        Effect = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action = "s3:PutObject"
        Resource = "${aws_s3_bucket.trail.arn}/AWSLogs/${data.aws_caller_identity.current.account_id}/*"
        Condition = {
          StringEquals = {
            "s3:x-amz-acl" = "bucket-owner-full-control"
            "aws:SourceArn" = "arn:aws:cloudtrail:${data.aws_region.current.name}:${data.aws_caller_identity.current.account_id}:trail/org-lab-trail"
          }
        }
      }
    ]
  })
}

resource "aws_cloudtrail" "this" {
  name                          = "org-lab-trail"
  s3_bucket_name                = aws_s3_bucket.trail.id
  include_global_service_events = true
  is_multi_region_trail         = true
  enable_log_file_validation    = true
  depends_on = [aws_s3_bucket_policy.trail]
}
```

Check current CloudTrail S3 delivery policy requirements and provider schema before applying. For organisation-wide use, use the organisation trail pattern and account-aware bucket policy. Protect the trail and bucket from deletion through governance controls. This example is not execution-validated.

## 13. Production checklist

- Multi-Region trail and organisation coverage as required.
- Management events enabled.
- Data events scoped to sensitive resources.
- Dedicated log archive account.
- Bucket policy and encryption reviewed.
- Log file validation enabled.
- Retention and immutability requirements met.
- Trail configuration changes monitored.
- Delivery failures alerted.
- Queries and incident runbooks documented.
- Access to audit data is least privilege and itself audited.

## 14. Interview questions

**Management vs data events?** Management events record control-plane activity; data events record selected data-plane operations and can be high volume/costly.

**Does Event history equal a full audit trail?** No. It is useful for recent management events; long-term and data-event coverage requires deliberate trail/event data store configuration.

**Why centralise logs?** To reduce the ability of workload administrators to alter evidence and simplify cross-account investigations.

**What does log file validation do?** It supports integrity verification of delivered log files using digest files.

**How do you investigate an assumed role?** Inspect userIdentity session issuer, principal/session name, source identity and correlate STS events with downstream API calls.

## 15. Completion criteria

You can explain event categories and coverage, design a secure central trail, investigate role and resource changes, identify audit gaps and build a repeatable incident timeline.

## 16. Official references

- [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Event reference](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference.html)
- [Data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Organization trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
- [Log file integrity validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)
- [CloudTrail Lake](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake.html)
- [Terraform CloudTrail resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudtrail)
