# Amazon DynamoDB — Complete DevOps Engineering Guide

> **Outcome:** Design single-table or multi-table access patterns, understand partitioning and indexes, select capacity modes, build secure tables and indexes in the Console and Terraform, operate streams/backups/TTL, and reason about consistency, throttling and cost in interviews.

## 1. What DynamoDB is

DynamoDB is a fully managed, serverless key-value and document database. It is designed for predictable low-latency access at scale when data is modeled around known access patterns. It is not a relational database: you do not generally normalize entities and then join them at query time. Instead, design keys and indexes to support the queries the application must perform.

Core concepts:
- **Table:** collection of items.
- **Item:** record; attributes can vary between items.
- **Primary key:** partition key alone or partition key plus sort key.
- **Partition key:** distributes data and request load.
- **Sort key:** orders related items within a partition-key value.
- **Query:** efficient key-based retrieval.
- **Scan:** reads across a table or index; expensive at scale.
- **GSI:** global secondary index with its own partition/sort key.
- **LSI:** local secondary index sharing the table partition key, with alternate sort key; must be created at table creation.
- **Capacity mode:** provisioned or on-demand.
- **DynamoDB Streams:** ordered change records per item key within stream semantics.
- **TTL:** asynchronous expiration based on a designated timestamp attribute.
- **PITR:** continuous backups for point-in-time restore.

## 2. Key design and access patterns

Before creating a table, list every required access pattern:
1. Get a customer by customer ID.
2. List orders for a customer newest first.
3. Get an order by order ID.
4. Find orders by status and date.
5. Retrieve a customer profile and related entities.

Then design keys and indexes. Example single-table pattern:

| Entity | PK | SK |
|---|---|---|
| Customer | `CUSTOMER#123` | `PROFILE` |
| Order | `CUSTOMER#123` | `ORDER#2026-12-20#9001` |
| Address | `CUSTOMER#123` | `ADDRESS#HOME` |

A query on PK can return a customer's profile and orders; a sort-key prefix can filter a subset. For alternate query patterns, add a GSI such as `GSI1PK=STATUS#OPEN`, `GSI1SK=2026-12-20#ORDER#9001`.

**Hot partition:** too much traffic or data concentrates on one partition-key value. A monotonically increasing key or one global status key can become hot. Use high-cardinality partition keys, write sharding where justified, and load tests with realistic key distributions.

Avoid using Scan for normal application request paths. FilterExpression is applied after items are read and does not make a broad scan cheap. Query using partition key and sort-key conditions; project only attributes needed.

## 3. Read consistency and transactions

- Eventually consistent reads are the default for many read operations and are lower cost in read capacity terms.
- Strongly consistent reads are available for tables and LSIs, but not GSIs or Streams; understand feature-specific constraints.
- Global tables provide multi-Region replication with their own consistency/conflict semantics. Do not assume a globally replicated table behaves like a single synchronous relational primary.
- Transactions provide ACID guarantees for supported transactional operations within documented limits; they cost more and have item/size/action limits.
- Conditional writes support optimistic concurrency and prevent lost updates.

For optimistic locking, store a version attribute and condition updates on the expected version. For idempotency, use a deterministic request key and conditional put/update to prevent duplicate business operations.

## 4. Capacity, scaling and throttling

**On-demand mode:** DynamoDB manages capacity based on workload, useful for variable/unpredictable traffic. It still has quotas and scaling behavior; sudden traffic patterns and hot keys can throttle.

**Provisioned mode:** set read/write capacity units and optionally Application Auto Scaling. Useful for predictable traffic and cost control when utilization is understood.

Understand read/write request units, item size, strongly consistent vs eventually consistent reads, transactional multipliers, index write amplification and burst/adaptive capacity behavior. A GSI consumes capacity separately in provisioned mode and can throttle writes to the base table if its capacity is insufficient.

Throttling signals include consumed capacity, throttled requests, system errors and key-range throttling metrics. Use exponential backoff with jitter, but do not use retries to conceal poor partition-key design.

## 5. Indexes

**GSI:** alternate partition/sort key; can be added after table creation; separate capacity in provisioned mode; eventually consistent reads. Project only needed attributes to control storage and write amplification.

**LSI:** same partition key as table, alternate sort key; created at table creation and has item-collection constraints. Strongly consistent reads are supported.

An index is not free: it consumes storage and write capacity and can add latency to index propagation. Avoid creating speculative indexes.

## 6. Streams, Lambda and event-driven patterns

DynamoDB Streams captures item-level modifications for a limited retention window. Lambda event source mappings poll the stream and invoke functions in batches. Understand shard parallelism, ordering guarantees by item key, retries, bisect batch on error, partial batch response support and duplicate processing.

A stream consumer should:
- Be idempotent.
- Handle retries and poison records.
- Keep processing time bounded.
- Monitor iterator age and errors.
- Avoid assuming global ordering across all table changes.
- Persist external side effects safely.

Streams are not a long-term event archive. For durable event history, send events to a durable downstream store/stream as part of an explicit architecture.

## 7. Backup, restore, TTL and global tables

