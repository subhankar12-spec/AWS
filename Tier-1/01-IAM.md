# AWS Identity and Access Management (IAM): A Complete Engineering Textbook

> **Audience:** Cloud engineers, DevOps engineers, platform engineers and technical interview candidates.  
> **Outcome:** Design, implement, audit and troubleshoot AWS identity and authorization systems without relying on long-lived credentials or broad permissions.  
> **Region note:** IAM is a global service. Some related services and policy conditions are regional.

---

## Learning path

1. Understand the AWS account and identity model.
2. Learn policy syntax, policy types and the complete authorization evaluation process.
3. Work through IAM users, groups, roles, STS sessions and workload identities.
4. Design cross-account access and CI/CD federation.
5. Apply permission boundaries, organization guardrails and service control policies.
6. Build and test policies with the Console, AWS CLI and Terraform.
7. Investigate access denied errors using a repeatable method.
8. Apply production governance, monitoring, rotation and incident response.

## 1. The IAM mental model

IAM answers two different questions:

- **Authentication:** Who or what is making the request, and how was that identity established?
- **Authorization:** Given the principal, action, resource, request context and applicable policies, is the request allowed?

A request to an AWS API is evaluated using a security context. That context includes the principal (for example, an IAM role session), the requested action, the target resource, session attributes, network and service context, and applicable policy controls.

IAM is not a firewall and it does not replace network controls. A request can be authorized by IAM and still fail because a security group, route, endpoint policy, KMS key policy, resource policy, service quota or application-level control blocks it. Conversely, network reachability does not grant permission to call an AWS API.

### 1.1 Account, principal and resource

An AWS account is a security and administrative boundary. It owns resources and has an account ID. A principal is an identity that can make a request. Common principal forms include:

- The AWS account root user.
- An IAM user.
- An IAM role session created through AWS STS.
- An AWS service principal such as `ec2.amazonaws.com`.
- A federated identity represented by a role session.
- A service-specific principal such as an AWS service acting on behalf of a customer.

A resource is the object being accessed: an S3 bucket, KMS key, SQS queue, ECR repository, secret, or another AWS resource. Some permissions are controlled by identity-based policies attached to the caller; other permissions are controlled by resource-based policies attached to the target.

### 1.2 IAM is global, but authorization is not conceptually isolated

IAM identities and policies are global account resources. The resources being accessed may be regional. Policy conditions such as `aws:RequestedRegion` can constrain where requests are made. Do not assume that a global identity service means every service integration, policy condition or resource is global.

### 1.3 Root user

The root user is the identity associated with the account's original email address and password. It has the highest account-level authority and cannot be treated like an ordinary IAM user.

Production controls:

- Enable MFA, preferably phishing-resistant MFA where supported.
- Do not create root access keys for routine automation.
- Use root only for tasks that specifically require it.
- Protect recovery channels and account email.
- Monitor root activity through CloudTrail and alert on unexpected use.
- Use a controlled break-glass process with approval and evidence.

The root user is not a substitute for an administrator role. Routine administration should use federated access and roles.

## 2. IAM policy language

A policy is a JSON document describing permissions or trust. The same JSON structure can serve different purposes depending on where it is attached and which policy type it represents.

### 2.1 Policy structure

