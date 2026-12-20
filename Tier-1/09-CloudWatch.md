# Amazon CloudWatch: Observability Engineering Textbook

## 1. Observability and operations

CloudWatch is AWS's native monitoring and observability platform for metrics, logs, alarms, dashboards and related telemetry workflows. It helps answer whether infrastructure and applications are healthy, how they are behaving and when operators should act.

Monitoring is not simply collecting every metric. A useful observability design connects telemetry to service objectives, failure modes, ownership and response procedures. For a production service, define:
- What users experience: availability, latency and correctness.
- What the service depends on: compute, network, storage and downstream APIs.
- What can fail: saturation, throttling, errors, capacity and deployment regressions.
- What action an alert should trigger and who owns it.

## 2. Metrics

A metric is a time series identified by namespace, metric name and dimensions. A datapoint includes timestamp and value. AWS services publish service metrics; applications can publish custom metrics.

Dimensions are part of metric identity. Excessive or unbounded dimensions (for example, unique request IDs) create high cardinality and cost. Use dimensions that support aggregation and operational diagnosis: service, environment, cluster, namespace, workload and bounded status class.

### 2.1 Statistics and periods

Common statistics include Average, Sum, Minimum, Maximum and SampleCount. The correct statistic depends on meaning:
- Request count: Sum.
- Latency: percentile or distribution-aware statistics where available.
- CPU: Average or Maximum depending on risk.
- Queue depth: Maximum or Average depending on backlog behaviour.
- Errors: Sum or rate derived from count and request volume.

A period is the aggregation window. A five-minute average can hide a short severe spike. A one-minute alarm may react faster but can be noisier and more expensive depending on metric type and alarm configuration.

### 2.2 High-resolution and custom metrics

Some metrics support high-resolution publication and alarms. Use only when response time justifies the cost and signal volume. Custom metrics should have clear ownership, units, dimensions and retention requirements.

## 3. Logs

CloudWatch Logs stores log events in log streams within log groups. A log group is the natural unit for retention, access policy and subscription configuration. Define log groups explicitly where possible rather than relying on unmanaged defaults.

Important controls:
- Retention policy.
- Encryption and KMS key policy where required.
- Resource policy for service delivery.
- Subscription filters to downstream processors.
- Data protection and masking.
- Access control and audit.
- Cost monitoring for ingestion, storage and query.

Applications should emit structured logs with timestamp, severity, service, environment, trace/request ID and useful error context. Never log credentials, tokens, session cookies or sensitive payloads.

### 3.1 CloudWatch Agent

The CloudWatch Agent collects host metrics and logs from EC2 and supported environments. It needs installation, configuration and IAM permissions. Do not assume EC2 default metrics include guest memory or filesystem utilisation; install and configure an agent for those signals.

### 3.2 Logs Insights

CloudWatch Logs Insights queries help investigate events. A simple query:

```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 100
```

For JSON logs, parse and aggregate structured fields. Limit time ranges and selected log groups to avoid expensive broad scans. Save common incident queries and document their intended use.

## 4. Alarms

An alarm evaluates a metric or expression against a threshold or anomaly model over evaluation periods. Alarm states include OK, ALARM and INSUFFICIENT_DATA. Missing data treatment matters: a metric that stops publishing may be a telemetry failure, not a healthy service.

A good alarm:
- Represents user or system risk.
- Has a clear owner and runbook.
- Uses a threshold based on normal behaviour and objective.
- Avoids paging on harmless noise.
- Includes missing-data behaviour.
- Has tested notification/action delivery.
- Is reviewed after incidents.

Composite alarms combine multiple alarms and can reduce notification noise. They should not hide a critical failure behind an overly permissive expression.

## 5. SLI, SLO and alert design

An SLI is a measured indicator such as successful request ratio or latency. An SLO is a target over a time window. An SLA is an external commitment and may include consequences.

For a web service, examples:
- Availability SLI: successful valid requests / total valid requests.
- Latency SLI: fraction of requests below a defined latency threshold.
- Freshness SLI: fraction of data updates completed within a target interval.

Alert on user impact and fast burn of error budget rather than every low-level metric crossing. Infrastructure alerts remain useful for early warning, but should be connected to an actionable failure mode.

## 6. Dashboards and cross-account observability

Dashboards should answer operational questions quickly. Group widgets by service journey: traffic, errors, latency, saturation, dependencies and deployment events. Avoid dashboards with dozens of vanity metrics and no owner.

CloudWatch cross-account observability can centralise access to telemetry across accounts and Regions through supported monitoring arrangements. Design source/monitoring account roles and access boundaries deliberately. A central dashboard should not imply unrestricted data access.

## 7. Container and EKS observability

For Kubernetes, collect cluster/node/pod metrics, container logs, events and application traces. Decide how to handle cardinality, namespace ownership, log retention and multi-tenant access.