- **PITR:** point-in-time recovery over the configured window; restore creates a new table.
- **On-demand backup:** durable snapshot independent of PITR window.
- **TTL:** asynchronously deletes expired items; do not rely on exact-time deletion for authorization or billing cutoffs.
- **Global tables:** multi-Region replication for availability/latency/DR; design conflict behavior and Region failover.
- **Export to S3:** useful for analytics/data lake workflows without consuming table read capacity in the same way as scans.

A restore plan includes table/index configuration, IAM, streams, alarms, TTL, autoscaling, encryption and application cutover—not just item data.

## 8. Security

- IAM controls API access; use table/index ARN-scoped permissions.
- Fine-grained access control can restrict access by partition key/leading keys where suitable.
- Encrypt data at rest with AWS-owned, AWS-managed or customer-managed KMS keys according to governance needs.
- Customer-managed KMS keys add key-policy and availability dependencies.
- Use VPC endpoints for private connectivity from VPC workloads to DynamoDB; endpoint policies can add a further control.
- Avoid logging sensitive item contents. Use CloudTrail data events where appropriate for audit requirements and understand associated costs.
- Separate application roles by table and operation; do not give every Lambda `dynamodb:*`.

## 9. Console lab: table, GSI, TTL and PITR

1. Open **DynamoDB → Tables → Create table**.
2. Table name: `OrdersLab`; partition key `PK` (String); sort key `SK` (String).
3. Select On-demand capacity for a beginner lab with uncertain traffic.
4. Enable encryption; choose a key consistent with your learning objective.
5. Create the table and wait for Active.
6. Open **Explore table items** and add items such as `PK=CUSTOMER#1, SK=ORDER#2026-12-20#1001` with attributes `status`, `total`, `createdAt`.
7. Query using partition key `CUSTOMER#1`; compare Query with Scan and inspect consumed capacity.
8. Add a GSI: partition key `GSI1PK`, sort key `GSI1SK`; populate these attributes on test items and query by status/date.
9. Enable point-in-time recovery from the Backups tab.
10. Configure TTL using a numeric epoch-seconds attribute such as `expiresAt`. Remember expiration is asynchronous.
11. Review CloudWatch metrics and table/index capacity.
12. Delete the disposable table when finished; ensure any backups/exports are also cleaned up if no longer needed.

## 10. Terraform lab: encrypted table with GSI, PITR and TTL

```hcl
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
  region = var.aws_region
}

variable "aws_region" { type = string }

resource "aws_dynamodb_table" "orders" {
  name         = "orders-lab"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "PK"
  range_key    = "SK"

  attribute {
    name = "PK"
    type = "S"
  }
  attribute {
    name = "SK"
    type = "S"
  }
  attribute {
    name = "GSI1PK"
    type = "S"
  }
  attribute {
    name = "GSI1SK"
    type = "S"
  }

  global_secondary_index {
    name            = "GSI1"
    hash_key        = "GSI1PK"
    range_key       = "GSI1SK"
    projection_type = "INCLUDE"
    non_key_attributes = ["status", "total"]
  }

  point_in_time_recovery {
    enabled = true
  }

  ttl {
    attribute_name = "expiresAt"
    enabled        = true
  }

  server_side_encryption {
    enabled = true
  }

  tags = {
    Environment = "lab"
    ManagedBy   = "Terraform"
  }
}

output "table_name" {
  value = aws_dynamodb_table.orders.name
}
output "table_arn" {
  value = aws_dynamodb_table.orders.arn
}
```

Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; inspect the table and GSI in the console. Add a test item with the GSI attributes, query it, then destroy the table. For production, define deletion protection, customer-managed key policy if required, alarms, backup retention, stream configuration and autoscaling if using provisioned capacity.

## 11. CLI and SDK operations

```bash
aws dynamodb describe-table --table-name orders-lab
aws dynamodb describe-continuous-backups --table-name orders-lab
aws dynamodb describe-time-to-live --table-name orders-lab
aws dynamodb list-backups --table-name orders-lab
aws dynamodb query --table-name orders-lab \
  --key-condition-expression "PK = :pk" \
  --expression-attribute-values '{":pk":{"S":"CUSTOMER#1"}}'
```

Prefer Query with key conditions. Use `--return-consumed-capacity TOTAL` during controlled tests to understand read/write usage. Do not put production item data or secrets in shell history.

## 12. Monitoring and troubleshooting

Monitor:
- ConsumedRead/WriteCapacityUnits and provisioned utilization when relevant.
- Read/WriteThrottleEvents and throttled requests.
- SystemErrors and user errors.
- SuccessfulRequestLatency.
- ConditionalCheckFailedRequests.
- GSI consumed capacity and throttling.
- Stream IteratorAgeMilliseconds and Lambda errors/throttles.
- Table/index size and backup status.

