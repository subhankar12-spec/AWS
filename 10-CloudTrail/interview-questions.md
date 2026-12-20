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