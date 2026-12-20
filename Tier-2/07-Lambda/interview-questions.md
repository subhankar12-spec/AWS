# AWS Lambda — Interview Questions and Answers

1. What is Lambda? — Event-driven compute without server management.
2. What is a cold start? — Initialization cost when a new execution environment is created.
3. Is warm reuse guaranteed? — No, reuse is an optimization only.
4. What is concurrency? — Number of simultaneous executions.
5. Reserved vs provisioned concurrency? — Reserved allocates/limits concurrency; provisioned pre-initializes environments.
6. What is an execution role? — IAM role Lambda assumes for function permissions.
7. What is a resource policy? — Policy granting other services/accounts permission to invoke a function.
8. Why idempotency? — Events may be retried or delivered more than once.
9. What is a DLQ? — Failure destination for supported asynchronous invocation flows.
10. How does SQS trigger Lambda? — Event source mapping polls and invokes with batches.
11. What is partial batch response? — Identifies failed records so successful ones need not be retried.
12. How choose timeout? — Set below upstream limits and based on realistic downstream latency.
13. How choose memory? — Benchmark performance and cost using representative load.
14. Why attach Lambda to VPC? — To access private resources with deliberate networking configuration.
15. Does VPC Lambda have public IP? — No; outbound internet requires designed egress such as NAT.
16. What metrics matter? — Errors, duration, throttles, concurrency and event-source lag.
17. What causes throttling? — Concurrency/account limits or reserved concurrency exhaustion.
18. How handle retries? — Follow invocation-mode-specific retry semantics and bounded failure handling.
19. How deploy safely? — Versions, aliases, weighted traffic shifting and rollback.
20. What drives cost? — Requests, duration, memory, provisioned concurrency and transfer.

## Senior-level discussion

Draw the request flow, identify trust boundaries, explain failure and retry semantics, name the metrics that prove health, estimate cost and defend one alternative design. Describe how you would validate it safely in a sandbox.
