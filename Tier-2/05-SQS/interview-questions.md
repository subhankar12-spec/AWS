# Amazon SQS — Interview Questions and Answers

1. What is SQS? — Managed message queue that buffers work and decouples producers and consumers.
2. Standard vs FIFO? — Standard maximizes throughput with at-least-once/best-effort order; FIFO provides ordered message groups and deduplication features.
3. What is visibility timeout? — Period during which a received message is hidden from other consumers.
4. When delete a message? — After the business operation has durably succeeded.
5. What is a DLQ? — Queue receiving messages that exceed configured receive attempts.
6. What is redrive policy? — Configuration controlling when messages move to a DLQ.
7. What is long polling? — Receive wait up to configured time to reduce empty responses.
8. What is message retention? — Maximum period a message remains available before automatic deletion.
9. What is a message group ID? — FIFO ordering partition; messages in a group are processed in order.
10. What is deduplication ID? — FIFO message identifier used for deduplication window behavior.
11. Does SQS guarantee exactly once business processing? — No; design idempotent consumers.
12. What causes duplicate processing? — At-least-once delivery, visibility timeout expiry or consumer failure before delete.
13. What if processing exceeds visibility timeout? — Another consumer may receive the same message; extend visibility when needed.
14. What is a poison message? — Message that repeatedly fails processing and should be isolated/diagnosed.
15. How monitor backlog? — Visible count, age of oldest message, in-flight count and DLQ depth.
16. What is max in-flight? — Approximate limit on messages received but not deleted for queue type.
17. How secure SNS-to-SQS? — Queue resource policy allows the SNS service principal constrained by source topic ARN.
18. What is SSE-KMS? — Server-side encryption using KMS-managed keys and permissions.
19. How batch messages safely? — Handle partial failures per message and delete only successful records.
20. What is Lambda event source mapping? — Polling integration that invokes Lambda with queue batches and manages visibility/deletion behavior.
21. Why set DLQ retention longer? — Preserve failures long enough for investigation and replay, considering source retention constraints.
22. What is redrive allow policy? — Controls which source queues may designate a queue as a DLQ.
23. How avoid retry storms? — Backoff, bounded concurrency, downstream protection and DLQ isolation.
24. What drives SQS cost? — API requests, payload chunks, FIFO options, KMS and data transfer.
25. When choose queue vs pub/sub? — Queue distributes work to consumers; pub/sub fans events to multiple subscribers.

## Senior-level discussion

Explain the request flow, identity, network path, encryption, availability model, quotas, failure semantics, observability and cost. Defend at least one alternative design and describe how you would validate it in a sandbox.
