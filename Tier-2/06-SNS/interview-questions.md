# Amazon SNS — Interview Questions and Answers

1. What is SNS? — Managed pub/sub messaging that distributes messages to subscribers.
2. Topic vs queue? — Topic fans out events; queue buffers work for independent consumers.
3. Standard vs FIFO topic? — Standard favors throughput; FIFO adds ordering/deduplication for supported subscribers.
4. What is a subscription filter? — Rule that filters delivery using message attributes or supported body fields.
5. What if a subscription is unconfirmed? — It will not receive normal deliveries until confirmed.
6. How does SNS send to SQS? — Subscription forwards messages; queue policy must authorize the topic.
7. What is raw message delivery? — Delivers payload without SNS envelope for supported protocols.
8. Why verify HTTPS notifications? — Validate signature and expected topic before trusting the event.
9. How handle duplicates? — Idempotent consumers and durable deduplication for side effects.
10. What are delivery retries? — Protocol-specific retry behavior for supported endpoints.
11. How encrypt a topic? — Enable supported server-side KMS encryption and configure key permissions.
12. What is topic access policy? — Resource policy controlling publish/subscribe access.
13. How restrict publishers? — IAM and topic policy scoped to principal and source context.
14. What causes missing queue messages? — Filter, subscription, topic policy, queue policy or delivery failure.
15. What is fan-out? — One published event delivered to multiple independent subscribers.
16. When combine SNS and SQS? — Fan-out plus durable per-consumer buffering/back-pressure.
17. What are message attributes? — Metadata used for filtering and consumer logic.
18. SNS vs EventBridge? — SNS is direct pub/sub; EventBridge provides event buses and richer event matching.
19. Does SNS guarantee consumer completion? — No, delivery and business processing are separate.
20. What drives cost? — Publish/delivery volume, payload size and protocol charges.

## Senior-level discussion

Draw the request flow, identify trust boundaries, explain failure and retry semantics, name the metrics that prove health, estimate cost and defend one alternative design. Describe how you would validate it safely in a sandbox.
