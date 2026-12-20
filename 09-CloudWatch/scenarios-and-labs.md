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