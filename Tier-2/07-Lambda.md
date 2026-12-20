# AWS Lambda — Complete DevOps Engineering Guide

> **Outcome:** Understand serverless execution, event source mappings, concurrency, retries, networking, deployment strategies, observability and cost; build and deploy a secure function through Console and Terraform; troubleshoot production failures and explain design trade-offs in interviews.

## 1. Lambda mental model

AWS Lambda runs code in response to events without requiring you to provision or manage the underlying servers. You provide code, runtime/dependencies, configuration and an execution role. AWS creates and manages execution environments as invocations arrive.

A function has code, runtime/architecture, handler, execution role, memory, timeout, environment variables, ephemeral `/tmp` storage, optional VPC configuration, versions/aliases and triggers. Lambda is not a permanently running server. It may scale out to many concurrent environments. Do not rely on in-memory state persisting across invocations.

## 2. Invocation models

- **Synchronous:** caller waits for response (API Gateway/direct SDK). Caller generally owns retry decisions.
- **Asynchronous:** service accepts event for processing; Lambda manages retries and can route exhausted events to a DLQ/destination.
- **Poll-based event source mapping:** Lambda polls SQS, Kinesis or DynamoDB Streams and invokes with batches. Retry/checkpoint behavior is source-specific.

Always identify trigger type before explaining retries. SQS event source mapping is not the same as Lambda's asynchronous invocation queue.

## 3. Execution environments and cold starts

A cold start initializes a new environment: runtime startup, package loading, extension initialization and static initialization. Warm reuse is possible but not guaranteed. Keep packages small, initialize reusable SDK clients outside the handler where safe, avoid expensive network calls during initialization and benchmark memory/architecture. Provisioned concurrency reduces cold-start exposure at additional cost. SnapStart is available only for supported runtimes/configurations; understand restore behavior.

Never store correctness-critical state in globals or local files. Environments can be recycled and multiple environments run concurrently.

## 4. Concurrency and scaling

Concurrency is simultaneous executions. Approximate demand using request rate × average duration. Example: 40 requests/sec × 2.5 sec ≈ 100 concurrent executions.

- **Account concurrency:** shared regional capacity.
- **Reserved concurrency:** reserves and caps function concurrency; protects downstream systems but can throttle the function.
- **Provisioned concurrency:** pre-initializes environments for latency-sensitive workloads.
- **Event source maximum concurrency:** caps poll-based scaling for supported mappings.

Set limits based on database/API capacity, not just Lambda capacity. Unbounded scaling can overwhelm a small RDS instance.

## 5. Retries, failures and idempotency

Retry semantics differ by invocation mode. Synchronous callers usually retry; asynchronous invocation has Lambda-managed retry behavior; SQS mappings use visibility timeout and queue redrive policy; stream mappings use checkpoints/iterator semantics.

Implement idempotency keys, bounded retries with exponential backoff and jitter, DLQ/destinations where supported, partial batch response, poison-record isolation and durable side-effect tracking. A timeout does not roll back an external side effect: a payment can succeed while the function times out before responding.

## 6. Networking and VPC access

Attach Lambda to a VPC when it must access private resources such as RDS or ElastiCache. Plan subnets, SGs, routes, NACLs, DNS and IP capacity. A VPC-attached function does not automatically have a public IP or internet access. Outbound internet requires designed egress such as NAT; supported AWS services may be reached through VPC endpoints. A missing NAT/endpoint often explains why a function can reach a database but cannot retrieve a secret.

## 7. IAM and secrets

The execution role governs AWS APIs called by function code. The Lambda resource policy governs who may invoke the function. These are separate permission directions. Scope roles to exact resources; separate functions by trust boundary. Store secrets in Secrets Manager/Parameter Store and retrieve at runtime. Environment variables are not a secret lifecycle system.

## 8. Versions, aliases and safe deployment

A published version is immutable. An alias is a movable pointer and can split traffic between versions. Safe rollout: deploy $LATEST, test, publish version, point staging alias, run integration tests, shift production alias gradually, observe errors/latency/business metrics and roll back alias if alarms breach. Use aliases in integrations where supported.

## 9. Observability

Monitor Invocations, Errors, Duration, Throttles, ConcurrentExecutions, async event age/drops, IteratorAge for streams and destination failures. Use structured logs with request/correlation IDs and business outcome; never log secrets or full sensitive payloads. Use tracing to identify downstream latency. Alert on error rate and latency, not only raw counts.

## 10. Console lab

1. Open **Lambda → Functions → Create function → Author from scratch**.
2. Create `hello-lab` using a currently supported runtime and architecture.
3. Create a new execution role with basic CloudWatch Logs permissions.
4. Add a handler returning a JSON response; deploy and invoke with a test event.
5. Inspect response, logs and CloudWatch metrics.
6. Change timeout and memory; observe effects.
7. Add a non-sensitive environment variable such as `STAGE=lab`.
8. Publish a version and create alias `dev`.
9. Add an invoke permission only if testing a real trigger; scope source ARN.
10. Remove triggers, permissions, alias/version and function after the lab.

## 11. Terraform lab: function, role and log group

Create a ZIP containing `app.py` before applying. Pin the runtime to a supported version and update before deprecation.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }

