# AWS Organizations — Complete DevOps Engineering Guide

> **Outcome:** Design multi-account AWS governance, understand SCP evaluation and inheritance, configure organizational units and delegated administration, manage accounts and consolidated billing, and troubleshoot organization-wide access denials.

## 1. Why multi-account architecture

AWS Organizations centrally manages multiple AWS accounts. Accounts provide isolation boundaries for workloads, security, billing, environments and teams. A mature platform commonly separates management, security/audit, log archive, networking, shared services, development, staging and production accounts.

Benefits:
- Reduced blast radius and clearer ownership.
- Separate production credentials and quotas.
- Centralized billing and governance.
- Delegated security/network administration.
- Easier environment separation and audit evidence.

The management account is highly privileged and should not host normal workloads. Protect it with strong MFA, minimal users, monitored access and tested recovery procedures.

## 2. Organization hierarchy

Hierarchy: **Organization → Root → Organizational Units (OUs) → Accounts**. Policies attached at root/OU/account can affect descendant member accounts according to policy type. Moving an account changes inherited guardrails and must be treated as a production change.

Common OU design:
- Security OU: audit and log archive.
- Infrastructure OU: network/shared services.
- Workloads OU: production and non-production.
- Sandbox OU: constrained experimentation.
- Suspended/quarantine OU: restrictive controls for investigation.

Avoid excessive OU depth. Design around governance boundaries and policy inheritance, not just org charts.

## 3. Service Control Policies (SCPs)

SCPs define the maximum permissions available to principals in member accounts. **They do not grant permissions.** An IAM policy must still grant the action, and resource policies, permissions boundaries, session policies, explicit denies and other controls also affect access.

Conceptual evaluation:
- An explicit deny in an applicable policy blocks the request.
- SCPs limit member-account permissions.
- An allow must exist in the relevant identity/resource authorization path.
- The management account is not governed by SCPs in the same way as member accounts; do not use it as a workload account.

Example guardrail: deny disabling CloudTrail or leaving approved Regions, with carefully tested exceptions for global services and required AWS operations. A simplistic Region deny can break services that depend on global endpoints or resources in other Regions.

Test SCPs in a sandbox OU. Validate root-user behavior, service-linked roles, deployment automation, break-glass access and security tooling before production rollout.

## 4. Delegated administration and service integrations

Organizations supports delegated administration for supported AWS services. This lets a member account administer a service across the organization without granting it management-account credentials. Register only approved security/platform accounts and monitor changes.

Service access enablement integrates supported services with Organizations. Understand the difference between enabling trusted access, registering a delegated admin and configuring the service's actual organization-wide policy.

## 5. Account lifecycle and account vending

A governed account lifecycle includes:
1. Request and approval.
2. Account creation with standardized contact/ownership metadata.
3. Placement into correct OU.
4. Baseline identity, logging, security and network controls.
5. Budget and cost allocation tags.
6. Workload onboarding.
7. Periodic compliance and access review.
8. Account closure/decommissioning with data retention and billing review.

Automate repeatable setup using supported account vending/Control Tower patterns where appropriate. Never create production accounts manually without an owner, logging and baseline controls.

## 6. Consolidated billing and cost governance

Consolidated billing combines billing across organization accounts and can support pricing benefits subject to AWS terms. It does not automatically allocate cost accountability. Use account boundaries, cost allocation tags, Cost Categories, budgets and anomaly detection. Protect payer/management account access and billing exports.

## 7. Console lab: OU and SCP guardrail

Use a sandbox member account. SCP mistakes can lock out operations.

1. Open **AWS Organizations → AWS accounts** and inspect current hierarchy.
2. Create a test OU named `Sandbox-Lab`.
3. Move a disposable member account into the OU (do not move production).
4. Enable the SCP policy type if not already enabled.
5. Attach a narrow test SCP that denies one harmless, nonessential action in a test Region/resource context.
6. Assume a role in the member account and test both the denied action and unaffected permitted actions.
7. Inspect effective policy inheritance and CloudTrail evidence.
8. Remove the test SCP and verify the action works again.
9. Document how an emergency access path would work before applying any restrictive production guardrail.

Do not experiment with broad `Deny *`, root restrictions or Region denies in a live account.

## 8. Terraform lab: organization, OU and SCP

Creating an organization or moving accounts is a significant governance change. This example assumes an organization already exists and the caller has organization management permissions.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }
variable "organization_root_id" { type = string }

resource "aws_organizations_organizational_unit" "sandbox" {
  name      = "Sandbox-Lab"
  parent_id = var.organization_root_id
}

