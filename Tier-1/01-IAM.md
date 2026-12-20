# AWS IAM — Core Identity and Access Engineering Handbook

> **Audience:** DevOps, Cloud and Platform Engineers. This guide consolidates the existing IAM handbook, labs, scenarios and interview bank into one reference. Treat examples as patterns to validate in your own account.

## How to use this guide

Study the mental model first. Then work through the labs using a sandbox role, test both allowed and denied behavior, and use the scenario workbook to practice diagnosis. Production patterns and lab simplifications must remain clearly separated.



---

# Consolidated source: Core engineering handbook

# AWS IAM Engineering Handbook

> **Audience:** DevOps / Cloud Engineers with approximately 3–6 years of infrastructure experience.  
> **Goal:** Design, implement, review, secure and troubleshoot AWS access in production.  
> **Important:** Treat examples as patterns to adapt and validate, not drop-in account configuration.

## Contents
1. Mental model and architecture
2. Authentication, authorization and ARNs
3. IAM identities
4. Policy language and policy types
5. Policy evaluation and guardrails
6. Roles, STS and temporary credentials
7. Cross-account access
8. Workload identity: EC2, ECS, EKS and CI/CD
9. Workforce federation
10. Security, governance and audit
11. AccessDenied troubleshooting
12. Terraform engineering pattern
13. Production checklist
14. Common misconceptions
15. Official references

---

## 1. Mental model and architecture

AWS Identity and Access Management (IAM) is the authorization control plane used by AWS services to decide whether a principal can perform an action on a resource under the current request context.

A useful model:

**Principal + Action + Resource + Context → Allow or Deny**

- **Principal:** identity making the request: IAM role session, federated identity, IAM user, AWS service principal, etc.
- **Action:** API operation such as `s3:GetObject`, `ec2:DescribeInstances` or `eks:DescribeCluster`.
- **Resource:** target AWS resource, represented by an ARN when supported.
- **Context:** request attributes such as source IP, VPC endpoint, tags, Region, organization ID, MFA state or principal ARN.

IAM is not simply a directory of users. It is a policy evaluation system integrated with AWS API authorization. Some services also have their own authorization layers: Kubernetes RBAC inside EKS, database-native users, and application-level permissions.

### Why IAM matters to DevOps

IAM is involved when:
- An engineer signs in and assumes an operational role.
- Terraform authenticates and creates AWS resources.
- GitHub Actions exchanges an OIDC token for temporary AWS credentials.
- EC2 obtains credentials through an instance profile.
- A pod obtains credentials through IRSA or EKS Pod Identity.
- An AWS service assumes a service role.
- A security account audits activity across member accounts.

A failed deployment, secret retrieval, image pull, log write or Terraform apply may be an authorization failure rather than an application defect or network outage.

### Core building blocks

| Component | Responsibility |
|---|---|
| User | Persistent IAM identity; avoid for routine human access |
| Group | Organizes IAM users and attaches identity policies |
| Role | Assumable identity that provides temporary credentials |
| Policy | JSON document describing permissions or restrictions |
| STS | Issues temporary security credentials |
| Identity provider | Establishes trust with an external identity system |
| Permissions boundary | Maximum permissions identity policies can grant |
| SCP | Organization-level maximum-permission guardrail |
| Resource policy | Policy attached to a resource |
| Access Analyzer | Helps identify external access and validate policies |

## 2. Authentication, authorization and ARNs

**Authentication** establishes who the caller is. **Authorization** determines whether that caller can perform a requested operation. Successful console sign-in does not imply access to every AWS API.

At a high level:
1. Caller obtains credentials through an approved mechanism.
2. Caller signs an AWS API request.
3. AWS identifies the principal and evaluates applicable policies and controls.
4. The service performs the request or returns an authorization error.

### ARN anatomy

A common ARN format is:

`arn:partition:service:region:account-id:resource`

Examples:
- IAM role: `arn:aws:iam::123456789012:role/platform/DeployRole`
- S3 bucket: `arn:aws:s3:::company-artifacts`
- S3 object: `arn:aws:s3:::company-artifacts/releases/app.zip`
- EC2 instance: `arn:aws:ec2:ap-south-1:123456789012:instance/i-0123456789abcdef0`

IAM is global, so IAM ARNs normally have an empty Region field. S3 bucket/object ARNs also have empty Region and account fields. Some actions support resource-level permissions; others require `Resource: "*"`. Check the service authorization reference for each action/resource pair.

## 3. IAM identities

### IAM users
A persistent identity in one AWS account. It may have a console password and/or access keys. Modern workforce access should generally use federation and roles; workloads should use role-based temporary credentials. If a legacy integration requires an IAM user, scope permissions, document the exception, monitor and rotate credentials, and define a migration plan.

### IAM groups
Collections of IAM users used to simplify permission assignment. Groups cannot be assumed and cannot contain roles. They are not a substitute for role-based access.

### IAM roles
An assumable identity. A role has two distinct policy concerns:
1. **Trust policy:** who may assume the role?
2. **Permissions policies:** what may the resulting role session do?

A role is not inherently a “human role” or an “EC2 role”; the trust relationship determines which principals can assume it.

### Service-linked roles
Some AWS services create and manage service-linked roles for integrations. Do not modify or delete one casually; first understand the service dependency and AWS documentation.

### User versus role

| User | Role |
|---|---|
| Persistent identity | Assumable identity |
| May use long-lived keys | Issues temporary credentials |
| Credential lifecycle needs active management | Session credentials expire |
| Often tied to one account | Can be assumed by trusted principals |
| Avoid for modern workloads | Preferred for workloads and federation |

## 4. Policy language and policy types

A policy is a JSON document. Common elements:
- `Version`: policy language version, normally `2012-10-17`.
- `Statement`: one or more statements.
- `Effect`: `Allow` or `Deny`.
- `Action` / `NotAction`: API operations covered.
- `Resource` / `NotResource`: resources covered.
- `Condition`: request-context constraints.
- `Sid`: optional statement identifier.
- `Principal`: used in resource-based and trust policies, not ordinary identity policies.

### Identity-based policies
Attached to a user, group or role:
- **AWS managed:** maintained by AWS.
- **Customer managed:** created and maintained in your account; reusable.
- **Inline:** embedded directly in one identity.

Customer-managed policies are often easier to reuse, review and govern. Inline policies can suit tightly coupled permissions, but their lifecycle follows the identity.

### Resource-based policies
Attached to supported resources such as S3 buckets, SQS queues, SNS topics, KMS keys and Lambda functions. They identify principals that may access the resource. Cross-account access commonly involves both caller-side permission and target-side trust/resource policy configuration.

### Trust policies
A role trust policy is a resource-based policy defining which principals may call an assume-role or federation action.

Example trust policy for a role trusted by a specific AWS account principal:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "TrustPlatformAccount",
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::111122223333:root"},
    "Action": "sts:AssumeRole",
    "Condition": {"StringEquals": {"sts:ExternalId": "platform-automation"}}
  }]
}
```

The account principal identifies the trusted account; it does not automatically mean every identity in that account can assume the role. The caller also needs permission to call `sts:AssumeRole` on the target role. External ID is useful in third-party confused-deputy scenarios; it is not a password.

### Conditions
Conditions can restrict requests by Region, principal, source IP, VPC endpoint, organization, MFA state, tags or other context. Common keys/operators:
- `aws:RequestedRegion`
- `aws:PrincipalArn`
- `aws:PrincipalOrgID`
- `aws:SourceIp`
- `aws:SourceVpce`
- `aws:MultiFactorAuthPresent`
- `aws:ResourceTag/<key>`
- `aws:RequestTag/<key>`
- `StringEquals`, `StringLike`, `ArnLike`, `Bool`, `IpAddress`, `Null`

Negated operators and missing context keys can behave unexpectedly. Test condition logic before production rollout.

### Example: read objects under one S3 prefix

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListReleasePrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::company-artifacts",
      "Condition": {"StringLike": {"s3:prefix": ["releases", "releases/*"]}}
    },
    {
      "Sid": "ReadReleaseObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-artifacts/releases/*"
    }
  ]
}
```

