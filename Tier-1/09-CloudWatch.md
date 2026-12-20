# Amazon CloudWatch — Observability Engineering Handbook

> Standalone guide to metrics, logs, alarms, dashboards, queries, cross-account monitoring and incident response.



---

# Consolidated source 1

# Amazon CloudWatch — Production Engineering Handbook

## 1. Observability model

CloudWatch collects and presents AWS and custom telemetry through metrics, logs, alarms, dashboards and related capabilities. Monitoring should answer: what is failing, who is affected, how severe is it, where is the bottleneck, and what action is safe?

Metrics are time-series measurements; logs are event records; traces show request paths across components. CloudWatch is not a replacement for application instrumentation or distributed tracing strategy.

## 2. Metrics and dimensions

A metric is identified by namespace, metric name and dimensions. Dimensions create distinct time series; adding high-cardinality dimensions can increase cost and make dashboards/alarms harder to manage. Standard AWS service metrics are published automatically for many services. Guest OS memory, disk, process and application metrics often require CloudWatch Agent or custom publishing.

Understand:
- Metric resolution and retention tiers.
- Period, statistic, unit and missing data.
- Standard versus high-resolution custom metrics.
- Dimensions and cardinality.
- Metric math and metric search.
- Percentiles and sample count.

Averages can hide tail latency. Use percentiles and distributions for latency-sensitive systems. Avoid treating missing data as zero without considering whether missing telemetry means no traffic, broken instrumentation or a failed service.

## 3. Logs and CloudWatch Agent

CloudWatch Logs organizes log groups, streams and events. Set retention explicitly; indefinite retention increases cost and risk. Use structured JSON logs with request IDs, trace IDs, service/environment and severity, while avoiding secrets and unnecessary personal data.

CloudWatch Agent can collect system metrics and logs from EC2/on-premises hosts. Configure least-privilege role, config distribution, log file rotation and agent health. Container environments may use supported agents/collectors or platform integrations.

Logs Insights supports querying and aggregating log data. Build queries for error rates, latency, deployment correlation and specific request IDs. Query cost and retention should be managed.

## 4. Alarms and actions

CloudWatch alarms evaluate metric conditions over periods and transition through OK, ALARM and INSUFFICIENT_DATA. Configure evaluation periods, datapoints-to-alarm, threshold, comparison, missing-data treatment and actions.

Alarm actions may notify SNS or trigger supported automation. Avoid alert storms by grouping related alarms and using composite alarms where useful. An alarm should have an owner, severity, runbook and clear action. A dashboard without actionable alerts is not an operational strategy.

Use anomaly detection for metrics with predictable patterns, but review model behavior and false positives. Use composite alarms to combine signals and reduce noise.

## 5. SLO-oriented monitoring

Monitor user-visible symptoms:
- Availability/error rate.
- Latency percentiles.
- Traffic/request rate.
- Saturation: CPU, memory, queue depth, connection pools, disk and throttling.

Define service-level indicators and objectives. Alert on burn rate or sustained user impact rather than every low-level metric fluctuation. Infrastructure metrics explain symptoms; application metrics reveal service health.

## 6. Dashboards and cross-account observability

Create dashboards around service ownership and operational questions: request health, dependencies, infrastructure saturation, deployment state and error breakdown. Cross-account observability can centralize monitoring across accounts using supported links and permissions; design account boundaries and access deliberately.

## 7. Container and EKS observability

Collect cluster/node/pod metrics, control-plane logs, container stdout/stderr, application metrics and traces. Correlate pod restart/OOM/scheduling events with node capacity, deployment and downstream errors. Metrics Server supports HPA resource metrics but is not a full historical monitoring platform.

## 8. EventBridge, alarms and automation

CloudWatch alarms are metric-state evaluation. EventBridge routes service events and scheduled events. They complement each other but are not interchangeable. Use automation actions with least privilege, idempotency, approval and blast-radius controls. Avoid automatically terminating or modifying production resources based on one noisy signal.

## 9. Troubleshooting telemetry

