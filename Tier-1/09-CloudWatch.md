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