A typical identity policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationArtifacts",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::example-artifacts/releases/*"
    }
  ]
}
```

Important elements:

- `Version`: policy language version. Use `2012-10-17`; it is not the date the policy was created.
- `Statement`: one or more permission statements.
- `Sid`: optional statement identifier useful for review and troubleshooting.
- `Effect`: `Allow` or `Deny`.
- `Principal`: identifies who is trusted in resource-based policies and trust policies. It is not normally used in identity-based policies.
- `Action` / `NotAction`: API actions to match.
- `Resource` / `NotResource`: resources to match.
- `Condition`: constraints evaluated against request context keys.

An allow statement grants only the actions, resources and conditions it matches. A statement that does not match is not an explicit deny; it simply contributes no allow.

### 2.2 Actions and resources

AWS actions are service-prefixed API permission names, for example `ec2:DescribeInstances`, `s3:GetObject` or `eks:DescribeCluster`.

Resource-level permission support differs by action. Some list or discovery actions require `Resource: "*"`; other actions support specific ARNs. Always check the service authorization reference for the exact action, resource type and condition keys.

Do not assume that an ARN wildcard is harmless. For example:

- `arn:aws:s3:::bucket-name` identifies a bucket.
- `arn:aws:s3:::bucket-name/*` identifies objects in that bucket.
- `s3:ListBucket` is a bucket-level permission.
- `s3:GetObject` is an object-level permission.

A common policy bug is granting an object action on the bucket ARN or granting a bucket action on the object ARN.

### 2.3 Conditions

Conditions narrow a statement. Common condition operators include:

- String comparisons: `StringEquals`, `StringLike`, `StringNotEquals`.
- ARN comparisons: `ArnEquals`, `ArnLike`.
- Numeric comparisons: `NumericLessThanEquals`, `NumericGreaterThan`.
- Boolean comparisons: `Bool`.
- IP comparisons: `IpAddress`, `NotIpAddress`.
- Null checks: `Null`.
- Date comparisons: `DateLessThan`, `DateGreaterThan`.

Example: restrict an S3 object read to TLS requests.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": [
      "arn:aws:s3:::example-artifacts",
      "arn:aws:s3:::example-artifacts/*"
    ],
    "Condition": {
      "Bool": {"aws:SecureTransport": "false"}
    }
  }]
}
```

A condition key may be absent from a request. Understand the operator's missing-key behaviour before using negated conditions or `IfExists` variants. Test both the intended request and boundary cases.

## 3. Policy types and where they apply

### 3.1 Identity-based policies

Identity policies attach to IAM users, groups or roles. They describe what that identity may do. They can be AWS managed, customer managed or inline.

Prefer customer-managed policies for reusable, reviewable permission sets. Inline policies can be useful for a tightly coupled one-off permission, but they make independent reuse and governance harder. AWS managed policies are convenient but may grant more than a workload requires; review their current contents rather than trusting their names.

### 3.2 Resource-based policies

Resource policies attach to supported resources, such as S3 buckets, SQS queues, SNS topics, KMS keys and Secrets Manager secrets. They can grant access to principals in the same or another account, subject to service-specific rules and other policy controls.

Resource policies are not supported uniformly across AWS services. Some services use service-specific access controls. Check the service documentation.

### 3.3 Trust policies

A role trust policy is a resource-based policy on the role. It answers: **who may assume this role?** It does not define what the resulting role session can do.

Example EC2 trust relationship:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "ec2.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
```

The role's permissions are defined separately by identity policies and other applicable controls. A role with a correct trust policy but no required permissions can be assumed successfully and still fail when it calls a service API.

### 3.4 Permissions boundaries

A permissions boundary is a managed policy that sets the maximum permissions an IAM user or role can receive from identity-based policies. It does not grant permissions by itself.

A useful mental model is:

- Identity policy: what the identity is allowed to request.
- Permissions boundary: maximum identity permissions that may be granted.
- Organization SCP: maximum permissions available to principals in affected accounts.
- Explicit deny: overrides an allow where applicable.

Permissions boundaries are useful for delegated administration: a platform team can allow application teams to create roles while preventing those roles from exceeding an approved permission ceiling.

### 3.5 Service control policies

SCPs are AWS Organizations guardrails. They define the maximum permissions available to principals in member accounts. SCPs do not grant permissions, and they do not restrict the management account in the same way they restrict member accounts.

An SCP can prevent a member account from using a service or region even if an IAM administrator policy allows it. Design SCP rollouts carefully: test in an organizational unit, preserve required break-glass and platform operations, and understand inheritance through the organization tree.

### 3.6 Session policies

A session policy can further restrict permissions for a role session or federated session. It cannot expand the permissions granted to the role. Session policies are useful when a broker or automation system needs to issue a narrowly scoped session for a specific task.

### 3.7 VPC endpoint policies

An endpoint policy controls which principals and resources may be accessed through a particular VPC endpoint. It is an additional gate, not a replacement for IAM or the resource policy. A request can work from a public service endpoint and fail through a VPC endpoint because the endpoint policy is narrower.

## 4. How AWS evaluates permissions

The practical starting point is **implicit deny**: unless an applicable policy grants the requested action, it is denied. An applicable explicit deny overrides an allow.

The full evaluation depends on the principal type, resource type, account relationship, service and policy controls. Avoid reducing every AWS authorization decision to a simplistic single formula.

### 4.1 A reliable investigation sequence

When a request is denied, ask:

1. Which principal actually made the request? Identify the role session, not just the human who initiated the workflow.
2. Which API action failed?
3. Which exact resource ARN was requested?
4. Which account owns the principal and which account owns the resource?
5. Is the required identity permission present?
6. Does the resource policy allow the principal, if the service uses one?
7. Is there an explicit deny in an identity policy, resource policy, boundary, session policy, SCP, endpoint policy or key policy?
8. Are the required condition keys present and matching?
9. Is the action resource-level or does it require `*`?
10. Is a dependent permission missing, such as `kms:Decrypt` for an encrypted object?
11. Is the request made through a VPC endpoint or service integration with additional policy behaviour?
12. Is the error an IAM denial, or a network, service, quota or application error?

Read the full error text and CloudTrail event. Do not respond to every AccessDenied by attaching AdministratorAccess.

### 4.2 Cross-account authorization

For common cross-account role access:

- The target account creates a role with a trust policy allowing the source principal or source account to assume it.
- The source principal needs permission to call `sts:AssumeRole` on that role.
- The target role needs the permissions required for the target resources.
- Any resource policy, SCP, permissions boundary, session policy, KMS key policy or service-specific control must also permit the request.

A trust relationship alone is not sufficient. An identity policy in the source account alone is not sufficient.

## 5. IAM users, groups, roles and sessions

### 5.1 IAM users

IAM users are long-lived identities in an account. They can have console passwords and access keys. They remain relevant in some legacy or special-purpose integrations, but they should not be the default for human access or cloud workloads.

Avoid:
- Shared IAM users.
- Embedded access keys in source code or images.
- Permanent keys for EC2, ECS, EKS or CI/CD workloads.
- Access keys that have no owner, rotation plan or last-used review.

### 5.2 IAM groups

Groups simplify attaching common identity policies to collections of IAM users. Groups are not principals and cannot be assumed as roles. They are not a modern workforce identity lifecycle solution; federated identity and centrally managed permission sets are usually preferable for employees.

### 5.3 IAM roles

A role is an identity with a trust policy and permission policies. A principal assumes the role and receives temporary credentials. Roles are the standard identity mechanism for AWS services, cross-account access and federated users.

Common role categories:

- Human access role.
- EC2 instance role.
- ECS task role.
- Lambda execution role.
- EKS workload role.
- CI/CD deployment role.
- Cross-account operations role.
- Read-only audit role.
- Break-glass role.

Separate roles by workload and responsibility. A single shared deployment role for every application and environment makes blast radius and audit attribution worse.

### 5.4 AWS STS

AWS Security Token Service issues temporary security credentials. Common operations include:

- `AssumeRole`: obtain credentials for an IAM role.
- `AssumeRoleWithWebIdentity`: exchange a web identity token for role credentials.
- `AssumeRoleWithSAML`: exchange a SAML assertion for role credentials.
- `GetCallerIdentity`: inspect the identity associated with the current credentials.

Temporary credentials include an access key ID, secret access key and session token, and have an expiration. Their lifetime is constrained by the role and operation settings. Do not hardcode or manually distribute temporary credentials; use supported credential providers.

### 5.5 Credential provider chain

AWS SDKs and the CLI can obtain credentials from multiple sources, with precedence and behaviour depending on the tool and configuration. Common sources include environment variables, shared config/credentials files, IAM Identity Center, web identity, container credentials and EC2 instance metadata.

Operationally, verify which identity is active:

```bash
aws sts get-caller-identity
aws configure list
aws --version
```

Never paste secret values into terminal transcripts, CI logs or support tickets. If an unexpected identity is returned, inspect environment variables, profiles, credential_process, web identity variables and instance/container role configuration.

## 6. Workload identity patterns

### 6.1 EC2 instance profiles

An EC2 application should receive permissions through an IAM role associated with an instance profile. The application obtains temporary credentials from Instance Metadata Service (IMDS).

Security requirements:
- Prefer IMDSv2 and require tokens.
- Restrict metadata access from untrusted processes and containers.
- Do not bake access keys into AMIs or user data.
- Scope the role to the instance's actual workload.
- Separate instance management permissions from application permissions where practical.

### 6.2 ECS task roles and execution roles

The **task execution role** is used by the ECS agent/platform for operations such as pulling images and publishing logs. The **task role** is exposed to application code inside the task for its AWS API calls. Mixing them grants application code permissions it does not need.

### 6.3 Lambda execution roles

A Lambda function assumes its execution role. The role should contain only permissions needed by the function, including access to logs and any dependent services. Different functions should not share one broad role simply because they belong to the same application.

### 6.4 EKS workload identity

Do not give every pod the worker node role's permissions. Use a supported workload identity mechanism:

- **IAM Roles for Service Accounts (IRSA):** associates a Kubernetes service account with an IAM role through the cluster's OIDC provider.
- **EKS Pod Identity:** a newer integration that uses the EKS Pod Identity Agent and association to provide role credentials to workloads.

Choose one deliberately based on cluster version, operational requirements and supported services. Keep the node role focused on node/bootstrap and cluster infrastructure needs. A pod should receive only its own role.

### 6.5 CI/CD federation with OIDC

A CI system should exchange a short-lived OIDC token for an AWS role session instead of storing long-lived AWS access keys as repository secrets.

A secure design:
1. Register or use the CI provider's OIDC identity provider.
2. Create a deployment role with a trust policy restricted to the expected issuer, audience and subject claims.
3. Grant the CI workflow permission to request an OIDC token.
4. Assume the role for a short duration.
5. Scope permissions to the target environment and deployment operations.
6. Use protected branches/environments and required approvals.
7. Log role sessions with meaningful session names and correlate them to pipeline runs.

Example trust policy shape (replace every placeholder and verify the exact claims emitted by the CI provider):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.example.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.example.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.example.com:sub": "repo:example-org/example-repo:ref:refs/heads/main"
      }
    }
  }]
}
```

This is an illustrative shape, not a copy-paste provider configuration. Issuer URL, audience, subject format and condition-key prefix must match the actual OIDC provider. Avoid broad subjects such as all repositories or all branches unless that is an explicitly approved design.

## 7. Human access and IAM Identity Center

For workforce access across multiple AWS accounts, use federation through IAM Identity Center or an established external identity provider. Assign users and groups to permission sets and accounts rather than creating a separate long-lived IAM user for every employee.

Design considerations:
- Central identity lifecycle and MFA.
- Permission sets based on job function.
- Separate production and non-production access.
- Time-bounded elevation for privileged operations.
- Read-only access for routine investigation.
- Auditable approval and revocation.
- Emergency access that is tested and monitored.

A permission set is not a guarantee of least privilege by itself. Review the policies it provisions, the accounts receiving it and the operational tasks users actually perform.

## 8. IAM policy engineering and least privilege

Least privilege is an engineering lifecycle, not simply replacing `*` with an ARN.

1. Identify the workload's API calls from architecture and observed behaviour.
2. Start with a narrow policy for required actions and resources.
3. Include dependent permissions and service integration requirements.
4. Test normal, failure and boundary workflows.
5. Review CloudTrail and service-specific access evidence.
6. Use IAM Access Analyzer policy generation and validation where suitable.
7. Remove unused permissions iteratively.
8. Add guardrails that prevent privilege escalation.
9. Revisit permissions when the application changes.

### 8.1 Avoid privilege escalation paths

Review permissions that can indirectly create more powerful identities or change trust and policies, including:
- Creating or modifying roles and trust policies.
- Attaching or editing managed policies.
- Passing roles to AWS services (`iam:PassRole`).
- Creating access keys for privileged users.
- Modifying permission boundaries.
- Updating Lambda code/configuration for a privileged execution role.
- Modifying build/deployment pipelines that assume privileged roles.
- Changing KMS key policies or grants.

`iam:PassRole` deserves special attention. It allows a principal to pass a role to an AWS service when creating or updating a resource. Restrict both the role ARN and, where possible, the `iam:PassedToService` condition.

### 8.2 Example: scoped S3 application role

The following is an illustrative object-read policy. Bucket listing is a separate permission and is deliberately omitted.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ReadReleaseObjects",
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::example-artifacts/releases/*"
  }]
}
```

If the application must list the prefix, add a separate `s3:ListBucket` statement on the bucket ARN with an `s3:prefix` condition. Do not broaden the object resource to all buckets to solve a listing error.

## 9. Console lab: create and test a least-privilege role

**Purpose:** Create a role for an EC2 workload and verify that trust and permissions are separate.

**Cost:** IAM itself has no hourly charge. This lab does not require launching an EC2 instance.

1. Open the IAM Console and choose **Roles**.
2. Choose **Create role**.
3. Select **AWS service** as the trusted entity and choose **EC2** as the use case.
4. Create a customer-managed policy that grants only `s3:GetObject` on a test bucket prefix. If no bucket exists, create a unique disposable bucket first and use its exact ARN.
5. Attach the policy to the role.
6. Name the role `Lab-EC2-ArtifactReader` and create it.
7. Open the role and inspect **Trust relationships**. Confirm the trusted service is EC2.
8. Inspect **Permissions**. Confirm the object-read policy is attached.
9. Review **Access Advisor** and policy details where available.
10. Do not attach AdministratorAccess to make the lab pass.

**Validation:** The trust policy should allow the EC2 service to assume the role. The permission policy should scope the object read to the intended prefix. No credentials have been created or exposed.

**Cleanup:** Delete the role and its inline or customer-managed lab policy after confirming that no resource depends on it. Delete the test bucket only after emptying it and confirming it contains no required data.

## 10. CLI lab: inspect identity and policy

Use a configured AWS CLI profile with permission to read IAM metadata.

```bash
# Confirm the caller before making changes
aws sts get-caller-identity

# Inspect a role
aws iam get-role --role-name Lab-EC2-ArtifactReader

# List attached managed policies
aws iam list-attached-role-policies --role-name Lab-EC2-ArtifactReader

# List inline policies
aws iam list-role-policies --role-name Lab-EC2-ArtifactReader

# Read one managed policy's default version
aws iam get-policy --policy-arn arn:aws:iam::111122223333:policy/LabArtifactReadOnly
aws iam get-policy-version \
  --policy-arn arn:aws:iam::111122223333:policy/LabArtifactReadOnly \
  --version-id v1
```

Replace account IDs, role names and policy ARNs with values from your account. Do not assume the default version is `v1`; use the version returned by `get-policy`.

Useful diagnostics:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/Lab-EC2-ArtifactReader \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::example-artifacts/releases/app.tar.gz
```

The policy simulator is useful but does not reproduce every live request context or every service-specific authorization path. A simulation result is not proof that a real request will succeed.

## 11. Terraform lab: role, trust policy and scoped permission

This example creates an EC2 role and instance profile. It does not launch an instance or create an S3 bucket. Pin the AWS provider version according to your organisation's tested compatibility policy and commit the dependency lock file.

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

variable "artifact_bucket_name" {
  description = "Existing disposable bucket used by the lab"
  type        = string
}

data "aws_caller_identity" "current" {}

data "aws_iam_policy_document" "ec2_trust" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "artifact_reader" {
  name               = "lab-ec2-artifact-reader"
  assume_role_policy = data.aws_iam_policy_document.ec2_trust.json
  description        = "Lab role for reading one S3 artifact prefix"
}

data "aws_iam_policy_document" "artifact_read" {
  statement {
    sid       = "ReadReleaseObjects"
    effect    = "Allow"
    actions   = ["s3:GetObject"]
    resources = ["arn:aws:s3:::${var.artifact_bucket_name}/releases/*"]
  }
}

resource "aws_iam_policy" "artifact_read" {
  name        = "lab-artifact-prefix-read"
  description = "Read objects under releases/ in the lab bucket"
  policy      = data.aws_iam_policy_document.artifact_read.json
}

resource "aws_iam_role_policy_attachment" "artifact_read" {
  role       = aws_iam_role.artifact_reader.name
  policy_arn = aws_iam_policy.artifact_read.arn
}

resource "aws_iam_instance_profile" "artifact_reader" {
  name = "lab-ec2-artifact-reader"
  role = aws_iam_role.artifact_reader.name
}

output "role_arn" {
  value = aws_iam_role.artifact_reader.arn
}

output "instance_profile_name" {
  value = aws_iam_instance_profile.artifact_reader.name
}
```

Run the workflow from a clean directory:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```

Review the plan before applying. The example uses an existing bucket name and grants object reads only below `releases/`. It does not grant `s3:ListBucket`. Terraform examples in this handbook are learning implementations and must be validated against the provider version and account controls you actually use before production adoption.

## 12. Troubleshooting IAM incidents

### 12.1 AccessDenied on an S3 GetObject request

Check the caller with `aws sts get-caller-identity`. Confirm the object ARN and account. Inspect identity policy, bucket policy, permissions boundary, session policy, SCP and endpoint policy. If the object uses SSE-KMS, inspect the KMS key policy and `kms:Decrypt` permissions. Check whether a VPC endpoint changes the request path.

### 12.2 Role cannot be assumed

Check the exact role ARN, caller identity, trust policy principal, action (`sts:AssumeRole` versus web identity or SAML), external ID requirements, MFA conditions, source identity and session tags. Confirm the caller has permission to call STS. For OIDC, verify issuer, audience, subject claim and provider configuration exactly.

### 12.3 EC2 application cannot obtain credentials

Check that the instance profile is associated with the instance, the role trust allows EC2, IMDS is enabled, IMDSv2 token handling works, and host/container network controls do not block metadata access. Confirm the application uses the SDK credential provider chain rather than stale environment credentials.

### 12.4 Deployment fails at iam:PassRole

Identify the exact role ARN passed to the service and the service principal receiving it. Grant `iam:PassRole` only on the required role and restrict with `iam:PassedToService` when supported. The deployment principal may also need separate permissions to create or update the service resource.

### 12.5 A new SCP breaks account operations

Identify the affected account and OU, inspect inherited SCPs, and compare the denied action with the policy statements. Use a controlled rollback or exception process. Do not detach organisation-wide guardrails casually; preserve audit evidence and test the corrected policy in a lower-risk OU.

## 13. Governance, audit and operations

A production IAM operating model should include:

- Federated human access and MFA.
- Short-lived workload credentials.
- Centralised account vending and baseline guardrails.
- Role naming, ownership, purpose and expiration metadata.
- Policy review and change approval for privileged permissions.
- Access key inventory and removal of unused keys.
- IAM Access Analyzer findings triage.
- CloudTrail monitoring for root use, policy changes, trust changes, access-key creation and privilege escalation patterns.
- Periodic access reviews tied to workload and employee lifecycle.
- Break-glass access with strong controls and post-use review.

High-risk changes include creating access keys, attaching powerful policies, modifying role trust, changing permission boundaries, editing SCPs, changing KMS key policies and passing privileged roles to compute or deployment services.

## 14. Production design patterns

### Multi-account platform

Use separate accounts for production, non-production, security/logging and shared services where appropriate. Use IAM Identity Center or federation for workforce access. Use cross-account roles for controlled operations. Apply SCP guardrails at the organisation/OU level and centralise audit logs.

### CI/CD deployment

Use OIDC federation from the CI platform. Separate build and deploy identities. Scope deployment roles to the target account, environment and resource set. Protect production environments with approvals and branch controls. Avoid sharing one broad role across every repository.

### Application on EC2

Use an instance profile. Require IMDSv2. Keep application permissions separate from node-management permissions. Do not store access keys in AMIs, user data, environment files or source control.

### Kubernetes workload

Use IRSA or EKS Pod Identity. Do not distribute broad node-role permissions to pods. Keep each service account's role narrowly scoped and monitor role assumption and API activity.

## 15. Interview questions and engineering answers

**Q: What is the difference between a role and a user?**  
A user is a long-lived IAM identity. A role is assumed by a trusted principal and provides temporary credentials. Roles are the preferred mechanism for AWS workloads, federation and cross-account access.

**Q: What is the difference between a trust policy and a permissions policy?**  
The trust policy controls who can assume the role. The permissions policy controls what the resulting role session can do.

**Q: Does a permissions boundary grant permissions?**  
No. It sets the maximum permissions identity policies can grant to the identity.

**Q: Do SCPs grant permissions?**  
No. They set maximum permissions for principals in affected member accounts. An identity still needs an applicable allow.

**Q: What happens when Allow and Deny both match?**  
An applicable explicit deny overrides an allow.

**Q: Why can an EC2 instance call no AWS APIs even though its role is attached?**  
The role may lack permissions, the trust relationship or instance profile may be wrong, credentials may not be retrieved, a boundary/SCP/endpoint/resource policy may deny the call, or the request may target a resource requiring an additional permission such as KMS decrypt.

**Q: What is iam:PassRole?**  
It allows a principal to pass an existing role to an AWS service during resource creation or update. It is not the same as assuming the role directly and must be scoped carefully.

**Q: How should GitHub Actions authenticate to AWS?**  
Use OIDC federation to assume a role with a trust policy restricted to the intended repository, branch or environment claims. Avoid long-lived access keys.

**Q: Why does S3 GetObject fail even when s3:GetObject is allowed?**  
Check the exact object ARN, bucket policy, explicit denies, SCP/boundary/session/endpoint policies, object ownership and encryption. SSE-KMS may require a separate KMS authorization path.

**Q: How do you investigate AccessDenied?**  
Identify caller, action, resource and account first. Then inspect all applicable policy layers and request context. Use CloudTrail, policy simulator and Access Analyzer as evidence, not as substitutes for understanding the live request.

**Q: How do you stop developers creating administrator roles?**  
Use permission boundaries, SCPs, restricted role trust and policy-management permissions, controlled iam:PassRole, and review/audit workflows. Boundaries alone do not replace organisation-level guardrails.

## 16. Knowledge-check exercises

1. Write an S3 policy that permits reading objects under one prefix but not listing the bucket.
2. Explain why a role can be assumed successfully but still fail to call `ec2:DescribeInstances`.
3. Design cross-account access from a CI account to a deployment role in production.
4. Explain the difference between a resource policy and an identity policy for SQS.
5. Diagnose an EC2 workload that uses stale credentials from environment variables instead of its instance profile.
6. Design an SCP that prevents use of unapproved regions without breaking required global-service operations.
7. Explain how a developer could abuse overly broad `iam:PassRole`.
8. Design a Kubernetes workload identity model that prevents one pod from inheriting another pod's AWS permissions.

## 17. Completion criteria

You are ready to move on when you can, without copying a template:

- Explain the difference between authentication, trust and authorization.
- Read a policy and identify its principal, actions, resources and conditions.
- Predict the effect of explicit deny, implicit deny, boundaries and SCPs.
- Design human, workload, CI/CD and cross-account role access.
- Diagnose a real AccessDenied using caller/action/resource evidence.
- Build a least-privilege role with Terraform and explain every statement.
- Explain how you would audit, monitor and recover from an IAM privilege incident.

## 18. Official documentation

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM JSON policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [AWS Organizations SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [Terraform AWS IAM resources](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
