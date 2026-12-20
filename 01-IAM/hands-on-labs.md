# AWS IAM Hands-on Labs

> **Cost and safety:** Core IAM usage has no additional charge. Integrated services in optional extensions may incur charges. Use an authorized sandbox account, never production credentials, and clean up only resources created by the lab.

## Lab 0 — Safe workstation setup

Prerequisites: AWS CLI v2 and an approved sandbox role.

```bash
aws --version
aws configure list
aws sts get-caller-identity
```

Do not paste credentials into this file, shell history, Git, screenshots or chat. Prefer IAM Identity Center, role-based access or another approved temporary-credential mechanism.

## Lab 1 — Inspect an IAM role

```bash
export ROLE_NAME="ExampleRole"
aws iam get-role --role-name "$ROLE_NAME"
aws iam list-attached-role-policies --role-name "$ROLE_NAME"
aws iam list-role-policies --role-name "$ROLE_NAME"
```

For a managed policy:

```bash
aws iam get-policy --policy-arn "POLICY_ARN"
aws iam get-policy-version --policy-arn "POLICY_ARN" --version-id "v1"
```

**Tasks:** Identify trust policy; explain who can assume role; list managed/inline policies; explain role permissions and external guardrails.

## Lab 2 — Review a least-privilege S3 policy

Create `s3-read-prefix.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ReadReleaseObjects",
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::REPLACE_WITH_BUCKET/releases/*"
  }]
}
```

Validate JSON locally, review ARN scope, then use policy simulator or sandbox role to test intended and unintended requests.

**Tasks:** Explain why ListBucket is absent; add it only if required using bucket ARN and prefix condition; identify KMS authorization if SSE-KMS is enabled.

## Lab 3 — Identify active credential chain

```bash
aws sts get-caller-identity
aws configure list
env | grep '^AWS_' || true
```

**Tasks:** Identify active provider; confirm account and role ARN; explain environment variable precedence; never print secret keys or session tokens.

## Lab 4 — Cross-account role design

Use two sandbox accounts only with explicit authorization in both.

**Target account:** Create role trust for a specific caller role.  
**Caller account:** Grant `sts:AssumeRole` on exact target role ARN.

```bash
aws sts assume-role \
  --role-arn "arn:aws:iam::ACCOUNT_B:role/TargetReadOnlyRole" \
  --role-session-name "iam-lab-session"
```

The response contains temporary credentials. Do not paste or store them. Prefer approved profile/SDK credential process for experiments.

**Tasks:** Remove caller permission and observe; restore it, remove target trust and observe; explain why both sides matter.

## Lab 5 — GitHub Actions OIDC design review

Draw the flow:

```text
GitHub workflow
   | OIDC token (aud + sub)
   v
AWS STS AssumeRoleWithWebIdentity
   | validates provider + role trust
   v
Temporary role credentials
   v
Narrow deployment permissions
```

**Tasks:** Write trust policy for one repo/branch; explain trust versus permissions; identify subject claim changes for protected environments; confirm `id-token: write`; avoid wildcard subject shortcuts.

## Lab 6 — EKS workload identity design (no cluster required)

Compare using official documentation:

| Topic | IRSA | EKS Pod Identity |
|---|---|---|
| Trust | OIDC provider + web identity | Pod Identity association/agent |
| Workload selector | Service account identity | Namespace/service account association |
| Credential delivery | Web identity token flow | Pod Identity Agent |
| Dependency | OIDC provider/trust setup | Supported EKS platform/agent |
| Permissions | IAM role policy | IAM role policy |

**Tasks:** Draw pod-to-STS-to-AWS-service flow; explain why node role is not universal app permission set; design role for a workload that reads one secret.

## Cleanup and completion

- Delete only resources created by the lab.
- Do not delete shared or service-linked roles.
- Do not change organization SCPs or production trust policies for practice.
- Remove temporary access keys created for an authorized exercise.
- Record principal, policy, test result and cleanup evidence.

Completion checklist:
- [ ] Identify active AWS principal.
- [ ] Explain trust policy versus permissions policy.
- [ ] Scope S3 actions to bucket/object ARNs correctly.
- [ ] Explain explicit deny, implicit deny, SCP and permissions boundary.
- [ ] Explain EC2 instance profile and IMDS.
- [ ] Distinguish ECS task and execution roles.
- [ ] Explain IRSA and EKS Pod Identity.
- [ ] Design GitHub Actions OIDC trust.
- [ ] Diagnose AccessDenied without broad administrator access.