Listing a bucket and reading an object are different API actions and use different resource scopes. Include listing only when the application needs it.

## 5. Policy evaluation and guardrails

A dependable baseline:
1. An applicable explicit `Deny` overrides an `Allow`.
2. An applicable `Allow` is required.
3. Missing permission normally results in implicit deny.
4. Additional controls can limit or block an otherwise allowed request.

Do not apply one oversimplified intersection formula to every request. Resource policy behavior varies with principal type, account relationship and service. KMS key policies have important service-specific behavior.

| Policy/control | Purpose |
|---|---|
| Identity-based policy | Grants actions to an identity |
| Resource-based policy | Grants access on a resource to principals |
| Permissions boundary | Caps permissions granted by identity policies |
| SCP | Caps permissions available to principals in member accounts |
| Session policy | Further restricts a role session |
| VPC endpoint policy | Controls requests through a specific endpoint |
| KMS key policy | Central authorization policy for a KMS key |

### Permissions boundaries
A boundary does not grant permissions. It defines the maximum permissions an identity-based policy can grant to a user or role.

### Service control policies
SCPs are AWS Organizations guardrails. They define the maximum permissions available to principals in member accounts; they do not grant permissions. They do not apply to the management account in the same way as member accounts.

Typical uses: restrict Regions, protect security services, prevent leaving the organization, and protect central logging controls.

### Session policies
A session policy can further restrict a particular role session. It cannot grant permissions beyond the role's permissions.

### VPC endpoint policies
An endpoint policy is an additional filter on requests that pass through a particular endpoint. It does not replace identity or resource policies.

### KMS authorization
KMS key policies are central to key authorization. A key policy may directly authorize principals or enable IAM policies in the account to authorize key use. Grants and service integrations may also participate. For KMS AccessDenied, inspect key policy, IAM policies, grants, encryption context and caller identity.

## 6. Roles, STS and temporary credentials

AWS Security Token Service (STS) issues temporary credentials, typically access key ID, secret access key, session token and expiration timestamp. Temporary credentials are still secrets while valid. Never print them in logs or commit them.

### AssumeRole flow
1. Caller authenticates using current credentials.
2. Caller is authorized to call `sts:AssumeRole` on the target role.
3. Target trust policy accepts the caller and required conditions.
4. STS returns temporary credentials.
5. Caller signs subsequent API requests with the assumed-role credentials.
6. Credentials expire and must be refreshed or replaced.

Useful command:

```bash
aws sts get-caller-identity
```

Run it before sensitive operations to confirm account and principal.

### Important STS concepts
- `AssumeRole`: assume an IAM role.
- `AssumeRoleWithWebIdentity`: exchange a web identity token for role credentials.
- `AssumeRoleWithSAML`: exchange a SAML assertion for role credentials.
- `GetCallerIdentity`: identify the principal represented by current credentials.
- **Role session name:** audit-friendly session identifier; not a password.
- **External ID:** confused-deputy mitigation in some third-party access patterns; not a substitute for least privilege.
- **Role chaining:** assuming a role using credentials from an already assumed role session; duration constraints apply.

Session duration is governed by role configuration and the STS/federation flow. Check the current API and role settings rather than hardcoding assumptions.

## 7. Cross-account access

Common pattern: a caller in Account A assumes a role in Account B.

Example:
- Account A: tooling account, caller role `DeploymentRunner`.
- Account B: production account, target role `ProductionReadOnly`.

Target account B:
- Trust policy on `ProductionReadOnly` trusts the intended principal from A.
- Conditions restrict the intended caller.

Caller account A:
- `DeploymentRunner` identity policy allows `sts:AssumeRole` on the exact target role ARN.

The target role's permissions determine what the resulting session can do in B.

Production safeguards:
- Separate production and non-production accounts.
- Dedicated deployment, operations, audit and emergency roles.
- Restrict trust to exact principals where practical.
- Use external IDs for appropriate third-party patterns.
- Log role assumptions centrally.
- Avoid wildcard trust unless the full condition model is deliberate and reviewed.

## 8. Workload identity: EC2, ECS, EKS and CI/CD

**Workloads should obtain short-lived credentials from an identity mechanism, not from embedded static access keys.**

### EC2 instance profiles
An instance profile is the container through which an IAM role is associated with an EC2 instance. Applications obtain temporary credentials through the Instance Metadata Service (IMDS).

Production practices:
- Attach a narrowly scoped role.
- Require IMDSv2 where compatible.
- Restrict metadata access from untrusted processes/containers.
- Never bake credentials into AMIs, user data, images or application config.
- Review role permissions as part of the instance threat model.

### ECS task role versus execution role
- **Task role:** AWS permissions available to application code in the task.
- **Task execution role:** permissions used by ECS agent/platform for tasks such as image pulls and log publishing.

Do not give application code platform permissions it does not need.

### EKS: IRSA and EKS Pod Identity
**IRSA (IAM Roles for Service Accounts):**
- Uses the cluster OIDC identity provider.
- Trust policy binds an IAM role to a Kubernetes service account identity.
- Pods using that service account can obtain credentials through web identity federation.

**EKS Pod Identity:**
- Uses the EKS Pod Identity Agent and an association between a Kubernetes service account and IAM role.
- Provides a managed integration for delivering temporary credentials.

Both patterns avoid static credentials in pods. Choose based on EKS version/platform support, agent/add-on requirements, operational model and service integrations. Do not use the node role as a universal permission set for every pod; unrelated workloads should not inherit the same broad application permissions.

### GitHub Actions OIDC
Configure GitHub as an OIDC identity provider. A workflow requests an OIDC token and exchanges it with STS for temporary AWS credentials.

Controls:
- Restrict `aud` to the expected audience.
- Restrict `sub` to the intended repository, branch, tag or protected environment.
- Avoid trusting every repository in an organization unless intentional.
- Give the role only required deployment permissions.
- Separate build and environment deployment roles where appropriate.
- Protect production with environment approvals and branch protection.
- Prefer OIDC over long-lived AWS access keys in GitHub secrets.

