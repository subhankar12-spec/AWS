# Tier 2 — Cross-Service Production Architecture Patterns

This guide connects Tier 2 services to Tier 1 foundations. It focuses on design boundaries, operational failure modes and interview-level trade-offs.

## 1. Global web application: Route 53 + CloudFront + S3 + WAF + ALB
**Request path:** Route 53 resolves the application hostname to CloudFront. CloudFront evaluates cache behaviors and cache/origin request policies. Static paths use a private S3 origin through Origin Access Control (OAC); dynamic paths forward to an ALB or API origin. WAF evaluates requests at the edge where configured.

**Design decisions**
- Use an alias record for supported AWS targets; keep public and private DNS zones separate.
- Use OAC rather than public S3 bucket access. Restrict the bucket policy to the intended distribution.
- Separate static and dynamic cache behaviors. Do not cache personalized responses unless the cache key and authorization model explicitly isolate users.
- Use versioned asset names for routine deployments; reserve invalidations for exceptional cases.
- Protect the origin so clients cannot bypass CloudFront security controls.
- Use ACM certificates in the region required by the CloudFront integration; validate DNS ownership and renewal.

**Operations:** monitor cache hit ratio, origin latency/errors, 4xx/5xx, WAF blocks, DNS health and origin target health. A DNS change does not purge edge caches. A successful invalidation does not fix an incorrect cache key.

## 2. Reliable asynchronous processing: SNS + SQS + Lambda
**Request path:** a producer publishes an event to SNS. Independent subscriptions fan out to SQS queues. Lambda event source mappings poll each queue and invoke consumers. Each consumer owns its retry and poison-message handling policy.

**Design decisions**
- Prefer SQS buffering between SNS and consumers when consumer pace, independent retry or backlog isolation matters.
- Use subscription filter policies to avoid delivering irrelevant events, but test filter matching as part of contract validation.
- Make consumers idempotent. At-least-once delivery means duplicates must not create duplicate business effects.
- Set visibility timeout above realistic processing duration, including retries and batching; align Lambda timeout and batch behavior.
- Configure DLQs and a controlled redrive process. Replaying a poison message without fixing the cause can create a loop.
- Use FIFO only when ordering/deduplication requirements justify its throughput and grouping constraints.

**Operations:** alarm on oldest-message age, visible/in-flight backlog, DLQ depth, Lambda errors/throttles and downstream saturation. Scale consumers against downstream capacity, not queue depth alone.

## 3. Secure credential lifecycle: Secrets Manager + IAM + KMS + workload identity
Use a dedicated runtime role (EC2 instance profile, ECS task role, EKS Pod Identity/IRSA, or Lambda execution role). Grant only GetSecretValue for specific secret ARNs and required kms:Decrypt permissions. Resource and key policies must align with the identity policy.

Applications retrieve credentials at runtime and use bounded caching. Rotation must coordinate secret version stages and the target system's credential update. Validate that applications can tolerate a brief overlap or staged transition. Do not pass secret values through Terraform outputs, build logs, command-line arguments or container image layers.

**Operations:** alert on rotation failures, access denials and unexpected secret reads. Test recovery if the secret is unavailable; caching improves resilience but must not allow stale credentials indefinitely.

## 4. Relational data platform: RDS + Secrets Manager + CloudWatch + Backup
Place RDS in private DB subnets and allow ingress only from application security groups. Require TLS where supported and encrypt storage/backups with managed KMS keys. Store credentials in Secrets Manager or use IAM DB authentication where supported. Use RDS Proxy when connection churn or serverless concurrency justifies it.

Multi-AZ improves availability but does not eliminate application retry requirements. Read replicas are not a substitute for a failover design or a tested backup restore. Monitor CPU, memory, storage, IOPS, connections, latency, locks and replica lag. Establish automated backup retention and perform periodic restore tests into an isolated environment.

**Operations:** verify that clients re-resolve DNS and discard stale connections after failover. Test schema migration compatibility and rollback independently from infrastructure rollback.

## 5. Multi-account governance: Organizations + CloudTrail + Config + Backup
Use a dedicated management account only for organization-level administration; keep workloads in member accounts. Organize OUs by environment or control boundary, not by individual application team alone. Apply SCPs as maximum-permission guardrails; they do not grant access. Test changes in a sandbox OU and preserve break-glass recovery.

Deploy organization-wide CloudTrail and Config recording with centralized protected storage and delegated administration where appropriate. Use Config rules/conformance packs for detective controls and AWS Backup policies for consistent recovery requirements. A compliance dashboard is not a preventive security boundary.

**Operations:** monitor recorder/trail coverage across accounts and regions, policy deployment drift, backup job failures, vault protection and account-vending workflow. Treat account closure and key deletion as controlled lifecycle events.

## 6. CI/CD promotion: CodePipeline + CodeBuild + CodeDeploy
Use CodePipeline to orchestrate stages, CodeBuild for deterministic build/test/package work and CodeDeploy for deployment lifecycle/traffic shifting where applicable. Produce immutable artifacts once and promote the same artifact through environments. Avoid rebuilding separately for production.

Separate pipeline orchestration role, build service role and deployment role. For cross-account delivery, assume narrowly scoped roles in target accounts. Encrypt artifact stores, restrict artifact access and ensure logs do not expose secrets. Use approvals or policy gates for sensitive production promotion.

**Operations:** trace a release by source revision, artifact digest, pipeline execution, deployment ID and runtime version. A green pipeline is not proof of application health: verify target health, smoke tests and business-level indicators. Rollback must point to a known-good immutable artifact.

## 7. DNS and hybrid network integration
For hybrid environments, decide which DNS zones are authoritative in AWS and on-premises. Route 53 Resolver inbound endpoints allow on-premises resolvers to query VPC names; outbound endpoints and forwarding rules allow VPC clients to resolve selected on-premises domains. Ensure routing, security groups, IP capacity and DNS forwarding paths are designed together.

Private hosted zones only resolve in associated VPC contexts. Overlapping private zones can shadow records and create confusing split-horizon behavior. Test from each resolver location and document delegation ownership.

## 8. Backup and recovery architecture
Define service-level RPO and RTO before selecting schedules. Identify application consistency requirements, dependency ordering, KMS key access, destination account/region and network prerequisites. Cross-account copies protect against some account-level threats but do not replace immutable vault controls or independent recovery credentials.

A restore test should measure the entire service recovery: restore data, provision compute/network, restore secrets/keys, re-establish DNS, validate application consistency and measure time to service. Record actual RPO/RTO and compare against objectives.

## 9. Interview design method
For any architecture prompt, answer in this order:
1. Clarify workload, data sensitivity, scale, availability, RTO/RPO and cost envelope.
2. Draw request/data flow and identify trust boundaries.
3. Explain service choices and rejected alternatives.
4. Cover identity, encryption, network and audit.
5. Describe scaling, retries, caching, quotas and failure isolation.
6. Define metrics, logs, alarms and incident response.
7. Explain deployment, rollback, backup and restore testing.
8. Estimate cost drivers and identify assumptions to validate.

## Production review checklist
- [ ] Every workload has a dedicated identity and least-privilege permissions.
- [ ] Public and private network/DNS paths are explicit.
- [ ] Secrets and encryption keys have named owners and rotation/recovery plans.
- [ ] Async consumers are idempotent and have DLQ/redrive controls.
- [ ] Database failover, backup and restore are tested from application perspective.
- [ ] CI/CD promotes immutable artifacts and verifies runtime health.
- [ ] Organization guardrails, audit and Config coverage are monitored.
- [ ] Quotas, cost alerts, retention and cleanup are documented.
