# AWS Organizations — Interview Questions and Answers

1. What is Organizations? — Account hierarchy, consolidated billing and policy controls.
2. What is the management account? — Owner of the organization and privileged organization-level operations.
3. What is an OU? — Organizational Unit groups accounts for governance and policy inheritance.
4. What is an SCP? — Guardrail defining maximum permissions available to member-account principals.
5. Does an SCP grant permissions? — No, identity/resource policies must grant access too.
6. Where do SCPs apply? — Member accounts in the organization hierarchy; management account differs.
7. What is consolidated billing? — Aggregates billing across organization accounts.
8. What is delegated administrator? — Member account authorized to administer supported services organization-wide.
9. Why separate security account? — Isolates security tooling and investigation from workloads.
10. What is account vending? — Controlled automated account creation and baseline setup.
11. How test SCP? — Sandbox OU, inspect effective policy and validate break-glass/service workflows.
12. What is policy inheritance? — Policies attached at root/OU/account affect descendants per policy semantics.
13. Can SCP restrict member root? — SCPs can restrict member-account root actions subject to documented exceptions.
14. What is tag policy? — Standardizes tag keys/values but is not universal enforcement.
15. What is backup policy? — Organization policy type for centrally applying backup plans.
16. How protect management account? — MFA, minimal access, monitoring and no routine workloads.
17. Why AccessDenied with admin role? — SCP, boundary, session policy, resource policy or explicit deny.
18. What is an organization trail? — CloudTrail configuration spanning organization accounts/Regions.
19. What happens when moving account OUs? — Effective inherited guardrails change; assess before moving.
20. What is account quarantine? — Restrictive OU/policy pattern to contain compromised accounts.
21. How handle exceptions? — Approved, documented and time-bound exceptions with compensating controls.
22. What is service access enablement? — Organization integration for supported service management.
23. What drives Organizations-related cost? — Member resources and governance services, not usually Organizations itself.
24. Why multi-account? — Isolation, blast-radius reduction, billing, compliance and delegated ownership.

## Senior-level discussion

Draw the request/data flow, identify trust boundaries, explain failure and retry semantics, name metrics that prove health, estimate cost and defend an alternative design. Describe safe sandbox validation.