Example trust policy for one repository and branch (replace placeholders):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "GitHubMainBranchOnly",
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:ORG/REPO:ref:refs/heads/main"
      }
    }
  }]
}
```

This trust policy defines who can assume the role. The role permissions policy separately defines what the workflow can do.

## 9. Workforce federation

For human access, prefer a centralized identity source and temporary role sessions:
- IAM Identity Center for workforce access across multiple AWS accounts.
- SAML federation with an enterprise identity provider.
- OIDC federation for supported identity providers.
- Cross-account role assumption for delegated administration.

Separate authentication/MFA, account and permission-set assignment, role session permissions, privileged approval and offboarding. An IAM Identity Center user is not the same thing as an IAM user.

## 10. Security, governance and audit

### Least privilege lifecycle
1. Define the task and workload.
2. Identify required API calls and resources.
3. Create a narrowly scoped policy.
4. Test normal and failure paths.
5. Observe activity with CloudTrail and policy analysis tools.
6. Remove unused permissions.
7. Revisit after application/platform changes.

### Privileged access and MFA
Require MFA for privileged human access using the chosen federation design. Separate routine and administrative roles. Keep emergency access documented, monitored and tested.

### Access Analyzer
IAM Access Analyzer can identify external access on supported resources, validate policies and help generate policy recommendations from observed activity in supported workflows. It does not replace architecture review or runtime testing.

### Credential hygiene
- Prefer temporary credentials.
- Never commit access keys or tokens.
- Avoid passing secrets in command-line arguments or logs.
- Use secret scanning; revoke exposed credentials promptly.
- Inventory and rotate unavoidable long-lived credentials.
- Review stale identities and unused keys.

### Audit
Use CloudTrail to investigate IAM and STS activity, including role assumptions and policy changes. Centralize logs in a protected audit account, restrict deletion and alert on high-risk changes: disabling trails, broadening trust, attaching broad policies or creating access keys.

## 11. AccessDenied troubleshooting

Do not immediately attach `AdministratorAccess`. Diagnose the exact principal, action, resource and context.

### Repeatable workflow
1. **Identify caller:** `aws sts get-caller-identity`.
2. **Confirm account and Region:** inspect CLI profile, environment variables and Region.
3. **Capture exact denied action:** read service error and CloudTrail event.
4. **Identify resource ARN:** verify account, Region, resource path and ARN form.
5. **Inspect identity policies:** managed, inline and group policies as applicable.
6. **Inspect trust policy:** if role assumption or federation failed.
7. **Inspect limiting controls:** SCP, boundary, session policy, resource policy, endpoint policy and service-specific policy.
8. **Inspect conditions:** principal ARN, source IP, endpoint, tags, MFA, organization, Region, encryption context and missing keys.
9. **Reproduce minimally:** use a non-production resource and intended role.
10. **Fix the narrowest layer:** do not broaden unrelated permissions.

### Common failure matrix

| Symptom | Inspect |
|---|---|
| `sts:AssumeRole` denied | Caller policy, target trust, principal ARN, external ID, MFA/conditions |
| S3 `ListBucket` denied | Bucket ARN, prefix condition, bucket policy, SCP, endpoint policy |
| S3 `GetObject` denied | Object ARN, bucket policy, KMS authorization if encrypted |
| KMS decrypt denied | Key policy, IAM policy, grant, encryption context, service integration |
| EC2 app cannot call AWS API | Instance profile, role, IMDS reachability, credential provider chain |
| Pod cannot access AWS API | Service account, IRSA/Pod Identity, trust, agent/OIDC, role permissions |
| GitHub workflow cannot assume role | OIDC provider, audience, subject claim, workflow context, trust |
| Terraform AccessDenied | Actual execution principal, denied action, dependent service permissions, SCP/boundary |
| Works in one account only | Account-specific SCP, trust, resource policy, Region, endpoint or key policy |

### Useful CLI

```bash
aws sts get-caller-identity
aws iam get-role --role-name ExampleRole
aws iam list-attached-role-policies --role-name ExampleRole
aws iam list-role-policies --role-name ExampleRole
aws iam get-role-policy --role-name ExampleRole --policy-name ExampleInlinePolicy
aws iam get-policy --policy-arn arn:aws:iam::123456789012:policy/ExamplePolicy
aws iam get-policy-version --policy-arn arn:aws:iam::123456789012:policy/ExamplePolicy --version-id v1
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole
```

The policy simulator is useful for targeted analysis but is not a perfect representation of every service-specific runtime authorization path.

## 12. Terraform engineering pattern

Teaching example: EC2 workload role with narrowly scoped S3 object read access. Pin provider versions deliberately in a real project and use protected remote state.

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

variable "aws_region" {
  type    = string
  default = "ap-south-1"
}

provider "aws" {
  region = var.aws_region
}

data "aws_iam_policy_document" "trust" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "workload" {
  name               = "example-workload-role"
  assume_role_policy = data.aws_iam_policy_document.trust.json
  description        = "Least-privilege role for an example EC2 workload."
}

data "aws_iam_policy_document" "permissions" {
  statement {
    sid       = "ReadReleaseObjects"
    effect    = "Allow"
    actions   = ["s3:GetObject"]
    resources = ["arn:aws:s3:::example-artifacts/releases/*"]
  }
}

resource "aws_iam_policy" "permissions" {
  name   = "example-workload-s3-read"
  policy = data.aws_iam_policy_document.permissions.json
}

resource "aws_iam_role_policy_attachment" "permissions" {
  role       = aws_iam_role.workload.name
  policy_arn = aws_iam_policy.permissions.arn
}

resource "aws_iam_instance_profile" "workload" {
  name = "example-workload-instance-profile"
  role = aws_iam_role.workload.name
}
```

Review points:
- This grants `s3:GetObject`, not `s3:ListBucket`.
- If listing is required, add a separate bucket ARN statement with prefix conditions.
- SSE-KMS may require KMS permissions and a compatible key policy.
- Trust and permissions policies are separate.
- Use encrypted, access-controlled remote state and locking appropriate to the backend/version.
- Do not embed credentials in provider configuration; use an approved role-based credential chain.
- Add policy validation, static analysis, plan review and deployment approvals.
- Avoid managing the same IAM attachment through multiple Terraform states.

## 13. Production design checklist

### Human access
- [ ] Prefer federation / IAM Identity Center over long-lived IAM users.
- [ ] Enforce MFA and privileged access controls.
- [ ] Separate production access from routine development.
- [ ] Review and remove access during offboarding.

### Workload access
- [ ] EC2 uses instance profiles, not embedded keys.
- [ ] ECS task role is separate from execution role.
- [ ] EKS uses IRSA or EKS Pod Identity where appropriate.
- [ ] CI/CD uses OIDC federation where supported.
- [ ] Workloads receive only required permissions.

### Policy engineering
- [ ] Trust and permissions policies are reviewed separately.
- [ ] Resource ARNs and action scopes are correct.
- [ ] Conditions, including missing-key behavior, are tested.
- [ ] Explicit denies and organization guardrails are understood.
- [ ] Wildcards have documented justification.
- [ ] Policy changes are version-controlled and reviewed.

### Governance
- [ ] CloudTrail is enabled and protected centrally.
- [ ] Access Analyzer and credential reviews are operational.
- [ ] High-risk IAM changes trigger alerts.
- [ ] Break-glass access is documented and tested.
- [ ] Recovery from accidental lockout is understood.
- [ ] Changes are tested in non-production first.

## 14. Common misconceptions

1. **“A role is a user without a password.”** No. A role is an assumable identity that provides temporary credentials.
2. **“The trust policy defines what the role can do.”** No. It defines who may assume it; permissions policies define what the session can do.
3. **“SCPs grant permissions.”** No. They set maximum permissions in member accounts.
4. **“A boundary grants permissions.”** No. It limits what identity policies can grant.
5. **“If IAM allows it, the API must work.”** No. Other applicable controls and service authorization can still deny it.
6. **“An instance profile is the role.”** No. It is the EC2 mechanism used to associate the role.
7. **“External ID makes a role secure.”** No. It mitigates a particular confused-deputy risk.
8. **“AdministratorAccess is a troubleshooting fix.”** No. It hides the missing permission and expands blast radius.
9. **“A bucket policy replaces IAM.”** No. It is one layer in the authorization path.
10. **“Temporary credentials are harmless.”** No. Protect them until they expire.

