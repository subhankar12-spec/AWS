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