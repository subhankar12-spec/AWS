# CloudTrail — Production Scenarios and Hands-on Labs

## Scenarios
1. **Unexpected IAM policy attached:** Find AttachRolePolicy/PutRolePolicy event, principal/session, source IP, request parameters and related AssumeRole event.
2. **S3 object deleted but no event:** Confirm data event selector existed for bucket/prefix at incident time; CloudTrail cannot reconstruct unrecorded events.
3. **Trail stopped:** Investigate StopLogging/DeleteTrail and identity, restore coverage, alert and assess audit gap.
4. **Events missing in central bucket:** Check organization trail status, S3 bucket policy, KMS key, Region, selector and delivery errors.
5. **Suspicious role assumption:** Correlate STS event, IdP/federation context, session issuer, source IP, user agent and downstream calls.
6. **Log integrity concern:** Validate digest chain and restrict archive account access; preserve evidence.
7. **Data event bill spike:** Review selectors, resource scope, read/write selection and ingestion; preserve required audit coverage.

## Labs
CloudTrail management event history is available, while trail delivery, data events, Lake and log storage can incur charges. Use a sandbox and short retention.

### Lab A — Look up events
```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=CreateAccessKey
```
Inspect CloudTrailEvent JSON carefully; redact identifiers before sharing.

### Lab B — Build an investigation timeline
Choose a harmless test IAM action in sandbox. Record principal, time, API, source IP, request and result. Correlate role assumption with follow-on action.

### Lab C — Audit architecture
Draw member accounts → organization trail → protected S3 archive → KMS → security monitoring. Mark who can read, configure, delete and validate logs.

### Lab D — Detection design
Write event patterns for trail tampering, IAM policy changes and public bucket exposure. Define severity, false-positive context and response owner.

Completion: distinguish management/data events, trace sessions, protect audit data and explain coverage gaps.