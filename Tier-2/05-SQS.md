# Amazon SQS — Complete DevOps Engineering Guide

> **Outcome:** Design reliable asynchronous workloads, choose Standard vs FIFO queues, configure visibility, retries, DLQs and encryption, integrate Lambda/EC2/ECS consumers, deploy through Console and Terraform, and troubleshoot queue backlogs and duplicate processing.

## 1. Why queues exist

Amazon Simple Queue Service (SQS) is a managed message queue that decouples producers from consumers. A producer writes a message to a queue; consumers poll, process and delete it. The queue buffers work when consumers are slow or temporarily unavailable.

Queues help with:
- Traffic smoothing and burst absorption.
- Independent scaling of producers and workers.
- Retryable background jobs.
- Service isolation and fault containment.
- Work distribution across a fleet of workers.

SQS is not a database or an event bus. Messages have retention limits and are removed after successful processing. Use a separate durable store for business records and long-term audit history.

## 2. Standard vs FIFO queues

| Feature | Standard | FIFO |
|---|---|---|
| Throughput | Very high, service-defined scaling | Higher throughput modes available; ordering constraints apply |
| Ordering | Best effort, not guaranteed | Ordered within message group |
| Delivery | At-least-once; duplicates possible | Exactly-once processing support is bounded by deduplication window and consumer behavior; do not assume arbitrary end-to-end exactly-once side effects |
| Deduplication | Application responsibility | Content-based or explicit deduplication options |
| Use case | General task processing | Ordered workflows or duplicate-sensitive enqueue patterns |

Even with FIFO, a consumer can process a message, perform an external side effect, then fail before deleting the message. The message may be delivered again. Make side effects idempotent.

## 3. Message lifecycle and visibility timeout

1. Producer calls SendMessage.
2. SQS stores message and makes it available.
3. Consumer receives message; it becomes temporarily invisible.
4. Consumer processes it.
5. Consumer calls DeleteMessage after successful durable processing.
6. If it does not delete before visibility timeout expires, message can become visible again.

Set visibility timeout longer than normal processing duration, with headroom. For variable-duration jobs, extend visibility using ChangeMessageVisibility. A visibility timeout that is too short causes concurrent duplicate processing; one that is too long delays retries after worker failure.

Long polling (WaitTimeSeconds) reduces empty receives and cost. Configure a receive wait time appropriate for the workload.

## 4. At-least-once delivery and idempotency

Standard queues can deliver duplicates. Network failures and consumer crashes create ambiguous outcomes. A robust worker:
- Validates message schema and version.
- Claims or records an idempotency key.
- Performs side effects transactionally where possible.
- Persists completion status.
- Deletes the message only after successful processing.
- Uses bounded retry/backoff for transient failures.
- Sends poison messages to a DLQ after a configured receive count.

For external APIs, use their idempotency key support if available. For database side effects, use a unique constraint/conditional write or transaction that records the message ID with the business update.

## 5. Dead-letter queues and redrive

A DLQ isolates messages that repeatedly fail. Configure a redrive policy with maxReceiveCount based on retry behavior and a DLQ retention period appropriate to investigation. Monitor DLQ depth and oldest message age.

Redrive is not automatically safe: fix the root cause first, validate message schema and consumer version, then replay a controlled sample. A large redrive can overwhelm downstream systems. Keep DLQ access restricted because payloads may contain sensitive data.

For FIFO queues, understand the source/DLQ type compatibility and ordering effects. Redrive may change the effective processing sequence; design business operations accordingly.

## 6. Long polling, batching and throughput

Long polling waits for messages up to the configured wait time and reduces empty receives. Batch send/delete/receive APIs improve efficiency but have per-batch limits and partial-failure responses. Consumers must inspect each entry's success/failure result rather than assuming the whole batch succeeded.

Batching increases throughput efficiency but can increase latency. Tune based on message size, worker concurrency, downstream limits and processing duration.

## 7. Visibility, retention, delay and message size

Important attributes:
- **Visibility timeout:** temporary lock after receive.
- **Message retention:** how long messages remain before expiration.
- **Delay queue/message timer:** delays first availability.
- **Receive count:** increments on repeated receive.
- **Message attributes:** metadata for routing/application logic.
- **Maximum message size:** bounded; large payloads should be stored externally with a pointer in the message.
- **Retention:** queue-level policy; DLQ retention must be long enough to inspect failures.

Do not put huge binary objects into messages. Store the object in S3 and send a tightly controlled object reference, version and checksum.

## 8. Security