Monitor:
- Node readiness and pressure.
- Pending Pods and restart counts.
- Deployment availability and rollout status.
- CPU/memory requests and actual usage.
- PVC capacity and storage errors.
- CNI IP allocation and CoreDNS health.
- Ingress latency, 4xx/5xx and target health.
- Application golden signals.

CloudWatch Container Insights is one option; Prometheus/OpenTelemetry-based approaches may complement or replace parts of it. Avoid duplicate collection that doubles cost without operational value.

## 8. EventBridge, alarms and automation

CloudWatch alarms can invoke supported actions such as SNS notifications or Auto Scaling actions. EventBridge routes events from AWS services and applications to targets. Keep metric alarms and event-driven workflows conceptually distinct: a metric alarm evaluates time-series conditions; an event rule matches discrete events.

Automation should be safe, idempotent and bounded. A remediation that restarts an instance on every alarm can create a restart loop and destroy evidence. Prefer diagnosis, ticketing or controlled remediation with rate limits and audit.

## 9. Troubleshooting telemetry

**Metric missing:** Check namespace, Region, dimensions, publication permissions, agent status, endpoint connectivity and time range.

**Alarm stuck in INSUFFICIENT_DATA:** Check metric emission, period, evaluation periods and missing-data treatment.

**Logs absent:** Check agent configuration, log file path/permissions, execution role, log group/stream permissions, network and service resource policy.

**Logs Insights query slow/expensive:** Narrow time range and log groups, filter early and avoid scanning irrelevant streams.

**Alarm never fires:** Check statistic, period, threshold, comparison operator, datapoints-to-alarm, missing data and whether the metric has the expected dimensions.

## 10. Console lab: logs, alarm and dashboard

1. Open CloudWatch in a lab Region.
2. Create a log group named `/lab/application`.
3. Set a short retention period appropriate for the exercise.
4. Create a metric filter for a harmless test string such as `ERROR`.
5. Publish test log events using an authorised test source.
6. Inspect the generated metric.
7. Create an alarm with a low threshold for the lab metric.
8. Configure an SNS notification only if a test topic/subscription is available.
9. Create a dashboard with the metric and alarm.
10. Trigger the test condition and observe state transitions.

**Cleanup:** Delete the alarm, dashboard, metric filter, test log group and unused SNS resources. Check that no agent or service continues sending data.

## 11. CLI lab

```bash
aws logs describe-log-groups --log-group-name-prefix /lab/
aws logs describe-log-streams --log-group-name /lab/application
aws logs filter-log-events --log-group-name /lab/application --filter-pattern ERROR
aws cloudwatch list-metrics --namespace Lab/Application
aws cloudwatch describe-alarms
```

Use the intended Region and a role with read-only permissions. Avoid retrieving sensitive log messages into shared output.

## 12. Terraform lab: log group and alarm

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}
provider "aws" { region = "us-east-1" }

resource "aws_cloudwatch_log_group" "app" {
  name              = "/lab/application"
  retention_in_days = 7
}

resource "aws_cloudwatch_metric_alarm" "cpu" {
  alarm_name          = "lab-ec2-cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  treat_missing_data  = "notBreaching"

  dimensions = {
    InstanceId = var.instance_id
  }
}
variable "instance_id" { type = string }
```

This creates a log group and an EC2 CPU alarm for an existing instance. The example does not create the instance or an alarm action. Set the real instance ID, validate provider schema and inspect the plan. For production, define paging actions, ownership, runbook, missing-data behaviour, anomaly/noise controls and retention policy.

## 13. Cost and governance

CloudWatch costs can include metric ingestion, custom/high-resolution metrics, log ingestion/storage, Logs Insights query scans, alarms, dashboards, API requests and cross-account features. Control cost through retention, structured logging, sampling, metric cardinality, query discipline and ownership.

## 14. Interview questions

**Metrics vs logs?** Metrics are aggregated time series suited to alerting/trends; logs are event records suited to detailed investigation.

**Why can memory be missing from EC2 metrics?** Default EC2 metrics do not include guest OS memory; an agent or application telemetry is required.

**What does INSUFFICIENT_DATA mean?** The alarm lacks enough data to evaluate according to its configuration; it is not equivalent to healthy.

**Why avoid high-cardinality dimensions?** Each unique dimension combination can create additional time series and cost.

**How do you reduce alert fatigue?** Alert on actionable user/system risk, use SLO/error-budget context, composite alarms and runbooks, and tune after incidents.

## 15. Completion criteria

You can design metrics/logs/alarms around service objectives, diagnose missing telemetry, write useful Logs Insights queries, instrument EC2/EKS and control observability cost.

## 16. Official references

- [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/working_with_metrics.html)
- [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)
- [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [Terraform CloudWatch resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
