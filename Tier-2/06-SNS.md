# Amazon SNS — Complete DevOps Engineering Guide

> **Outcome:** Understand pub/sub and fan-out, topic types, subscriptions, filters, delivery/retry semantics, SNS-to-SQS security, create topics and subscriptions through Console and Terraform, and troubleshoot missing or duplicated notifications.

## 1. What SNS solves

Amazon Simple Notification Service is a managed publish/subscribe messaging service. A publisher sends a message to a topic; SNS delivers it to subscribed endpoints such as SQS, Lambda, HTTPS, email, SMS and supported AWS services.

SNS is useful when one event must notify multiple independent consumers. It is not a durable work queue for each consumer: use SQS subscriptions when consumers need independent buffering, back-pressure and retry control.

Typical pattern:

`Order API → SNS topic → billing SQS / analytics SQS / fulfillment SQS`

Each queue buffers its own work. A slow analytics consumer should not block billing's queue.

## 2. Standard vs FIFO topics

**Standard topics** support high-throughput pub/sub with best-effort ordering and at-least-once delivery semantics. Consumers must tolerate duplicates and ordering variation.

**FIFO topics** support ordered delivery and deduplication within documented constraints. FIFO topics integrate with supported FIFO subscribers such as SQS FIFO. Check current protocol support and throughput quotas before selecting.

Do not claim exactly-once end-to-end business processing. Even if SNS deduplicates publishes within a configured window, a consumer can still repeat side effects after processing failure.

## 3. Topic, subscription and message flow

A topic is the logical publisher endpoint. A subscription binds a protocol and endpoint to the topic. Some endpoints require confirmation before delivery begins.

Subscription attributes and policies affect delivery:
- Filter policy determines which messages are delivered.
- Raw message delivery changes whether the SNS envelope is included for supported endpoints.
- Delivery retry policy and DLQ behavior depend on protocol/integration.
- Subscription confirmation and endpoint permissions must be correct.

For HTTPS endpoints, validate SNS message signatures and expected TopicArn. Do not trust an arbitrary inbound JSON body as an SNS notification.

## 4. Message filtering

Filter policies reduce downstream noise using message attributes or supported message-body filtering modes. Design event schemas carefully:
- Use stable, versioned attribute names.
- Keep filter values predictable and documented.
- Test matching and non-matching events.
- Understand that changing a filter can silently stop deliveries to a subscriber.
- Do not use filtering as an authorization boundary; secure the topic and endpoint separately.

## 5. SNS + SQS fan-out pattern

For each subscriber:
1. Create a queue.
2. Subscribe the queue to the topic.
3. Add an SQS queue policy allowing `sns.amazonaws.com` to call SendMessage.
4. Restrict that permission using `aws:SourceArn` for the expected topic ARN.
5. Configure queue encryption and consumer IAM.
6. Monitor queue age/depth and DLQ independently.

This pattern decouples subscriber availability. SNS delivery success to SQS means the message reached the queue, not that the business consumer completed processing.

## 6. Security

- Publisher role: `sns:Publish` only to the required topic.
- Subscription management role: narrowly scoped create/confirm/delete permissions.
- Topic resource policy: restrict principals, accounts and source context.
- SQS queue policy: allow only the intended SNS topic to send.
- KMS: ensure SNS and subscriber permissions match the encryption mode and service integration.
- HTTPS: validate signatures and TopicArn; use TLS.
- Sensitive payloads: minimize data; prefer references to protected data stores.

## 7. Console lab: topic to two SQS queues

1. Create a Standard SNS topic `orders-events-lab`.
2. Create two Standard SQS queues: `orders-billing-lab` and `orders-analytics-lab`.
3. In SNS topic subscriptions, create an SQS subscription for each queue.
4. Allow the console workflow to configure subscription permissions, then inspect each queue's access policy. Confirm it restricts SendMessage to the exact topic ARN.
5. Publish a JSON test message with attributes such as `eventType=OrderCreated`.
6. Receive the message from both queues. Confirm independent delivery.
7. Add a subscription filter to analytics for a selected event type; publish matching and non-matching events and compare delivery.
8. Temporarily stop consuming one queue. Publish additional events and verify the other queue continues independently.
9. Delete test subscriptions, topic and queues when complete.

## 8. Terraform lab: SNS topic, SQS subscribers and scoped queue policy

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
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }

resource "aws_sns_topic" "orders" {
  name              = "orders-events-lab"
  kms_master_key_id = "alias/aws/sns"
}

resource "aws_sqs_queue" "billing" {
  name                      = "orders-billing-lab"
  sqs_managed_sse_enabled   = true
  message_retention_seconds = 345600
}
resource "aws_sqs_queue" "analytics" {
  name                    = "orders-analytics-lab"
  sqs_managed_sse_enabled = true
}

data "aws_iam_policy_document" "billing_queue" {
  statement {
    sid    = "AllowOnlyExpectedTopic"
    effect = "Allow"
    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.billing.arn]
    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_sns_topic.orders.arn]
    }
  }
}

resource "aws_sqs_queue_policy" "billing" {
  queue_url = aws_sqs_queue.billing.id
  policy    = data.aws_iam_policy_document.billing_queue.json
}

resource "aws_sns_topic_subscription" "billing" {
  topic_arn            = aws_sns_topic.orders.arn
  protocol             = "sqs"
  endpoint             = aws_sqs_queue.billing.arn
  raw_message_delivery = true
  depends_on           = [aws_sqs_queue_policy.billing]
}

resource "aws_sns_topic_subscription" "analytics" {
  topic_arn = aws_sns_topic.orders.arn
  protocol  = "sqs"
  endpoint  = aws_sqs_queue.analytics.arn
}

