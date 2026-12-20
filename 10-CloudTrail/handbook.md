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