# Amazon DynamoDB — Interview Questions and Answers

1. What is a partition key? — The primary distribution key used to locate items and distribute load.
2. What is a sort key? — An optional key that orders items within a partition-key value.
3. What is a GSI? — An alternate-key index with separate partitioning and capacity behavior.
4. What is an LSI? — An alternate sort-key index sharing the table partition key, defined at table creation.
5. Strong vs eventual consistency? — Strong reads reflect successful prior writes in supported table/LSI contexts; eventual reads may lag.
6. Can GSI reads be strongly consistent? — No, GSI reads are eventually consistent.
7. What causes hot partitions? — Skewed key distribution or a very high request rate for a small key range.
8. On-demand vs provisioned? — On-demand adapts to request volume; provisioned sets capacity with optional autoscaling.
9. What is adaptive capacity? — A mechanism that helps accommodate uneven access, not a replacement for sound key design.
10. Why avoid Scan? — It reads across items and can be expensive/slow; design Query access patterns instead.
11. What are conditional writes? — Writes that succeed only if an expression condition holds, useful for concurrency control.
12. What is optimistic locking? — Use a version/condition attribute to prevent overwriting concurrent updates.
13. What are transactions? — Atomic multi-item operations within DynamoDB transaction constraints.
14. What is TTL? — Asynchronous expiration based on an epoch timestamp attribute.
15. Does TTL delete exactly at expiry? — No; deletion is asynchronous and should not be used as a precise timer.
16. What is DynamoDB Streams? — Ordered change records per item key for downstream processing, with finite retention.
17. How avoid duplicate stream side effects? — Use idempotent consumers and durable event identifiers.
18. What are global tables? — Multi-Region replication for supported configurations with conflict and consistency semantics to understand.
19. What causes GSI throttling? — Index key skew or insufficient GSI write/read capacity relative to table traffic.
20. How encrypt DynamoDB? — Encryption at rest using selected KMS key options and IAM authorization for key use.
21. How design tenant isolation? — Key design plus IAM conditions/resource boundaries and application authorization.
22. What is DAX? — In-memory cache for DynamoDB read-heavy workloads with consistency trade-offs.
23. How monitor throttling? — CloudWatch metrics, consumed capacity, throttled requests and Contributor Insights where appropriate.
24. How backup a table? — On-demand backups, point-in-time recovery and export options depending on requirements.
25. What drives DynamoDB cost? — Reads/writes, item size, indexes, storage, backups, streams and data transfer.

## Senior-level discussion

Explain the request flow, identity, network path, encryption, availability model, quotas, failure semantics, observability and cost. Defend at least one alternative design and describe how you would validate it in a sandbox.