## 15. Official references

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM JSON policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [STS API reference](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)
- [Cross-account role access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [EKS IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [GitHub Actions OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

## Study method

Explain each topic without notes, draw its trust/request flow, then troubleshoot a realistic failure. Be ready to explain security trade-offs and how you would validate changes safely.


---

# Consolidated source: Console and CLI labs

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


---

# Consolidated source: Interview questions and answers

# AWS IAM Interview Questions and Answers

> For DevOps / Cloud Engineers with approximately 3–6 years of experience. Use these as answer frameworks, not memorized scripts.

## Fundamentals

1. **What is AWS IAM?** IAM controls which principals can perform which actions on which resources under specified conditions.
2. **Authentication versus authorization?** Authentication establishes caller identity; authorization decides whether that caller may perform a requested action on a resource.
3. **What is an IAM user?** A persistent identity in an AWS account that may have console credentials and/or access keys. Roles and federation are generally preferred for modern access.
4. **What is an IAM group?** A collection of IAM users used to simplify permission assignment. Groups cannot be assumed and cannot contain roles.
5. **What is an IAM role?** An assumable identity with a trust policy and permissions policies. Assuming it gives a role session temporary credentials through STS.
6. **IAM user versus role?** A user is persistent and may use long-lived credentials; a role is assumed by a trusted principal and provides temporary credentials.
7. **What is an IAM policy?** A JSON document describing permissions or restrictions; common elements are Effect, Action, Resource and Condition.
8. **Managed versus inline policy?** Managed policies are standalone reusable objects; inline policies are embedded in one identity and have a lifecycle tied to it.
9. **What is a trust policy?** A role resource policy defining who may assume it and under what conditions; it does not define application permissions.
10. **What is STS?** AWS Security Token Service issues temporary credentials and supports role assumption and federation.
11. **What is an ARN?** An Amazon Resource Name identifies an AWS resource: `arn:partition:service:region:account-id:resource`.
12. **Explain least privilege.** Grant only actions, resources and conditions required for a defined task; validate usage and remove unnecessary permissions.
13. **What is explicit deny?** A policy statement with `Effect: Deny`; an applicable explicit deny overrides an allow.
14. **What is implicit deny?** The default when no applicable policy grants the requested permission.
15. **What is a service-linked role?** A role created and managed by an AWS service for a specific integration; modifying it casually can break service functionality.

## Policy and authorization depth

16. **Main IAM policy elements?** Version, Statement, Effect, Action/NotAction, Resource/NotResource, Condition and optional Sid. Principal is used in resource-based and trust policies.
17. **Identity-based versus resource-based policy?** Identity policies attach to users/groups/roles; resource policies attach to supported resources and specify principals that can access them.
18. **What is a permissions boundary?** A maximum-permissions guardrail for a user or role. It does not grant permissions; it limits what identity-based policies can grant.
19. **What is an SCP?** An Organizations policy that sets the maximum permissions available to principals in member accounts. It does not grant permissions.
20. **What is a session policy?** A policy supplied when creating a role session to further restrict that session; it cannot grant beyond the role.
21. **What is a VPC endpoint policy?** An additional policy controlling requests through a particular endpoint; it does not replace IAM or resource policies.
22. **Trust versus permissions policy?** Trust answers who can assume the role; permissions answer what the assumed session can do.
23. **Explain AssumeRole.** Caller is authorized to invoke STS AssumeRole, target trust accepts caller and conditions, and STS returns temporary credentials.
24. **What is role chaining?** Assuming a role using credentials from an already assumed role session; additional duration constraints apply.
25. **What is an external ID?** A value used in some third-party cross-account trust relationships to mitigate the confused-deputy problem; it is not a password.
26. **What is a role session name?** Caller-supplied identifier for an assumed-role session that improves auditability; not an authentication secret.
27. **What is an EC2 instance profile?** Container used to associate a role with EC2; applications retrieve temporary credentials through IMDS.
28. **Why use IMDSv2?** Adds a session-token-based request flow that mitigates certain metadata access risks; it is defense in depth.
29. **ECS task role versus execution role?** Task role grants AWS permissions to application code; execution role is used by ECS agent/platform operations such as image pulls and log publishing.
30. **IRSA versus EKS Pod Identity?** Both provide workload AWS credentials without static keys. IRSA uses OIDC web identity; Pod Identity uses an EKS agent and service-account association. Choose based on platform support and operational needs.
31. **How does GitHub Actions authenticate without AWS keys?** Use GitHub OIDC federation. Workflow requests a token and exchanges it with STS for temporary role credentials; restrict audience and subject claims.
32. **What is IAM Identity Center?** Workforce identity service for centrally managing access to multiple AWS accounts and applications, often integrated with an external identity provider.
33. **Explain confused deputy.** A deputy service has authority an attacker tricks it into using on their behalf. External IDs and scoped trust mitigate relevant cross-account patterns.
34. **What is the policy simulator?** Tool to evaluate how policies may affect a simulated request; it does not perfectly represent every service-specific runtime authorization path.
35. **What is Access Analyzer?** Toolset that identifies external access on supported resources, validates policies and can help generate least-privilege recommendations.

## Production troubleshooting

36. **A role cannot be assumed. What do you check?** Confirm caller identity; verify caller policy allows AssumeRole on exact target ARN; inspect target trust, principal, external ID, MFA/conditions and applicable SCP/boundary.
37. **EC2 gets AccessDenied on S3. How do you debug?** Confirm instance profile and caller identity; identify exact action and ARN; inspect identity policy, bucket policy, prefix conditions, SCP, endpoint policy and KMS authorization if SSE-KMS.
38. **EKS pod cannot read Secrets Manager. What do you inspect?** Service account, IRSA/Pod Identity, trust, agent/OIDC, caller identity inside pod, GetSecretValue, secret resource policy, KMS key policy, Region and CloudTrail.
39. **GitHub OIDC AssumeRole fails. Common causes?** Missing OIDC provider, wrong audience, subject mismatch for repo/branch/environment, incorrect role ARN, missing `id-token: write`, or incorrect trust conditions.
40. **Terraform suddenly receives AccessDenied. Process?** Identify actual Terraform principal, exact denied API/resource, role policies, SCP, boundary, resource policy, service dependencies and Region. Add only required permission after validation.
41. **S3 GetObject works but ListBucket fails. Why?** Separate actions and resource scopes: object ARN for GetObject, bucket ARN for ListBucket. Prefix conditions can restrict listing.
42. **Two roles have s3:GetObject but only one can read. Why?** Bucket policy, KMS key policy/grants, encryption context, SCP, boundary, session policy, endpoint policy or session conditions may differ.
43. **IAM allows an action but AWS returns AccessDenied. Why?** Explicit deny or another limiting control: SCP, boundary, session policy, resource policy, endpoint policy, KMS key policy or service-specific authorization.
44. **Developer can access production unexpectedly. Investigate?** Trace principal/session; inspect trust, policies, permission-set/group assignments, resource policies and chained role paths. Use CloudTrail to reconstruct assumption path.
45. **Stop EKS pods sharing broad node permissions?** Use IRSA or Pod Identity with dedicated workload roles. Keep node role focused on node/cluster operations and verify credential-provider behavior.
46. **User can describe EKS cluster but cannot list pods. Why?** AWS IAM for EKS APIs and Kubernetes RBAC are separate. Inspect EKS access entry/legacy mapping, cluster access policy, Kubernetes groups and RoleBindings.
47. **Design break-glass access.** Document emergency path with strong authentication, restricted membership, monitoring, time-bounded use where possible and post-incident review. Test recovery.
48. **Suspicious access-key use?** Identify key owner; inspect CloudTrail IP/user agent/Region and APIs; contain by deactivating/revoking if compromise is credible; rotate dependencies and preserve evidence.
49. **Restrict role to one S3 prefix.** Use ListBucket on bucket ARN with s3:prefix condition if needed, and GetObject/PutObject on object-prefix ARN. Add KMS only if required.
50. **Prevent permission sprawl?** Policy-as-code validation, peer review, boundaries where suitable, SCP guardrails, Access Analyzer, CloudTrail alerts, separation of duties and access reviews.

## Architecture and senior-level discussion

51. **Design IAM for a multi-account organization.** Separate accounts by environment/ownership, centralize workforce federation with IAM Identity Center, use role-based access, apply SCP guardrails, centralize audit/security services and control cross-account deployment roles.
52. **Design CI/CD permissions for dev/test/prod.** Use OIDC and separate roles per environment. Restrict trust to exact repository and branch/environment claims. Separate build from deployment permissions; protect production with approvals and branch controls.
53. **Manage permission sprawl?** Inventory identities/policies, use Access Analyzer and CloudTrail evidence, remove stale credentials, consolidate reusable policies, use guardrails where suitable and perform recurring access reviews.
54. **Resource policy grants role ARN versus role-session ARN?** They are different principal forms and can have different evaluation behavior, especially around implicit denies and limiting policies. Follow documented same-account/cross-account rules for the service.
55. **Design KMS access for an application.** Define key ownership and key policy deliberately; grant only required cryptographic operations; constrain resources/encryption context where supported; review grants and separate key administration from usage.
56. **Root user versus IAM administrator?** Root is the original account identity with unique account-level capabilities. Protect it with MFA and avoid routine use. IAM administrator is another principal still subject to applicable controls.
57. **Reduce automation blast radius?** Separate roles by stage/environment, scope actions/resources, use temporary federation, constrain trust claims, isolate accounts, protect state/secrets, require production approvals and monitor sessions.
58. **Safely roll out an SCP?** Model impact, test in sandbox OU/account, stage attachment, preserve recovery, monitor denied events and avoid denies that block security or account operations.
59. **Audit role assumptions?** Use CloudTrail STS events; correlate principal/session, source identity where configured, source IP, user agent, account and downstream API activity. Centralize logs and alert on anomalies.
60. **AWS IAM versus Kubernetes RBAC in EKS?** IAM authenticates AWS principals and authorizes AWS APIs. EKS integrates IAM identity with cluster access, while Kubernetes RBAC authorizes Kubernetes API operations. Permission to describe a cluster does not imply permission to list pods.

## Rapid revision

- Trust policy = who can assume; permissions = what session can do.
- Explicit deny overrides allow.
- SCP and permissions boundary are guardrails, not grants.
- STS issues temporary credentials.
- Instance profile associates role with EC2.
- ECS task role = application; execution role = platform.
- IRSA / Pod Identity = pod-level AWS identity.
- GitHub OIDC avoids stored AWS keys.
- EKS IAM access and Kubernetes RBAC are separate.
- S3 ListBucket and GetObject use different actions/resource scopes.
- SSE-KMS requires KMS authorization too.
- Diagnose using principal + action + resource + context.

## Answer structure

Define it, explain the mechanism/flow, give a production example, state the security trade-off, and describe troubleshooting evidence. Be ready to change one condition and reason about what breaks.


---

# Consolidated source: Production scenario workbook

# AWS IAM Production Scenario Workbook

For every scenario identify the **principal, action, resource and request context**. State assumptions, collect evidence and propose the narrowest safe correction. Never begin by attaching AdministratorAccess.

## 1. EC2 cannot read an S3 object
**Investigate:** Run `aws sts get-caller-identity` from the application environment; confirm instance profile/role; identify GetObject versus ListBucket; verify ARN/prefix; inspect identity policy, bucket policy, endpoint policy, SCP, boundary and KMS key policy for SSE-KMS.

**Likely correction:** Add missing permission on the exact object prefix or correct key authorization. Do not grant broad S3 access.

## 2. Cross-account AssumeRole fails
**Investigate:** Caller identity policy, target trust policy, principal ARN/account, external ID, MFA/source conditions, organization restrictions and caller-side boundaries/SCPs.

**Correction:** Fix both sides. Trust alone does not automatically authorize the caller to invoke AssumeRole.

## 3. GitHub Actions OIDC trust mismatch
**Investigate:** Workflow has `id-token: write`; IAM OIDC provider and audience; actual token subject; exact trust policy. Environment workflows may have a different subject format from branch workflows.

**Correction:** Scope trust to intended repository and deployment context. Do not replace a precise subject with a broad wildcard for convenience.

## 4. EKS pod inherits broad node-role permissions
**Risk:** A compromised or misconfigured pod may inherit access intended for unrelated workloads.

**Design:** Move application permissions to IRSA or EKS Pod Identity. Keep node role focused on node/cluster operations. Verify credential provider behavior before removing old permissions.

## 5. SSE-KMS objects fail while other S3 objects work
**Investigate:** KMS key policy, caller kms:Decrypt permission, grants, encryption context, key Region/account and actual role session.

**Correction:** Grant only the required KMS operation on the correct key with appropriate conditions. Avoid kms:*.

## 6. Terraform role worked yesterday, now denied
**Investigate:** Actual Terraform principal, exact denied API, SCP versions/inherited attachments, boundary, role policy and service dependencies.

**Correction:** Adjust intended guardrail or role permission through review. Do not bypass organization controls with a personal administrator identity.

## 7. EKS user can describe cluster but cannot list pods
**Explanation:** AWS IAM authorization for EKS APIs is distinct from Kubernetes RBAC.

**Investigate:** Current AWS identity, EKS access entry or legacy mapping, cluster access policy, Kubernetes groups and RoleBindings/ClusterRoleBindings.

## 8. Developer can unexpectedly assume production role
**Investigate:** Caller identity/session; target trust principals and wildcard conditions; caller policies; permission-set/group assignments; chained role path; CloudTrail assumption events.

**Remediate:** Narrow trust to approved principals, separate human and automation roles, use appropriate privileged-access approval and alert on production assumptions.

## 9. Pod cannot retrieve a Secrets Manager secret
**Investigate:** Workload identity association, trust, credential provider, GetSecretValue, secret resource policy, KMS key policy, Region, network connectivity and CloudTrail.

**Important:** Distinguish a network timeout from an authorization denial.

## 10. Policy deployment locks out operators
**Prevention:** Staged deployment, peer review, non-production testing, policy validation, protected admin roles and tested break-glass path.

**Recovery:** Use authorized recovery path, identify exact policy change, restore minimum access, preserve audit evidence and add regression tests.

## 11. Access key committed to a public repository
**Response:** Treat as compromised; identify owner/accounts; deactivate or revoke promptly; review CloudTrail; rotate dependent systems; remove secret from history as appropriate (history rewriting does not revoke key); add secret scanning.

## 12. Third-party vendor requests cross-account access
**Design:** Dedicated role with narrow permissions, trust only vendor's intended principal, unique external ID where appropriate, central logging, periodic review and revocation process.

**Avoid:** Trusting entire vendor account broadly or treating external ID as a password.

## 13. Role works in one Region but not another
**Investigate:** Service/Region support, ARN Region field, requested-region conditions, resource policies, endpoint availability and whether role scope includes target resource. IAM is global; many resources and endpoints are regional.

## 14. Application fails when temporary credentials expire
**Investigate:** SDK credential provider refresh behavior, expiration, static/environment credential overrides and application logs.

**Correction:** Use a supported SDK provider chain that refreshes credentials. Avoid manually exporting STS credentials into static environment variables for long-running processes.

## 15. VPC endpoint policy blocks a request
**Investigate:** Confirm request uses that endpoint and inspect its policy, then check identity/resource policies. Endpoint policy is an additional restriction on traffic through that endpoint.

## Scenario answer template
1. Clarify exact API call, environment and principal.
2. Prove identity with GetCallerIdentity.
3. Scope action, resource ARN, Region and request context.
4. Trace trust, identity, resource and limiting policies.
5. Collect error details, CloudTrail and policy analysis evidence.
6. Fix the smallest relevant policy/configuration surface.
7. Prevent recurrence with tests, monitoring and review.



---

# Deep engineering extension

This section turns the reference material above into a repeatable engineering method. Use it to reason about real production incidents and architecture reviews.

## Authorization decision trace

For every failed or unexpectedly successful request, build a trace with these fields:

| Field | Evidence to collect | Why it matters |
|---|---|---|
| Principal | `aws sts get-caller-identity`, CloudTrail `userIdentity` | Confirms the effective identity, not the identity you expected |
| Session | Assumed-role ARN, session name, source identity where configured | Explains how credentials were obtained |
| Action | Exact API operation from error/CloudTrail | Policies authorize API actions, not vague business tasks |
| Resource | Exact ARN and resource type | ARN scope and resource-level support vary by action |
| Context | Region, source IP, VPC endpoint, tags, MFA, org ID | Conditions can change the decision |
| Guardrails | SCP, boundary, session policy, endpoint policy | An allow may be limited by another control |
| Resource authorization | Bucket, queue, key or other resource policy | The target resource may independently control access |

Do not infer the missing permission from a generic console error. Capture the exact denied API call and test the smallest candidate change in a sandbox.

## Policy authoring and review workflow

1. Start with the workload's required business operations and map them to API calls.
2. Identify resource-level authorization support in the AWS Service Authorization Reference.
3. Scope each action to the narrowest supported ARN.
4. Add conditions only when their request context is guaranteed and tested.
5. Separate administrative actions (create/update policy, rotate keys) from runtime data-plane actions.
6. Validate JSON and policy grammar; run IAM Access Analyzer policy validation and the policy simulator where applicable.
7. Test both positive and negative cases: intended access succeeds; adjacent resource, action and account access fail.
8. Observe actual usage with CloudTrail and refine permissions. Absence of an event is not proof that a permission is unnecessary.
9. Review policy changes as code and retain a rollback path.

### Example: policy regression test matrix

| Test | Expected result |
|---|---|
| Read object under approved prefix | Allow |
| Read object in another prefix | Deny |
| List approved prefix (if required) | Allow |
| List entire bucket | Deny |
| Delete object | Deny |
| Assume role from approved CI subject | Allow |
| Assume role from another repository/branch | Deny |

## Trust policy design: common failure modes

- **Account root principal misunderstood:** trusting an account principal delegates the ability for that account to authorize its identities; it does not mean every identity automatically receives access.
- **Wildcard subject:** broad OIDC subject patterns can permit unintended repositories, branches or environments.
- **Wrong OIDC subject for environment jobs:** GitHub's subject claim differs when a protected environment is used; inspect the actual claim shape before writing trust.
- **External ID used as a secret:** external IDs help identify the intended third party in a confused-deputy defense; they do not replace scoped principals, permissions or credential protection.
- **Trust/permission confusion:** a trust policy allows assumption; the role's permission policies define the resulting session's AWS capabilities.
- **Service principal over-trust:** scope service roles with source ARN/account conditions where supported to reduce confused-deputy risk.

## Workload identity decision guide

| Workload | Preferred identity pattern | Key operational check |
|---|---|---|
| Human engineer | IAM Identity Center / federation | MFA, permission-set assignment, session duration and offboarding |
| EC2 application | Instance profile | IMDSv2, metadata reachability and role scope |
| ECS application | Task role | App receives task role, not execution role |
| EKS pod | IRSA or EKS Pod Identity | Service-account binding and credential provider inside pod |
| GitHub Actions | OIDC federation | Exact audience and subject restrictions |
| AWS service integration | Service role or service-linked role | Correct trust principal and service-specific source conditions |

Do not attach application permissions to a shared node or execution role merely because it makes a deployment work. Separate workloads by privilege and blast radius.

## Advanced troubleshooting runbook: AccessDenied

**Symptoms:** AWS API returns AccessDenied, AccessDeniedException, UnauthorizedOperation or an equivalent service error.

1. Reproduce with the same runtime identity and Region; do not substitute your administrator profile.
2. Run `aws sts get-caller-identity` and record account and assumed-role ARN.
3. Capture operation, resource ARN, request ID and timestamp.
4. Find the corresponding CloudTrail event. Some data events require explicit trail configuration.
5. Inspect identity policy and role trust separately.
6. Inspect resource policy, KMS key policy/grants, endpoint policy and service-specific authorization.
7. Check SCP inheritance, permissions boundary and session policy.
8. Evaluate condition keys for missing or unexpected context values.
9. Check whether the API supports resource-level permissions; some list/describe operations require `Resource: "*"`.
10. Apply the narrowest correction and rerun positive and negative tests.

**Do not** attach AdministratorAccess, remove an SCP, disable a boundary or make a resource public as a debugging shortcut.

## Production control plane and data plane separation

Separate the permissions used to create or change infrastructure from permissions used by applications at runtime. For example, a deployment role may update a Lambda function while the Lambda execution role reads one secret and writes to one log group. A CI role should not inherit application runtime permissions, and the runtime role should not be able to alter its own trust policy.

Use distinct accounts or roles for security administration, audit, networking, platform deployment and application workloads where the organization's scale warrants it. Apply separation of duties to key administration and sensitive data access.

## Operational evidence and audit

For privileged access, retain centralized CloudTrail records for role assumptions, policy changes, access-key lifecycle, federation configuration and security-control changes. Protect the log destination from modification by the same principals being audited. Alert on events such as:
- New access keys or console credentials for unexpected principals.
- Trust policies broadened to wildcard principals or subjects.
- Administrator policies attached to workload roles.
- CloudTrail, Config or security logging disabled.
- Changes to permission boundaries or organization guardrails.
- Unexpected production role assumptions or unusual Regions.

Correlate STS session events with subsequent API activity. A role ARN alone may not identify the human or workflow that initiated the session; use session names and source identity conventions where supported.

## Terraform engineering notes

Treat IAM as security-sensitive code:
- Pin the AWS provider to a reviewed version range and commit the dependency lock file.
- Prefer dedicated `aws_iam_policy` resources for reusable policies and `aws_iam_role` trust policies for explicit review.
- Avoid mixing inline and managed policy ownership without a clear lifecycle model.
- Use `jsonencode()` for policy documents where it improves correctness and maintainability.
- Validate with `terraform fmt -check`, `terraform validate`, a reviewed plan and policy validation.
- Keep Terraform state encrypted, access-controlled and versioned; state may contain sensitive configuration.
- Prevent concurrent policy writers and review replacement/deletion behavior.
- Never store access keys in Terraform variables or state as a way to authenticate the provider.

## Production readiness checklist

- [ ] Workforce access is federated and MFA-protected.
- [ ] Workloads use temporary credentials; long-lived keys have documented exceptions.
- [ ] Trust policies identify intended principals and constrain context.
- [ ] Runtime permissions are separate from deployment/admin permissions.
- [ ] Resource ARNs and action scopes are as narrow as supported.
- [ ] SCPs, boundaries and endpoint policies are understood and tested.
- [ ] KMS key policies and grants are reviewed independently.
- [ ] EKS pod identity is not inherited broadly from the node role.
- [ ] OIDC trust is constrained to approved repository and deployment context.
- [ ] CloudTrail and centralized audit are protected and monitored.
- [ ] AccessDenied runbooks use evidence rather than broad permission grants.
- [ ] Break-glass access is tested, monitored and periodically reviewed.

## Official references

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM JSON policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS service authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [GitHub OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)



---

# Advanced engineering deep dive — authorization reasoning and identity operations at scale

## 16. Treat authorization as a request-specific decision

An IAM decision is not made by searching for one policy that contains Allow. The engineer must identify the actual principal, action, resource and request context, then determine which policy layers apply. An applicable explicit Deny overrides an Allow. An implicit Deny remains when no applicable Allow exists. Boundaries and organization guardrails constrain the maximum permissions that can be exercised.

Before editing a policy, record:

| Dimension | Evidence to collect |
|---|---|
| Principal | Account, role ARN, assumed-role session ARN, source identity and session tags |
| Action | Exact API action, not merely the CLI command or console page |
| Resource | Exact resource ARN and whether the action supports resource-level permissions |
| Context | Region, source IP, VPC endpoint, organization ID, tags, MFA and relevant condition keys |
| Policy layers | Identity, resource, trust, session, boundary, SCP/RCP and endpoint policies |
| Service layer | KMS key policy, S3 ownership, EKS access/RBAC, database users or application authorization |

### A repeatable AccessDenied investigation

1. Run GetCallerIdentity in the exact environment that failed: shell, container, runner, pod or instance.
2. Capture the complete API error and request ID.
3. Verify account, Region, resource ARN and action.
4. Determine whether the failure occurred while assuming a role or after the role session was established.
5. Inspect explicit Deny statements first.
6. Inspect identity and resource policies.
7. Inspect boundaries, session policies, SCP/RCP and VPC endpoint policies.
8. Inspect service-specific authorization such as KMS or Kubernetes RBAC.
9. Correlate CloudTrail events and reproduce using the same principal and context.
10. Change the narrowest control and test both the intended Allow and a nearby Deny case.

Do not grant AdministratorAccess as a diagnostic shortcut. It hides the missing authorization edge and may turn a small deployment issue into a privilege-escalation path.

## 17. Understand what each policy type does

| Policy/control | Purpose | Grants permissions? |
|---|---|---|
| Identity policy | Grants actions to a user, group or role | Yes |
| Resource policy | Grants access to principals on a supported resource | Yes, subject to service rules |
| Trust policy | Defines who can assume a role | Grants assumption only |
| Permissions boundary | Caps identity-policy permissions | No |
| Session policy | Restricts an STS session | No |
| SCP | Sets maximum permissions for member-account principals | No |
| Resource control policy | Sets maximum permissions on supported resources in an organization | No |
| VPC endpoint policy | Restricts requests through an endpoint | No, not by itself |
| KMS key policy | Defines access to a KMS key and delegation | Yes, under KMS rules |

A trust policy is not the role's permissions policy. The principal needs permission to call AssumeRole and the target role must trust that principal. After assumption, the role session's permissions determine what downstream AWS APIs it can call.

Cross-account access should be treated as a two-sided relationship. The caller's account must allow the caller to make the request, and the resource-owning account must trust or authorize that caller. Applicable explicit Deny and guardrail controls can still block the request.

### NotAction and NotResource

NotAction means every action except the listed actions within the statement's scope. It does not mean “deny everything except.” The Effect and Resource scope still determine the outcome. NotResource similarly applies to every resource except those listed. Prefer explicit Action and Resource lists for normal workload policies. Use negated forms only when the complete logic is understood and tested.

## 18. STS sessions, role chaining and attribution

STS issues temporary credentials. SDK credential providers should retrieve and refresh these credentials; copying credentials manually into environment variables or files creates expiry and leakage risks.

Design session behavior deliberately:
- Request a duration appropriate to the workflow and security requirement.
- Understand role maximum session duration and the shorter duration constraint that applies to role chaining.
- Use meaningful session names without embedding sensitive data.
- Use source identity where supported to preserve attribution through role assumptions.
- Use session tags for ABAC only when the caller is trusted to assert those attributes.
- Constrain who may pass session tags and transitive tags.
- Use ExternalId for third-party confused-deputy mitigation where appropriate; it is not a password.

Role chaining is common in multi-account delivery systems but adds trust edges, session limits and audit complexity. Prefer direct federation into a destination role where practical. If a broker account is needed, document every hop, constrain target roles and log assumptions centrally.

## 19. Workforce identity and IAM Identity Center

For human access, prefer federation through a corporate identity provider and AWS IAM Identity Center over permanent IAM users and long-lived access keys.

A common access flow:
1. Employee authenticates to the corporate identity provider.
2. Corporate policy enforces authentication strength and MFA.
3. Identity Center maps the user/group to an account and permission set.
4. Identity Center provisions or uses the corresponding role in the target account.
5. The user obtains temporary console or CLI credentials.
6. CloudTrail records API activity under the assumed role session.

Design separate permission sets for read-only investigation, development, deployment, security operations, platform administration and emergency access. Group membership and account assignments must follow joiner/mover/leaver processes. Review session duration, reauthentication and emergency access independently of the normal identity-provider dependency.

Permission sets are not simply policies attached to an individual IAM user. Understand provisioning and propagation behavior before building automation around them.

## 20. Workload identity: EC2, ECS, EKS and CI/CD

### EC2 instance profiles

Attach an IAM role through an instance profile and use the SDK default credential provider chain. Require IMDSv2 where compatible, set hop limit deliberately and prevent untrusted local workloads from reaching metadata credentials. Never bake access keys into AMIs, user data or configuration files.

### ECS task role versus execution role

The task execution role is used by the ECS agent/platform for operations such as image pulls and log delivery depending on configuration. The task role supplies credentials to application code inside the task. Giving application code the execution role's permissions unnecessarily broadens the application trust boundary.

### EKS IRSA and Pod Identity

IRSA uses the cluster OIDC provider and a role trust policy constrained by token audience and service-account subject. EKS Pod Identity uses the Pod Identity Agent and an association between a Kubernetes service account and an IAM role; its trust and operational dependencies differ.

For either model:
- Use a dedicated service account and role for each workload boundary.
- Scope trust to the exact namespace and service account.
- Avoid wildcard subjects across namespaces.
- Treat Kubernetes RBAC and AWS IAM as separate authorization layers.
- Test from inside the actual pod and confirm GetCallerIdentity.
- Monitor trust-policy changes and unexpected role use.

Do not mix IRSA and Pod Identity setup instructions; they are distinct credential-delivery mechanisms.

### CI/CD OIDC federation

A CI platform can exchange a signed OIDC token for temporary AWS credentials through AssumeRoleWithWebIdentity. Constrain the exact OIDC provider, audience and supported identity claims such as repository, branch, environment or workflow identity. Avoid trusting an entire organization when only one repository should deploy.

Separate build, test, artifact publication and production deployment roles where permissions or approval boundaries differ. Combine AWS trust restrictions with source-control branch protection and environment approvals; neither layer replaces the other.

## 21. ABAC and tag governance

ABAC can reduce policy sprawl by comparing principal tags, resource tags and request tags. For example, a session with team=payments may access selected resources tagged team=payments.

This is safe only if tag provenance is trustworthy. If a developer can change a resource's ownership tag or assert a privileged session tag, they may be able to cross the intended boundary.

A production ABAC model needs:
1. Canonical tag keys and allowed values.
2. Restricted permissions to create, change and remove authorization tags.
3. Required-tag enforcement during provisioning.
4. Controls over who can assign principal/session tags.
5. Auditing and drift reconciliation.
6. Tests for missing tags, case sensitivity and unexpected values.
7. A documented exception process for shared infrastructure.

## 22. Multi-account governance and SCP rollout

A mature environment commonly separates organization management, security tooling, log archive, shared services, network and workload accounts. Keep routine workloads and security tooling out of the organization management account wherever possible.

SCPs are high-blast-radius guardrails. They do not grant permissions. A safe rollout process:
- Start with a small set of high-confidence restrictions.
- Test in a sandbox OU.
- Check effects on service-linked roles and required AWS service operations.
- Validate security, backup, logging and incident-response workflows.
- Stage rollout by OU and account.
- Maintain an approved emergency recovery path.
- Monitor AccessDenied events after each rollout.

Remember that SCP behavior differs for principals in the management account. Do not assume an SCP is a universal control over every identity in the organization.

## 23. IAM audit and evidence

Use CloudTrail management events for role, policy and trust changes; credential reports for IAM user credential hygiene; Access Analyzer for external access findings and policy validation; and Config/security tooling for drift and compliance evidence.

These tools are evidence inputs, not proofs that a policy is safe. Policy simulation may not reproduce every runtime context key, resource policy interaction or service-specific authorization check. Last-accessed information also has scope and reporting limitations. Verify the real request path.

## 24. Incident runbooks

### CI pipeline suddenly returns AccessDenied

1. Run GetCallerIdentity inside the failing job.
2. Confirm OIDC issuer, audience and subject claims.
3. Confirm the exact role ARN and target account.
4. Check CloudTrail for failed role assumption and downstream API call.
5. Compare trust and permissions policies with the last known-good version.
6. Check SCP, boundary, session policy and environment restrictions.
7. Confirm action, resource ARN and Region have not changed.
8. Roll back the narrowest recent policy change if evidence supports it.
9. Add regression tests for both the allowed deployment and forbidden identities.

### EC2 workload cannot retrieve a secret

1. Confirm the process is using the instance role rather than an unexpected environment credential.
2. Run GetCallerIdentity on the instance.
3. Verify the instance profile and role session.
4. Check secret ARN, Region and exact Secrets Manager action.
5. If customer-managed KMS is used, inspect key policy and KMS permissions.
6. Check DNS and VPC endpoint/network path if the API is unreachable.
7. Correlate CloudTrail events for Secrets Manager and KMS.
8. Verify the workload can still not read unrelated secrets after the fix.

### Developer unexpectedly has production access

1. Preserve evidence and identify the exact role session.
2. Review Identity Center group membership, account assignment and permission set.
3. Inspect cross-account trust and role-assumption paths.
4. Review ABAC tags and tag mutation permissions.
5. Check SCPs, resource policies and boundaries.
6. Remove the unauthorized assignment or trust path under incident procedure.
7. Review CloudTrail for the scope of access and data changes.
8. Add automated entitlement and policy regression checks.

### Terraform can create a resource but cannot pass its role

iam:PassRole is distinct from the permissions of the role being passed. Confirm the exact role ARN, receiving service, deployment principal permission and trust relationship. Constrain iam:PassedToService where supported. Do not grant PassRole on every role with Resource wildcard.

## 25. Terraform IAM module engineering

A reusable IAM module should expose a small, typed interface rather than accept arbitrary policy JSON from every caller without review. Include:
- Explicit trust principals and conditions.
- Reviewed permission policy documents.
- Narrow PassRole resources and receiving-service conditions.
- Optional permissions boundary where required by governance.
- Stable role naming and path conventions.
- Tags for owner, environment and purpose.
- Outputs for role ARN/name, never credentials.
- Policy validation and static analysis in CI.
- Separate provisioning roles from ordinary application deployment roles.
- Restricted Terraform state access.

A role-provisioning pipeline should test positive and negative authorization. A deployment role may update the intended service but must not be able to alter its own trust policy, attach arbitrary administrator policies or pass an unrelated privileged role.

### Example: narrow PassRole permission

    {
      "Version": "2012-10-17",
      "Statement": [{
        "Sid": "PassOnlyApplicationTaskRole",
        "Effect": "Allow",
        "Action": "iam:PassRole",
        "Resource": "arn:aws:iam::123456789012:role/application/PaymentsTaskRole",
        "Condition": {
          "StringEquals": {
            "iam:PassedToService": "ecs-tasks.amazonaws.com"
          }
        }
      }]
    }

This is illustrative. Confirm the service principal and exact role ARN for the integration being deployed.

## 26. Senior-level design questions

### Design access for 30 accounts and 400 engineers

Cover centralized workforce identity, group-to-permission-set mapping, account/OU boundaries, separation of production and non-production duties, time-bounded elevation where available, break-glass access, SCP guardrails, centralized audit, entitlement review and joiner/mover/leaver automation. Explain how access behaves when the corporate identity provider is unavailable.

### Prevent a compromised CI repository from taking over the organization

Constrain OIDC trust to exact repository and deployment context, separate environments and roles, require protected branches and approvals, isolate production accounts, deny organization administration and IAM privilege escalation to workload roles, log assumptions centrally and test denial boundaries. Explain why source-control controls and AWS IAM controls are both needed.

### Why can the policy simulator say Allow while the real API fails?

The simulator may not reproduce every request-context key, resource-policy interaction, organization control or service-specific authorization check. Confirm the real principal/action/resource/context, inspect CloudTrail and test the service-specific layer. Simulation is diagnostic evidence, not final authority.

## 27. IAM practical mastery checklist

You should be able to explain and demonstrate:
- Authentication versus authorization, trust and service-native authorization.
- Policy evaluation, explicit Deny, implicit Deny, boundaries, sessions and SCPs.
- Failed role assumption versus failed API call after assumption.
- Cross-account role design and resource-policy authorization.
- Workload identity for EC2, ECS, EKS and CI/CD without static keys.
- IRSA versus EKS Pod Identity.
- iam:PassRole and privilege-escalation prevention.
- Workforce federation and permission-set governance.
- CloudTrail and Access Analyzer evidence.
- ABAC tag provenance and privilege-escalation risks.
- Safe organization guardrail rollout.
- Terraform role modules with positive and negative tests.
- Identity incident response and attribution preservation.

If you cannot explain why one identity is allowed and a nearby identity is denied, you do not yet understand the IAM design.


## 28. Guided AWS Console lab — create a least-privilege workload role

**Objective:** Create a role trusted by a disposable EC2 instance, attach a narrow permissions policy and verify both allowed and denied actions.

### Console procedure
1. Open **IAM → Policies → Create policy**. Use the visual or JSON editor to create a policy that allows only the required read action on one lab resource ARN. Avoid wildcard resource scope unless the action requires it and the reason is documented.
2. Open **IAM → Roles → Create role**. Select EC2 as the trusted service, review the trust relationship and name the role tier1-iam-lab-ec2-role.
3. Attach the customer-managed policy created in the previous step. Add tags for owner, environment and purpose.
4. Open the role's Trust relationships tab and inspect the trust policy. Explain why it is distinct from the permissions policy.
5. Launch or select a disposable EC2 instance and attach the role through its instance profile. Do not add access keys to the instance.
6. Connect using Session Manager and run GetCallerIdentity. Execute the permitted API call, then attempt an unrelated action that should be denied.
7. Open **CloudTrail → Event history** and inspect the allowed and denied API activity where recorded.
8. Return to IAM and remove the test permission, then verify that the previously allowed action is denied.

### Validation and cleanup
Confirm the instance assumes the expected role, the permitted resource operation succeeds, unrelated access fails, and CloudTrail identifies the role session. Terminate the instance, detach the role and remove the lab policy/role after checking dependencies.