If metrics are missing:
- Confirm namespace/dimensions/Region/account.
- Verify agent/SDK and IAM permissions.
- Check network endpoint path and time synchronization.
- Check metric filters and publication errors.
- Confirm expected period/resolution and dashboard query.

If logs are missing:
- Check agent/collector status and config.
- Verify log group/stream and PutLogEvents/CreateLogStream permissions.
- Inspect file path, rotation, encoding and timestamp.
- Check retention, filters and subscription delivery.

If alarms do not fire:
- Inspect metric and exact dimensions.
- Check period/evaluation/datapoints.
- Check missing-data treatment and alarm state history.
- Validate threshold direction, unit and action configuration.

## 10. Security, retention and cost

Use separate roles for telemetry publishing and administration. Encrypt log groups where required, restrict read access and protect audit/security logs from deletion. Retention should reflect incident, compliance and cost requirements.

Cost drivers include custom metric count/cardinality, high-resolution metrics, log ingestion/storage, Logs Insights scans, dashboards, alarms, agent volume and cross-account transfer/observability. Filter noisy logs at source while preserving security evidence.

## 11. Production checklist

- Service-level metrics and SLOs defined.
- High-cardinality dimensions avoided.
- Memory/disk/application metrics collected.
- Structured logs with correlation IDs.
- Retention and encryption configured.
- Alarms have owners/runbooks and tested actions.
- Missing-data behavior intentional.
- Dashboards answer operational questions.
- Cross-account access is least privilege.
- Telemetry pipeline itself is monitored.
- Cost and ingestion volume reviewed.