- Use IAM policies for producer SendMessage and consumer ReceiveMessage/DeleteMessage/ChangeMessageVisibility.
- Use queue resource policies for cross-account or service-to-queue access.
- For SNS-to-SQS, queue policy should allow the SNS service principal and constrain `aws:SourceArn` to the expected topic.
- Enable SSE-SQS or SSE-KMS according to security requirements; KMS introduces key-policy and decrypt/generate-data-key dependencies.
- Use VPC endpoints for private access from VPC workloads where supported and endpoint policies for additional restrictions.
- Avoid sensitive data in message body unless retention, access and encryption controls are appropriate.

## 9. Console lab: Standard queue and DLQ

1. Open **SQS → Queues → Create queue**.
2. Create a Standard queue named `orders-lab`.
3. Configure long polling (e.g. 20 seconds) and a visibility timeout longer than your test processing duration.
4. Set a finite message retention period and enable server-side encryption.
5. Create a second Standard queue named `orders-lab-dlq`.
6. Open the source queue's DLQ/redrive configuration and set the DLQ ARN and a max receive count appropriate for the lab.
7. Send a test JSON message using the console.
8. Receive it, observe it become invisible, then delete it.
9. Send another message and repeatedly receive without deleting until it moves to the DLQ. Verify the receive count and DLQ message.
10. Redrive only after confirming the consumer is fixed; clean up both queues when finished.

## 10. Terraform lab: queue, DLQ and redrive policy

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

resource "aws_sqs_queue" "dlq" {
  name                      = "orders-lab-dlq"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "orders" {
  name                       = "orders-lab"
  visibility_timeout_seconds = 90
  receive_wait_time_seconds  = 20
  message_retention_seconds  = 345600
  sqs_managed_sse_enabled    = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 5
  })
}

output "queue_url" { value = aws_sqs_queue.orders.url }
output "queue_arn" { value = aws_sqs_queue.orders.arn }
output "dlq_arn" { value = aws_sqs_queue.dlq.arn }
```

Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`. Send/receive/delete test messages with AWS CLI. For production, add scoped producer/consumer IAM policies, queue policy, KMS configuration if required, CloudWatch alarms and a documented redrive process. Review retention and visibility timeout against real processing duration.

## 11. CLI commands

```bash
aws sqs get-queue-attributes --queue-url QUEUE_URL --attribute-names All
aws sqs send-message --queue-url QUEUE_URL --message-body '{"orderId":"o-100"}'
aws sqs receive-message --queue-url QUEUE_URL --wait-time-seconds 20 --attribute-names All
aws sqs delete-message --queue-url QUEUE_URL --receipt-handle RECEIPT_HANDLE
aws sqs change-message-visibility --queue-url QUEUE_URL --receipt-handle RECEIPT_HANDLE --visibility-timeout 120
```

A receipt handle is returned for a particular receive operation. Use the latest receipt handle for delete/change visibility. Do not confuse it with the message ID.

## 12. Lambda event source mapping

When Lambda consumes SQS:
- Lambda polls the queue through an event source mapping.
- Batch size and batching window determine invocation payload.
- Visibility timeout must account for Lambda timeout and retry behavior; AWS recommends appropriate safety margin.
- Configure partial batch response so successful records need not be retried when some records fail.
- For Standard queues, parallelization and concurrency affect throughput and downstream load.
- For FIFO, message group IDs and ordering constrain parallelism.
- DLQ behavior differs depending on whether the queue redrive policy or Lambda asynchronous destination applies; SQS event source mapping uses queue redrive policy for failed messages.

Do not confuse Lambda's asynchronous invocation retry model with SQS event source mapping polling. They are different integration modes.

## 13. Monitoring and troubleshooting

Important CloudWatch metrics:
- ApproximateNumberOfMessagesVisible.
- ApproximateNumberOfMessagesNotVisible.
- ApproximateAgeOfOldestMessage.
- NumberOfMessagesSent/Received/Deleted.
- NumberOfEmptyReceives.
- DLQ visible message count.
- Lambda Errors, Throttles, Duration and concurrency for Lambda consumers.

| Symptom | Cause | Response |
|---|---|---|
| Queue depth grows | Producer rate > consumer throughput | Scale workers, inspect downstream bottleneck and concurrency. |
| Oldest message age rises | Stuck/slow consumers or poison messages | Inspect consumer logs, DLQ and processing duration. |
| Duplicate processing | Visibility too short or delete failure | Idempotency, extend visibility and inspect worker crashes. |
| Messages vanish | Deleted by consumer, retention expired or wrong queue | Audit consumers, retention and queue URL. |
| DLQ fills | Persistent schema/dependency/business error | Fix root cause before redrive. |
| Empty receives high | Short polling or low traffic | Enable long polling; do not infer message loss. |
| KMS access denied | Consumer/producer key permissions missing | Review key policy and data-key/decrypt permissions. |

