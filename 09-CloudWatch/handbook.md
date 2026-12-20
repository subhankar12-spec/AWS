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