## Official references
- [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
- [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)


---

# Consolidated source 2

# Amazon CloudWatch — Interview Questions and Answers

1. **What is CloudWatch?** AWS observability service for metrics, logs, alarms and dashboards.
2. **Metric versus log?** Metric is a time-series measurement; log is an event record with context.
3. **What is a namespace?** Logical container grouping metrics.
4. **What are dimensions?** Name/value attributes that identify a metric time series.
5. **Why avoid high cardinality?** It multiplies unique time series and increases cost/complexity.
6. **Why is memory not a default EC2 metric?** Guest OS memory requires an agent/custom telemetry.
7. **What is CloudWatch Agent?** Agent collecting host metrics/logs and publishing them to AWS.
8. **What is metric resolution?** Granularity of metric data points; high-resolution metrics have finer periods and can cost more.
9. **What is a statistic?** Aggregation such as Average, Sum, Minimum, Maximum or SampleCount over a period.
10. **Why use p95/p99 latency?** Average can hide slow tail requests.
11. **What are alarm states?** OK, ALARM and INSUFFICIENT_DATA.
12. **What is datapoints-to-alarm?** Number of breaching datapoints within evaluation window needed to alarm.
13. **How does missing data affect alarms?** Configured treatment can mark missing as missing/breaching/not breaching/ignore; choose intentionally.
14. **What is composite alarm?** Alarm combining states of other alarms to reduce noise or express correlated conditions.
15. **What is anomaly detection?** Statistical band/model for expected metric behavior; still requires tuning and validation.
16. **What is Logs Insights?** Query engine for analyzing CloudWatch log events.
17. **How do you reduce log cost?** Filter unnecessary volume, set retention, use appropriate destinations and query efficiently.
18. **Why structured logs?** Consistent fields improve filtering, correlation and automation.
19. **How do you correlate logs?** Request/trace IDs, timestamps, service/environment and deployment metadata.
20. **What is metric math?** Derived metrics computed from existing metrics, useful for ratios and composite signals.
21. **What is an SLI?** Quantitative measure of service behavior such as successful request rate or latency.
22. **What is an SLO?** Target for an SLI over a defined window.
23. **Why alert on symptoms?** User-impact signals are more actionable than isolated infrastructure fluctuations.
24. **CloudWatch versus EventBridge?** CloudWatch alarms evaluate metric conditions; EventBridge routes events/schedules.
25. **Why are logs missing?** Agent/collector config, IAM, endpoint, path/rotation, stream or timestamp issue.
26. **Why are metrics missing?** Wrong dimensions/Region, agent/SDK failure, IAM/network or unsupported metric.
27. **Why did alarm not trigger?** Wrong metric dimensions/period/statistic, missing-data treatment, threshold or evaluation configuration.
28. **How to monitor EKS?** Control-plane logs, node/pod metrics, application metrics, events, traces and log correlation.
29. **How to secure log groups?** Least-privilege access, encryption, retention, protected audit destinations and deletion alerts.
30. **Design production monitoring.** Define SLOs, instrument golden signals, structured logs/traces, dashboards, actionable alarms, runbooks and telemetry cost controls.


---

# Consolidated source 3

# CloudWatch — Production Scenarios and Hands-on Labs

## Scenarios
1. **CPU alarm never fires:** Verify namespace, dimensions, period, statistic, threshold, evaluation and missing-data treatment.
2. **Memory alert missing:** Confirm agent config, role, namespace and metric publication.
3. **Log bill spikes:** Identify noisy streams and high-volume services, set retention, filter safe noise and preserve audit/security events.
4. **Alarm storm during dependency outage:** Use composite symptom alarms, deduplication, ownership and dependency context.
5. **Dashboard shows no data after deployment:** Check dimensions changed, Region/account, metric name and telemetry permissions.
6. **Logs arrive late/out of order:** Inspect agent buffering, timestamp parsing, network and ingestion delay; don't assume event time equals arrival time.
7. **High average latency not visible but users complain:** Examine p95/p99, error rates, queue depth and traces.
8. **Automated alarm action worsens outage:** Add approval/guardrails, idempotency, circuit breaker and runbook validation.

## Labs
CloudWatch metrics, logs, dashboards, alarms and queries may incur charges. Use short retention and delete test alarms/dashboards/log groups.

### Lab A — Inspect metrics and alarms
```bash
aws cloudwatch list-metrics --namespace AWS/EC2
aws cloudwatch describe-alarms
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --start-time "$START" --end-time "$END" --period 300 --statistics Average
```

### Lab B — Alarm design
For a service, define error-rate and p95-latency signals, threshold/window, missing-data behavior, severity, owner and runbook. Explain false positive/negative trade-offs.

### Lab C — Logs Insights
Write queries to count errors by service, find one request ID and calculate latency distribution. Avoid scanning unnecessary time ranges.

### Lab D — Agent architecture
Draw EC2/host → CloudWatch Agent → IAM role → Logs/Metrics endpoint. Identify private endpoint/NAT, config distribution and agent-health monitoring.

Completion: design actionable monitoring, troubleshoot missing telemetry and reason about retention/cardinality cost.



---

# Deep engineering extension

## Observability model: metrics, logs, traces and events

CloudWatch provides several observability primitives that answer different questions:
- **Metrics:** numerical time series for trends, thresholds and alerting.
- **Logs:** event records for detailed diagnosis and audit.
- **Alarms:** stateful evaluation of metric conditions and actions.
- **Dashboards:** operational views across services/accounts/Regions.
- **Logs Insights:** query and aggregate log events.
- **Embedded Metric Format:** application logs that CloudWatch can extract into metrics.
- **ServiceLens/X-Ray integrations:** correlate service maps and traces where configured.

Metrics show that something changed; logs and traces help explain why. No single dashboard replaces an incident investigation.

## Metric design

Understand namespace, metric name, dimensions, unit, timestamp, period, statistic and resolution. A metric with different dimensions is a different time series. Avoid unbounded/high-cardinality dimensions such as request IDs or user IDs; they increase cost and make dashboards/alarms harder to manage.

Choose statistics based on meaning: Average can hide tail latency; p95/p99 better represent tail behavior when the metric supports percentiles and sample volume is adequate. Sum is appropriate for counts; rate calculations require correct period normalization.

## Alarm engineering

An alarm evaluates a metric over periods using a threshold and datapoints-to-alarm/evaluation-period configuration. Missing data treatment must reflect the signal: missing telemetry can mean healthy, unhealthy or unknown depending on the system.

Use composite alarms to reduce alert noise by combining lower-level signals. Route actionable alarms to the correct response path and include runbook links. Avoid alerting on every metric threshold without severity, ownership and remediation.

## Logs architecture and retention

Choose log groups, streams, retention, encryption, access controls and subscription destinations deliberately. Applications should emit structured logs with timestamp, severity, service, environment, request/correlation ID and error context, while excluding secrets and sensitive personal data.

Retention is not the same as archive. For long-term compliance, export or stream to a durable destination with appropriate immutability and access controls. Cross-account observability and centralized log accounts require resource policies and carefully scoped permissions.

## Logs Insights investigation patterns

Use queries to answer a specific incident question:
- Count errors by service and time bucket.
- Find top exception types.
- Correlate a request/correlation ID across components.
- Identify latency outliers.
- Compare deployment versions before and after an incident.

Limit query time ranges and scanned bytes. Use field extraction and structured JSON rather than relying on fragile free-text parsing.

## Metric filters and custom metrics

Metric filters transform matching log events into metrics. They are useful for counters and error signals but do not replace native application metrics. Validate filter patterns against representative log records and avoid double-counting retries. Embedded Metric Format can reduce application-side metric API calls but still creates metric series and associated costs.

## Cross-account observability and governance

For multi-account operations, decide which accounts own telemetry, how source accounts link to monitoring accounts, and which principals can query logs/metrics. Separate production log administration from application deployment roles. Protect log groups and alarms from accidental deletion by the workloads they monitor.

## Cost and retention controls

Cost drivers include metric count/cardinality, custom metric resolution, API requests, log ingestion, storage, Insights scanned bytes, dashboards, alarms and cross-account/Region data transfer. Use retention periods that match operational/compliance requirements. Sample verbose logs and avoid high-cardinality metric dimensions.

## Incident runbook

1. Establish incident start time, affected service/account/Region and user impact.
2. Check dashboards for golden signals: latency, traffic, errors and saturation.
3. Compare metrics before/after recent deployment or infrastructure change.
4. Inspect alarm state history and missing-data behavior.
5. Query structured logs over a narrow time window.
6. Correlate request IDs and traces across dependencies.
7. Check telemetry pipeline health; missing logs can be an observability failure.
8. Identify whether symptom is service, dependency, capacity or network related.
9. Record mitigation and verify recovery using user-facing metrics.
10. Update alarm thresholds, runbooks and dashboards after post-incident review.

## Terraform engineering notes

Manage log groups and retention explicitly; create metric filters, alarms, dashboards, subscription filters and resource policies as code. Avoid creating duplicate log groups that conflict with service-managed naming. Review alarm actions and SNS permissions. Protect critical audit/production log groups against deletion and use separate roles for log administration.

## Production readiness checklist

- [ ] Golden signals exist for critical services and dependencies.
- [ ] Metrics have bounded dimensions and meaningful units/statistics.
- [ ] Alarms are actionable, owned and linked to runbooks.
- [ ] Missing-data behavior is intentional.
- [ ] Logs are structured, redacted and access-controlled.
- [ ] Retention and long-term archive meet policy requirements.
- [ ] Logs Insights queries are saved for common incidents.
- [ ] Cross-account monitoring boundaries are defined.
- [ ] Telemetry pipeline health is monitored.
- [ ] Cost from ingestion, cardinality and query scanning is reviewed.

## Official references

- [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
- [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
- [Metric filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)



---

# Advanced engineering deep dive — observability design, telemetry pipelines and alert operations

## 14. Observability is more than collecting metrics

A production observability design should help an engineer answer: what is failing, who is affected, when did it start, which dependency is responsible, and what action is safe? Metrics, logs, traces and events provide different evidence. A dashboard full of graphs is not an observability strategy unless signals are actionable and tied to service objectives.

Use the three common signal types:
- Metrics: numerical measurements over time, useful for trends, alerting and capacity.
- Logs: event records with contextual detail, useful for diagnosis and audit.
- Traces: correlated spans across service boundaries, useful for latency and dependency analysis.

CloudWatch provides metrics, alarms, Logs, dashboards, events integrations and related capabilities. Application instrumentation and telemetry design remain the team's responsibility.

## 15. Metrics: dimensions, resolution and cardinality

A metric is identified by namespace, metric name and dimensions. Dimensions create distinct time series. Adding unbounded dimensions such as request ID, user ID or arbitrary URL can create excessive cardinality and cost. Use dimensions that support operational grouping: service, environment, cluster, operation or bounded result class.

Understand:
- Standard versus high-resolution custom metrics.
- Metric period and statistic.
- Sample count, sum, minimum, maximum and average.
- Percentiles where supported and meaningful.
- Missing data behavior.
- Metric math and metric-math alarms.
- Embedded Metric Format for publishing metrics through logs.
- Retention and resolution behavior.

Average latency can hide tail latency. For user-facing services, p95/p99 latency, error rate and saturation are often more useful than mean alone. Ensure the metric population is large enough for percentiles to be meaningful.

## 16. Alarm design and incident signal quality

An alarm has a metric or expression, period, evaluation periods, datapoints-to-alarm, threshold, comparison operator, missing-data treatment and actions. Alarm state can be OK, ALARM or INSUFFICIENT_DATA. INSUFFICIENT_DATA is not the same as healthy.

A good alarm should:
- Represent user impact or a leading indicator of likely impact.
- Have an owner and documented response.
- Avoid paging on noisy symptoms without actionable steps.
- Use missing-data behavior appropriate to the metric.
- Include a runbook link and severity.
- Be tested by deliberately triggering the condition in a safe environment.

Composite alarms combine multiple alarms and can reduce noisy paging. They can also hide an incident if the logic is too restrictive. Use them to represent a meaningful condition, not to suppress every alert.

Alarm actions may notify SNS or integrate with incident systems. Verify permissions and delivery, and do not assume that creating an alarm proves the notification path works.

## 17. Logs architecture and ingestion

CloudWatch Logs organizes log groups and streams. Log groups define retention, encryption and access boundaries; streams commonly represent individual sources such as instances or containers. Define naming, retention and ownership before enabling broad ingestion.

Operational concerns:
- Ingestion volume and cost.
- Retention and archival requirements.
- Sensitive-data redaction before ingestion.
- Structured JSON logging and consistent timestamps.
- Multiline handling.
- Agent configuration and buffering.
- Cross-account centralization.
- KMS encryption and key access.
- Query performance and field discovery.
- Subscription filters and downstream delivery failures.

Never log credentials, tokens, payment data or unnecessary personal information. Redaction after ingestion does not undo exposure already written to the log service.

## 18. CloudWatch Agent and host telemetry

EC2 default metrics do not include every guest-level metric. The CloudWatch Agent can collect memory, disk, swap, process and log data. Its configuration should be version-controlled and deployed consistently through Systems Manager or image/configuration automation.

Agent failures can be caused by missing IAM permissions, bad JSON configuration, proxy/DNS issues, endpoint connectivity, disk pressure or incompatible package versions. Monitor the agent itself and verify metrics arrive with expected dimensions and units.

For EKS, use an appropriate container observability pipeline and understand the cost of per-container/per-pod dimensions. Avoid unbounded labels in metrics. Centralize cluster and application logs with retention and access controls.

## 19. Logs Insights and query engineering

CloudWatch Logs Insights is useful for interactive investigation and operational queries. Start with a narrow time window and log group selection. Filter early, parse structured fields, aggregate by bounded dimensions and sort by meaningful counts or timestamps.

A useful incident query should answer one question, such as which target returned 5xx or which dependency call exceeded a latency threshold. Avoid expensive broad queries across years of logs during an incident. Create saved queries for recurring runbooks and use metric filters only when a stable count/metric is needed.

## 20. Dashboards and service-level objectives

Dashboards should be organized around service health and user journeys, not simply around AWS service names. A useful service dashboard includes traffic, errors, latency, saturation, dependency health, capacity, deployment markers and alarms.

SLOs define reliability targets over a time window. Error budgets help balance release velocity and reliability work. CloudWatch does not automatically create a meaningful SLO; teams must define good events, total events, latency thresholds and measurement boundaries.

For a web service, consider request success ratio and latency objectives. For queue processing, consider message age, processing success and backlog. For scheduled jobs, consider completion by deadline and missed-run detection.

## 21. Cross-account observability and governance

Large environments need centralized visibility without granting every operator broad access to every account. CloudWatch cross-account observability can link monitoring accounts and source accounts for supported telemetry. Define which teams can view, query and create alarms across boundaries.

Separate production telemetry access from production write permissions. Log groups may contain sensitive application data; read access can be as sensitive as infrastructure administration. Retention, KMS key policy, export and subscription roles should follow data classification.

## 22. Cost and scaling

Cost drivers include metric count and resolution, API requests, dashboard features, alarm count, log ingestion, storage, Logs Insights queries, subscriptions and data transfer. High-cardinality custom metrics and verbose debug logging are common sources of unexpected spend.

Set retention by data value and compliance requirements. Use sampling for high-volume diagnostic events where acceptable, but do not sample away the only evidence needed for security or billing. Review metric namespaces and log groups periodically for orphaned telemetry.

## 23. Operational runbooks

### Runbook — alarm does not trigger during an incident
1. Confirm the metric exists in the expected Region, namespace and dimensions.
2. Check period, statistic, threshold and evaluation settings.
3. Inspect missing-data treatment and alarm state history.
4. Verify the metric's unit and aggregation.
5. Confirm the workload publishes data at the expected interval.
6. Test alarm actions and downstream notification delivery.
7. Add a controlled alarm test and document the expected behavior.

### Runbook — memory alarm is unavailable for EC2
1. Confirm CloudWatch Agent is installed and running.
2. Check agent configuration and logs.
3. Verify instance role permissions and endpoint connectivity.
4. Confirm metric namespace, dimensions and units.
5. Verify the dashboard/alarm references the exact emitted metric.
6. Add agent health monitoring to prevent silent telemetry gaps.

### Runbook — log ingestion cost spikes
1. Identify log groups with highest ingestion and storage.
2. Compare volume by source, stream and time.
3. Check recent debug-level deployments and repeated exception loops.
4. Review multiline parsing and duplicate collection.
5. Apply safe log-level or filtering changes.
6. Reassess retention, sampling and subscription destinations.
7. Preserve security/audit events required by policy.

### Runbook — Logs Insights query is slow or expensive
1. Narrow time range and log groups.
2. Filter early on selective fields.
3. Avoid parsing every event when structured JSON is available.
4. Reduce broad aggregation dimensions.
5. Reuse saved queries and schedule only necessary analytics.
6. Consider exporting long-term analytical data to an appropriate data platform.

## 24. Terraform and CLI lab acceptance criteria

A complete lab should publish a custom application metric, create a log group with explicit retention and encryption choices, configure an alarm and SNS action, and build a dashboard with traffic/error/latency signals. Demonstrate both OK and ALARM transitions and verify notification delivery. For host telemetry, deploy the CloudWatch Agent and prove memory/disk metrics arrive.

Terraform should explicitly manage log groups, retention, KMS association where required, metric alarms, dashboards and notification permissions. Avoid hardcoding sensitive log content or broad SNS publish permissions. Verify metric dimensions and alarm state after apply; terraform validate alone does not validate that the application emits the expected metric.

## 25. Senior-level design questions

- Why can average latency remain healthy while users experience severe tail latency?
- How do you choose dimensions without creating unbounded cardinality?
- When should an alarm treat missing data as breaching?
- How would you design observability for a multi-account EKS platform?
- How do you prevent logs from becoming a sensitive-data leak?
- How would you use SLOs and error budgets to influence deployment policy?
- How do you diagnose a silent CloudWatch Agent failure?
- How do you control telemetry cost without losing critical evidence?


## 26. Guided AWS Console lab — log group, metric alarm and dashboard

**Objective:** Create a log group with explicit retention, publish a test metric, configure an alarm and verify the notification path.

**Cost warning:** Log ingestion, storage, custom metrics, alarms, dashboards and SNS delivery may incur charges. Use a short retention period and remove lab telemetry after testing.

### Console procedure
1. Open **CloudWatch → Logs → Log groups → Create log group**. Name it /tier1/lab/application. Set retention to 7 days. If testing KMS encryption, select a dedicated lab key and verify its key policy permits CloudWatch Logs use.
2. Publish a harmless test log event using the console or CLI. Use structured JSON fields such as timestamp, level, service and status. Do not include credentials or personal data.
3. Open **CloudWatch → Metrics** and locate the namespace/metric you intend to alarm on. If using a custom metric, publish a bounded dimension set such as Environment=lab; do not use request IDs as dimensions.
4. Create an SNS topic and a subscription to an address you control. Confirm the subscription before relying on alarm notifications.
5. Create a metric alarm with a clear threshold, period and evaluation count. Choose missing-data treatment deliberately. Configure SNS as the alarm action.
6. Create a dashboard with a widget for the test metric and a widget for the alarm state.
7. Trigger the alarm using a controlled metric value or a safe test threshold. Observe ALARM and OK transitions and confirm notification delivery.
8. Open Logs Insights, select the test log group and run a bounded query over the recent time range.

### Validation
- Confirm log events arrive and retention is set.
- Confirm metric namespace, name, dimensions and unit.
- Confirm alarm state transitions and SNS subscription delivery.
- Confirm dashboard references the intended metric.
- Confirm the Logs Insights query returns the expected test event.

### Cleanup
Delete dashboard, alarm, SNS subscription/topic, log group and custom metric test resources. If KMS was used, verify no other log group depends on the key before scheduling deletion.


## 27. Terraform lab — log group, metric alarm and dashboard

This example creates a retained log group, SNS topic, alarm on an AWS-managed EC2 metric and a simple dashboard. The EC2 metric is used to keep the lab self-contained; a real service should alarm on meaningful application-level signals.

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
variable "notification_email" {
  type        = string
  description = "Email address controlled by the lab operator"
}
resource "aws_cloudwatch_log_group" "application" {
  name              = "/tier1/lab/application"
  retention_in_days = 7
  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}
resource "aws_sns_topic" "alarms" {
  name = "tier1-lab-alarms"
}
resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alarms.arn
  protocol  = "email"
  endpoint  = var.notification_email
}
resource "aws_cloudwatch_metric_alarm" "ec2_cpu" {
  alarm_name          = "tier1-lab-ec2-cpu"
  alarm_description   = "Learning alarm; replace with service SLO signals in production"
  namespace           = "AWS/EC2"
  metric_name         = "CPUUtilization"
  statistic           = "Average"
  period              = 300
  evaluation_periods  = 2
  threshold           = 80
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  dimensions = {
    InstanceId = "i-0123456789abcdef0"
  }
  alarm_actions = [aws_sns_topic.alarms.arn]
}
resource "aws_cloudwatch_dashboard" "lab" {
  dashboard_name = "tier1-lab"
  dashboard_body = jsonencode({
    widgets = [{
      type   = "metric"
      x      = 0
      y      = 0
      width  = 12
      height = 6
      properties = {
        metrics = [["AWS/EC2", "CPUUtilization", "InstanceId", "i-0123456789abcdef0"]]
        period  = 300
        stat    = "Average"
        region  = var.region
        title   = "Lab EC2 CPU"
      }
    }]
  })
}
output "log_group_name" {
  value = aws_cloudwatch_log_group.application.name
}
output "alarm_arn" {
  value = aws_cloudwatch_metric_alarm.ec2_cpu.arn
}
~~~

Replace the example instance ID with a real disposable instance ID before apply. Confirm the SNS email subscription manually. The example does not create an EC2 instance or publish a custom metric; it demonstrates CloudWatch resource wiring only.

### Verify and clean up

Check the log group retention, alarm configuration, alarm state history, SNS subscription confirmation and dashboard. Run terraform destroy after the exercise. Delete test logs if retention policy and audit requirements permit.