data "aws_iam_policy_document" "trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals { type = "Service", identifiers = ["lambda.amazonaws.com"] }
  }
}
resource "aws_iam_role" "function" {
  name               = "hello-lab-lambda-role"
  assume_role_policy = data.aws_iam_policy_document.trust.json
}
resource "aws_iam_role_policy_attachment" "logs" {
  role       = aws_iam_role.function.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}
resource "aws_cloudwatch_log_group" "function" {
  name              = "/aws/lambda/hello-lab"
  retention_in_days = 14
}
resource "aws_lambda_function" "hello" {
  function_name    = "hello-lab"
  role             = aws_iam_role.function.arn
  runtime          = "python3.12"
  handler          = "app.handler"
  filename         = "${path.module}/function.zip"
  source_code_hash = filebase64sha256("${path.module}/function.zip")
  timeout          = 10
  memory_size      = 256
  depends_on       = [aws_iam_role_policy_attachment.logs]
  environment { variables = { STAGE = "lab" } }
  tags = { Environment = "lab", ManagedBy = "Terraform" }
}
```

`app.py`:

```python
import json
import os

def handler(event, context):
    return {
        "statusCode": 200,
        "body": json.dumps({
            "message": "hello",
            "stage": os.environ.get("STAGE", "unknown"),
            "request_id": context.aws_request_id
        })
    }
```

Run:

```bash
mkdir -p package && cp app.py package/
(cd package && zip -r ../function.zip .)
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
aws lambda invoke --function-name hello-lab response.json
cat response.json
terraform destroy
```

For production, add scoped application permissions, alarms, concurrency controls, aliases/versions, deployment automation, secret integration and VPC design.

## 12. Troubleshooting

| Symptom | Likely cause | Investigation |
|---|---|---|
| Timeout | Slow dependency/network | Inspect duration, traces, DNS, SG/routes and downstream latency. |
| Throttles | Concurrency/account quota | Check reserved/account concurrency and source scaling. |
| Cold-start latency | New environment or expensive init | Measure init time; optimize or provision concurrency. |
| AccessDenied | Execution role, resource policy or KMS | Identify caller vs execution role and exact ARN. |
| VPC function cannot reach API | Missing NAT/endpoint/DNS/route | Verify route table, endpoint policy and egress. |
| Duplicate side effect | Retry after partial success | Add idempotency and external API request token. |
| SQS backlog | Batch/concurrency/downstream bottleneck | Check queue age, mapping and function throttles. |

## 13. Cost and performance

Cost includes requests, duration × memory, provisioned concurrency, ephemeral storage beyond included allocation, transfer and supporting services. More memory can shorten duration enough to lower total cost; benchmark. NAT, endpoints, logs, tracing, queues and database resources may cost more than function invocations.

## 14. Interview questions and model answers

1. **What is Lambda?** Event-driven managed compute running code in service-managed environments.
2. **Cold start?** Initialization of a new execution environment.
3. **Is warm reuse guaranteed?** No; correctness must not depend on it.
4. **Concurrency?** Number of simultaneous executions.
5. **Reserved vs provisioned concurrency?** Reserved sets aside/caps concurrency; provisioned pre-initializes environments.
6. **Execution role vs resource policy?** Execution role controls what code accesses; resource policy controls who invokes.
7. **Why idempotency?** Retries/duplicate events can repeat side effects.
8. **SQS trigger behavior?** Event source mapping polls and invokes batches; visibility timeout and queue redrive govern failures.
9. **Sync vs async?** Sync caller waits; async service accepts event and Lambda manages retry/destination behavior.
10. **Does VPC Lambda have internet?** Not automatically; requires NAT or supported endpoints.
11. **Why aliases?** Stable pointers to immutable versions for rollout/rollback.
12. **Reduce cold starts?** Optimize initialization/package, provision concurrency or supported SnapStart.
13. **Prevent DB overload?** Concurrency caps, pooling/proxy and bounded request rate.
14. **Partial batch response?** Identifies failed records so successful records need not be retried.
15. **Ephemeral storage?** Temporary `/tmp` storage, not durable.
16. **Why not put secrets in env vars?** No dedicated rotation/lifecycle; retrieve from a secret store.
17. **Key metrics?** Errors, duration, throttles, concurrency and source event age.

## 15. Senior design exercise

Design a serverless order API using API Gateway, Lambda validation, SQS buffering, Lambda workers, DynamoDB/RDS, Secrets Manager and DLQ. Explain duplicate payment prevention, DB connection limits, retry ownership, alias canary deployment and regional recovery.

## 16. Production readiness

- [ ] Invocation and retry semantics documented.
- [ ] Execution and invoke permissions least-privileged.
- [ ] Timeout, memory and storage load-tested.
- [ ] Concurrency protects downstream systems.
- [ ] Idempotency and partial batch response implemented.
- [ ] VPC endpoints/NAT/DNS/SG validated.
- [ ] Secrets retrieved safely.
- [ ] Version/alias rollback tested.
- [ ] Logs, metrics, traces and alarms configured.
- [ ] Runtime lifecycle and total architecture cost reviewed.

## 17. Official references

- [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Event source mappings](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html)
- [Terraform Lambda function](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function)