| Symptom | Likely cause | Investigation |
|---|---|---|
| Provisioned throughput exceeded | Capacity too low or hot key | Inspect key distribution, consumed capacity and throttles. |
| GSI throttles writes | GSI capacity/partition hot spot | Inspect index utilization and GSI key distribution. |
| Query unexpectedly expensive | Wrong key design or broad filter | Check key condition, item size and consumed capacity. |
| Duplicate downstream event | At-least-once processing/retry | Add idempotency key and conditional side effect. |
| Stale read | Eventually consistent read or replica propagation | Select consistency supported by access path; redesign if required. |
| TTL item remains | TTL deletion is asynchronous | Treat expiry attribute in application logic; do not expect immediate removal. |
| AccessDenied | IAM, endpoint policy, KMS key policy | Evaluate principal, table/index ARN and endpoint path. |

## 13. Cost model and design trade-offs

Cost includes read/write request units or on-demand request pricing, storage, backups/PITR, Streams, exports, restore, global-table replication and data transfer. GSIs add storage and write costs. Item size and access pattern strongly influence cost.

Trade-offs:
- Single-table design can reduce request fan-out but increases modeling complexity.
- More GSIs simplify reads but increase write/storage cost.
- On-demand reduces capacity planning but may cost more for stable high utilization.
- Strong consistency can improve correctness but costs more and is not available on every read path.
- Global tables improve multi-Region capabilities but increase replication cost and conflict complexity.

## 14. Interview questions and model answers

**Q1. DynamoDB vs RDS?** DynamoDB is key-value/document and access-pattern-driven; RDS is relational with SQL, joins and transactional relational modeling.

**Q2. Partition key vs sort key?** Partition key distributes and identifies an item collection; sort key orders/query-filters items within that collection.

**Q3. Query vs Scan?** Query targets a partition key and optional sort-key conditions; Scan traverses table/index data and is expensive at scale.

**Q4. What is a hot partition?** Disproportionate traffic concentrated on a partition key/key range, causing throttling despite spare overall capacity.

**Q5. GSI vs LSI?** GSI has alternate partition key and can be added later, with separate capacity and eventual consistency. LSI shares table partition key, must be created at table creation and supports strong reads.

**Q6. On-demand vs provisioned?** On-demand adapts capacity for variable workloads; provisioned gives explicit capacity and can use autoscaling for predictable traffic/cost control.

**Q7. Does DynamoDB support ACID transactions?** Yes, supported transactional APIs provide ACID semantics within documented limits and additional capacity/cost.

**Q8. How implement optimistic locking?** Store a version and condition update on expected version; reject stale concurrent writers.

**Q9. What is TTL?** Asynchronous deletion based on an epoch timestamp attribute; not an exact-time scheduler.

**Q10. What does Streams provide?** Item-level change records for event-driven consumers; retention is limited and consumers must handle retries/idempotency.

**Q11. How prevent duplicate Lambda processing?** Idempotency key, conditional writes, deduplication record and safe external side-effect pattern.

**Q12. Can GSI reads be strongly consistent?** No. Strongly consistent reads are supported for base tables and LSIs, not GSIs.

**Q13. How recover accidental deletion?** Use PITR or backup to restore a new table, validate indexes/settings/permissions, then cut over application safely.

**Q14. How model one-to-many relationships?** Shared partition key with typed/sortable sort-key prefixes, or a separate table/index based on access patterns.

**Q15. How handle hot keys?** Redesign partition-key cardinality, shard high-volume keys, distribute writes and avoid global counters/one-key queues.

**Q16. Why can a GSI throttle base-table writes?** Updates must propagate to the index; insufficient index capacity or a hot index key can throttle writes.

**Q17. Does DynamoDB automatically join tables?** No. Model data for query patterns, denormalize selectively, or compose results in the application.

**Q18. What is a conditional write?** Write succeeds only if an expression is true, enabling uniqueness/idempotency/concurrency controls.

**Q19. What are global tables?** Multi-Region replicated tables for local access and resilience; understand replication/conflict behavior and cost.

**Q20. How secure DynamoDB?** Least-privilege IAM, key-scoped permissions, encryption, VPC endpoints/policies, fine-grained access where appropriate and audit logging.

## 15. Senior-level design exercise

Design an order service that supports:
- Get order by ID.
- List a customer's recent orders.
- Find pending orders by time window.
- Prevent duplicate order creation.
- Publish order changes to downstream consumers.
- Recover from accidental writes/deletes.

Explain key schema and GSI, idempotency key, conditional writes/transactions, Streams consumer behavior, PITR, capacity mode, hot-key mitigation, access policies and cost. Discuss why Scan is not the default query mechanism.

## 16. Production readiness checklist

- [ ] Access patterns documented before key design.
- [ ] Partition keys distribute realistic load.
- [ ] Query paths use Query rather than broad Scan.
- [ ] GSI/LSI projections and write amplification justified.
- [ ] Consistency model explicit for each access path.
- [ ] Retry and idempotency behavior implemented.
- [ ] Capacity mode and throttling alarms validated.
- [ ] PITR/backups and restore tests configured.
- [ ] TTL treated as asynchronous cleanup.
- [ ] IAM, KMS and VPC endpoint policies least-privileged.
- [ ] Streams consumers handle duplicates and poison records.
- [ ] Global table conflict/DR behavior tested if used.

## 17. Official documentation

- [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
- [Capacity modes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html)
- [Terraform DynamoDB table](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table)
