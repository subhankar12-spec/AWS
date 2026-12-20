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