## 14. Cost and architecture trade-offs

Cost depends on request count, payload/batch efficiency, FIFO features, data transfer and KMS usage. Long polling and batching reduce inefficient requests. DLQ retention and large payloads can increase storage. S3 payload offload adds S3 requests/storage and lifecycle management.

SQS vs SNS:
- SQS buffers work for a consumer.
- SNS pushes/fans out notifications to multiple subscribers.
- SNS + SQS combines fan-out with independent durable queues and consumer back-pressure.

SQS vs EventBridge:
- SQS is a queue with explicit consumer polling and visibility semantics.
- EventBridge is an event bus with routing rules and event integrations; it is not a direct replacement for every work queue.

## 15. Interview questions and model answers

**Q1. What is SQS?** Managed queue service that decouples producers and consumers and buffers work.

**Q2. Standard vs FIFO?** Standard prioritizes throughput and at-least-once delivery; FIFO preserves ordering within message groups and supports deduplication within defined constraints.

**Q3. What is visibility timeout?** Period during which a received message is hidden from other consumers while processing.

**Q4. Why delete after processing?** Delete acknowledges successful processing. Deleting before durable side effect risks data loss.

**Q5. What is a DLQ?** Queue for messages that repeatedly fail, isolating poison messages for investigation.

**Q6. What is long polling?** Waits for messages up to configured duration, reducing empty receives and request overhead.

**Q7. Does SQS guarantee exactly-once business processing?** No general end-to-end guarantee; consumers must make side effects idempotent.

**Q8. What happens if worker crashes after database commit but before delete?** Message can reappear; idempotency prevents duplicate business operation.

**Q9. How choose visibility timeout?** Longer than normal processing with safety margin; extend for long jobs and account for consumer timeout.

**Q10. What is a receipt handle?** Token from a particular receive operation used to delete or change visibility for that received message.

**Q11. Why does queue depth grow?** Arrival rate exceeds processing capacity, consumers are unhealthy or downstream dependency is slow.

**Q12. How use SQS with Lambda?** Event source mapping polls queue and invokes function with batches; use partial batch failures and queue redrive policy.

**Q13. How preserve order?** FIFO queue and message group IDs; one group serializes ordered work for that group.

**Q14. What is a poison message?** Message that repeatedly fails due to invalid data or persistent processing issue.

**Q15. How protect SQS?** Least-privilege IAM, resource policy, encryption, VPC endpoint policy and payload minimization.

**Q16. SNS vs SQS?** SNS distributes events to subscribers; SQS buffers work for consumer processing.

**Q17. How prevent duplicate side effects?** Idempotency key, conditional write/unique constraint and durable processing record.

**Q18. What is message retention?** Maximum time a message remains in queue before automatic expiry.

**Q19. How handle large payload?** Store payload in S3 and put a controlled pointer/checksum in SQS.

**Q20. How redrive safely?** Fix consumer, validate a sample, throttle replay and monitor downstream systems.

## 16. Senior-level design exercise

Design order processing for a flash sale:
- Producers write orders to Standard or FIFO based on ordering requirements.
- Consumers scale on queue age/depth while respecting DB connection limits.
- Visibility timeout aligns with processing duration; partial batch handling and idempotency protect retries.
- DLQ isolates poison events and redrive is controlled.
- Alarms use oldest-message age and business SLOs, not queue depth alone.
- Large payloads stored in S3 with version/checksum.
Explain how to avoid duplicate charges, how to handle DB outage and how to recover backlog without creating a second outage.

## 17. Production readiness checklist

- [ ] Queue type matches ordering and throughput requirement.
- [ ] Visibility timeout and retention reflect processing behavior.
- [ ] Long polling and batching tuned.
- [ ] Consumer is idempotent and deletes only after durable success.
- [ ] DLQ/redrive policy and ownership documented.
- [ ] Lambda partial batch failure used where applicable.
- [ ] IAM, queue policy, KMS and VPC endpoint policy scoped.
- [ ] Queue age, depth, in-flight and DLQ alarms configured.
- [ ] Downstream concurrency/capacity limits protected.
- [ ] Large payload and sensitive-data handling reviewed.

## 18. Official documentation

- [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Terraform SQS queue](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue)