output "topic_arn" { value = aws_sns_topic.orders.arn }
output "billing_queue_url" { value = aws_sqs_queue.billing.url }
```

The analytics queue also needs an explicit topic-scoped queue policy in a hardened production configuration; add the same policy pattern rather than relying on broad permissions. For production, use a customer-managed KMS key only with the required service/key permissions, add DLQs and alarms, and scope publisher IAM to the topic.

Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; publish a message with CLI and receive it from both queues. Destroy test resources after validation.

## 9. CLI operations

```bash
aws sns list-topics
aws sns list-subscriptions-by-topic --topic-arn TOPIC_ARN
aws sns get-topic-attributes --topic-arn TOPIC_ARN
aws sns publish --topic-arn TOPIC_ARN --message '{"orderId":"o-100"}'
aws sqs receive-message --queue-url QUEUE_URL --wait-time-seconds 10
```

For message filtering, inspect subscription attributes and verify the JSON filter policy exactly matches published message attributes/body.

## 10. Monitoring and troubleshooting

Monitor publish volume, delivery failures, failed notifications, throttling, delivery latency where available, subscription confirmation and subscriber-side metrics. For SNS-to-SQS, queue metrics are essential after delivery.

| Symptom | Likely cause | Investigation |
|---|---|---|
| No delivery | Unconfirmed subscription, wrong endpoint, topic policy | Inspect subscription status and topic attributes. |
| SQS receives nothing | Queue policy missing/wrong SourceArn | Verify sns service principal and exact topic ARN condition. |
| Only some events arrive | Filter policy mismatch | Compare message attributes/body with filter policy. |
| HTTPS endpoint rejects messages | Signature/TopicArn validation issue | Verify signature handling, certificate and expected topic. |
| Duplicate notifications | At-least-once delivery/retries | Make consumer idempotent. |
| KMS AccessDenied | Topic/queue key permissions | Inspect key policy and service integration requirements. |
| Email not received | Subscription unconfirmed, spam/provider behavior | Confirm subscription and check recipient/provider controls. |

## 11. SNS vs SQS vs EventBridge

- SNS: push-based pub/sub and fan-out.
- SQS: pull-based durable queue and consumer back-pressure.
- EventBridge: event bus with event-pattern matching, integrations, archive/replay capabilities and cross-account routing patterns.

A common architecture is EventBridge for broad event routing, SNS for simple fan-out, and SQS at each consumer boundary.

## 12. Cost and design trade-offs

SNS charges depend on publish/delivery volume, payload size, protocol and region. SMS/email have distinct pricing and delivery constraints. KMS, downstream SQS/Lambda, data transfer and logging can add cost. Filters can reduce downstream processing but do not necessarily eliminate all publish charges.

## 13. Interview questions and model answers

**Q1. What is SNS?** Managed pub/sub service that distributes messages from publishers to subscribers.

**Q2. SNS vs SQS?** SNS pushes notifications to subscribers; SQS buffers work for consumers to poll.

**Q3. Why combine SNS and SQS?** Fan-out to independent queues while each consumer gets its own backlog and retry control.

**Q4. Standard vs FIFO topic?** Standard favors throughput and at-least-once delivery; FIFO provides ordering/deduplication within supported constraints.

**Q5. What is a subscription filter?** Rule deciding which messages a subscriber receives based on message attributes or supported body fields.

**Q6. Why does an SQS queue need a policy for SNS?** Queue resource policy must authorize SNS SendMessage, ideally restricted to the exact topic ARN.

**Q7. Does SNS delivery mean processing completed?** No. It means delivery to endpoint; business processing is separate.

**Q8. How avoid duplicate processing?** Idempotency keys, conditional writes and durable consumer-side deduplication.

**Q9. Why validate HTTPS SNS signature?** To verify message authenticity and prevent forged notifications.

**Q10. What is raw message delivery?** Supported subscriptions receive the message payload without the standard SNS envelope.

**Q11. Why can filter policy cause data loss?** Incorrect filters silently exclude events; test matching and non-matching cases.

**Q12. How handle failed HTTP deliveries?** Use protocol retry behavior, endpoint health, delivery status logging and DLQ where supported.

**Q13. Can SNS deliver to multiple SQS queues?** Yes, each queue can be a separate subscription and processes independently.

**Q14. What does FIFO ordering guarantee?** Ordering within a message group for supported FIFO flows, not global order across every group.

**Q15. SNS vs EventBridge?** SNS is straightforward pub/sub; EventBridge adds event buses, richer matching and event-routing capabilities.

**Q16. How secure SNS?** Least-privilege publisher IAM, topic policy, encryption, subscriber endpoint validation and scoped SQS queue policies.

## 14. Senior-level design exercise

Design event fan-out for order-created events consumed by billing, fulfillment and analytics:
- SNS topic publishes versioned event schema.
- Separate SQS queue per consumer.
- Queue policy SourceArn restricted to topic.
- Each consumer has independent DLQ, scaling and idempotency.
- Filters limit irrelevant events.
- Producer IAM can publish only to the intended topic.
Explain how a slow analytics consumer affects the other subscribers, how schema changes are rolled out and how duplicate billing is prevented.

## 15. Production readiness checklist

- [ ] Topic type matches throughput/order needs.
- [ ] Event schema versioned and documented.
- [ ] Publisher and subscription IAM scoped.
- [ ] Topic/queue policies restrict expected source and principal.
- [ ] KMS encryption and key policies validated.
- [ ] Subscription confirmation and filters tested.
- [ ] Consumers are idempotent.
- [ ] Queue subscribers have independent DLQ/alarms.
- [ ] HTTPS endpoints validate signatures and TopicArn.
- [ ] Delivery failure and downstream processing are monitored separately.

## 16. Official documentation

- [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [SNS message filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html)
- [SNS with SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)
- [Terraform SNS topic](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic)
