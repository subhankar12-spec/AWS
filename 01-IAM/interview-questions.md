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