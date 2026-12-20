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