data "aws_iam_policy_document" "guardrail" {
  statement {
    sid    = "DenyLeavingOrganization"
    effect = "Deny"
    actions = [
      "organizations:LeaveOrganization"
    ]
    resources = ["*"]
  }
}

resource "aws_organizations_policy" "guardrail" {
  name        = "sandbox-governance-guardrail"
  description = "Example narrowly scoped organization guardrail"
  type        = "SERVICE_CONTROL_POLICY"
  content     = data.aws_iam_policy_document.guardrail.json
}

resource "aws_organizations_policy_attachment" "sandbox" {
  policy_id = aws_organizations_policy.guardrail.id
  target_id = aws_organizations_organizational_unit.sandbox.id
}
```

The example is intentionally narrow but still changes governance. Validate provider support, caller permissions and policy evaluation in a sandbox. Run `terraform plan` and have a second reviewer inspect the target OU before `apply`. Production SCPs need explicit allow/deny strategy and tested exception paths.

## 9. CLI and troubleshooting

```bash
aws organizations describe-organization
aws organizations list-roots
aws organizations list-organizational-units-for-parent --parent-id ROOT_ID
aws organizations list-accounts
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
aws organizations describe-policy --policy-id POLICY_ID
aws organizations list-targets-for-policy --policy-id POLICY_ID
```

| Symptom | Likely cause | Investigation |
|---|---|---|
| Admin role gets AccessDenied | SCP, boundary, session policy or explicit deny | Evaluate all policy layers and CloudTrail event. |
| Workload breaks after OU move | New inherited SCP | Compare old/new effective policies and service dependencies. |
| Delegated admin cannot manage service | Trusted access/admin registration missing | Verify supported service integration and delegated account. |
| Account creation blocked | Quota, permissions or org policy | Inspect Organizations events and account state. |
| Region API fails | SCP deny or service global endpoint dependency | Check policy conditions and service Region behavior. |
| Billing not visible | Payer/linked account permissions or billing setup | Review billing access and organization relationship. |

## 10. Security, monitoring and cost

Protect management account, require MFA, centralize CloudTrail organization trails, restrict account creation/OU movement/policy attachment, monitor delegated admin changes and use separate security/log archive accounts. Organizations itself generally has no separate per-account charge; member resources and governance/security services drive spend.

## 11. Interview questions

1. **What is Organizations?** Central management of accounts, hierarchy, policies and consolidated billing.
2. **Management account?** Privileged owner of organization; keep workloads out.
3. **What is OU?** Group of accounts for inherited governance.
4. **What is SCP?** Maximum permission guardrail for member accounts.
5. **Does SCP grant permissions?** No; IAM/resource authorization must grant.
6. **Do SCPs affect management account?** Not in the same way as member accounts.
7. **What is delegated admin?** Member account authorized to administer supported service organization-wide.
8. **Why multi-account?** Isolation, blast-radius reduction, billing and governance.
9. **What happens after OU move?** Effective inherited policies may change.
10. **Why can admin get denied?** SCP, explicit deny, boundary, session or resource policy.
11. **What is consolidated billing?** Aggregated billing across accounts; cost ownership still needs allocation.
12. **What is trusted access?** Service integration enabling supported organization-level management.
13. **Why separate security account?** Isolates security administration and investigation.
14. **How test SCP?** Sandbox OU, inspect policy evaluation and validate emergency/service workflows.
15. **Can SCP prevent leaving org?** A suitable deny can restrict member account action, subject to service semantics.
16. **How handle exceptions?** Approved, documented, narrow and time-bound with compensating controls.
17. **Why avoid broad Region deny?** It can break global services and cross-Region dependencies.
18. **What is account vending?** Standardized automated account creation and baseline onboarding.

## 12. Senior design exercise

Design a 100-account landing zone: management, security, log archive, networking and workload OUs; delegated security services; organization CloudTrail; SCP guardrails; account vending; centralized budgets and incident quarantine. Explain how a compromised production account is contained without disabling central security visibility.

## 13. Production readiness checklist

- [ ] Management account protected and workload-free.
- [ ] OU hierarchy reflects governance boundaries.
- [ ] SCPs tested in sandbox and exceptions documented.
- [ ] Delegated administrators approved and monitored.
- [ ] Organization-wide audit/logging enabled.
- [ ] Account vending enforces baseline controls.
- [ ] Billing visibility, budgets and cost allocation configured.
- [ ] Break-glass and account recovery tested.
- [ ] OU moves and policy changes peer-reviewed.

## 14. Official references

- [Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [SCP evaluation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Delegated administrator](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html)
- [Terraform Organizations OU](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_organizational_unit)
