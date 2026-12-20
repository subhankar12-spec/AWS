# AWS Systems Manager: Fleet Operations and Secure Access Textbook

## 1. Systems Manager operating model

AWS Systems Manager is a collection of capabilities for operating and governing fleets of AWS and hybrid managed nodes. It supports secure interactive access, remote commands, configuration state, patching, inventory, automation, maintenance windows and parameter management.

A managed node is not simply an EC2 instance. It must be supported, registered and able to communicate with Systems Manager endpoints using an appropriate identity. For EC2, an instance profile commonly supplies the required permissions. Hybrid nodes use managed activations and an agent registration path.

## 2. Systems Manager Agent and managed-node prerequisites

SSM Agent runs on the node and communicates with Systems Manager services. Confirm:
- Agent installed and running.
- Supported OS and agent version.
- IAM instance profile or hybrid activation identity.
- DNS and outbound connectivity to required service endpoints.
- VPC interface endpoints for private-only networks where needed.
- Correct time synchronisation and host health.
- No proxy, firewall or TLS inspection issue blocking service communication.

A node missing from Fleet Manager may have an agent, identity or network issue. Adding broader IAM permissions is not the first troubleshooting step.

## 3. Session Manager

Session Manager provides interactive shell access without requiring inbound SSH/RDP ports or distributing SSH keys. It uses the SSM Agent and Systems Manager service path. Access is governed by IAM permissions and session preferences.

Production controls:
- Restrict who can start sessions and to which managed nodes.
- Use tags and resource-level permissions where supported.
- Require logging to CloudWatch Logs or S3 for session records where appropriate.
- Use KMS encryption for session data when configured.
- Control port forwarding and SSH-over-Session-Manager features.
- Audit session start/termination and access patterns.
- Protect the node from privilege escalation after session entry.

Session Manager does not automatically make the operating system secure. The OS user context, sudo configuration, shell controls and host audit still matter.

## 4. Run Command

Run Command executes documents on one or more managed nodes. It is useful for controlled fleet operations such as collecting diagnostics, restarting a service or applying a configuration. A command document defines parameters and steps.

Safe design:
- Target by explicit IDs or well-governed tags.
- Use small canary batches before fleet-wide execution.
- Set timeouts and concurrency/error thresholds.
- Capture output to a protected destination.
- Make commands idempotent.
- Avoid embedding secrets in command parameters or output.
- Require approvals for disruptive operations.

A successful command dispatch does not guarantee every node completed successfully. Inspect per-node invocation status and output.

## 5. State Manager

State Manager helps maintain desired configuration on managed nodes through associations and documents. It can enforce recurring configuration such as agent presence or baseline settings.

Avoid conflicting configuration owners. If Ansible, image baking, State Manager and manual operations all manage the same file/package/service, drift and unpredictable overwrites follow. Assign clear ownership per configuration layer.

## 6. Patch Manager

Patch Manager coordinates patching using patch baselines, patch groups and maintenance windows. A patch baseline defines approved patches and rules; patch groups associate nodes with a baseline. Maintenance windows define when tasks may run.

A production patch process:
1. Classify nodes by criticality and environment.
2. Patch a canary group first.
3. Validate application and OS health.
4. Progress through non-production and production rings.
5. Record compliance and exceptions.
6. Reboot only under approved conditions.
7. Roll back or recover using immutable images/snapshots where supported.

Patch compliance does not prove application compatibility. Kernel updates, library changes and reboots can affect workloads.

## 7. Inventory and compliance

Inventory collects metadata such as installed applications, network configuration and OS details according to configured inventory types. Compliance reporting surfaces patch and association compliance. Treat inventory as operational data with access and retention requirements; it may reveal software versions and system topology.

## 8. Automation and maintenance windows

Automation documents orchestrate multi-step operational workflows, including approvals, branching, wait conditions and integrations with AWS APIs. Maintenance Windows schedule operational tasks within approved windows.

For production automation:
- Make steps idempotent.
- Validate preconditions.
- Use least-privilege automation roles.
- Add approvals for high-impact changes.
- Bound retries and execution duration.
- Capture execution outputs.
- Define compensation or rollback steps.
- Test on disposable nodes first.

Automation should not become an opaque mechanism that can change production without audit or ownership.

## 9. Parameter Store and secrets

Parameter Store stores configuration values and supports secure string parameters encrypted with KMS. Secrets Manager is often preferable when managed secret rotation and lifecycle integrations are needed. Do not treat every parameter as a secret.

Use hierarchical naming, path-scoped IAM, KMS key policies and versioning. Avoid granting broad `GetParametersByPath` access if a role should see only one application's values. Remember that permissions on a parent path can expose nested parameters depending on policy design.

## 10. Private networking

Private subnets need a network path to Systems Manager endpoints. This can be provided through NAT or interface VPC endpoints for the required Systems Manager services. Endpoint security groups must allow HTTPS from managed nodes. Private DNS should be configured correctly.

When Session Manager fails:
- Confirm SSM Agent status.
- Confirm role and required actions.
- Check DNS resolution and endpoint reachability.
- Inspect endpoint security group and subnet routing.
- Check proxy settings and time.
- Inspect agent logs.
- Confirm the node is online in Systems Manager.

## 11. Operational troubleshooting

**Node not managed:** agent, instance profile/activation, registration, DNS, endpoint route or IAM permissions.

**Session fails:** node offline, caller lacks StartSession, document permission issue, KMS/session logging configuration or endpoint connectivity.

**Run Command times out:** agent offline, command process hung, target selection wrong, execution timeout too short or network/service issue.

**Patch baseline not applied:** patch group association, baseline approval rules, OS support, maintenance window task, reboot policy or node compliance state.

**Automation fails:** document permission, invalid parameters, missing preconditions, service quota, role trust or a downstream API failure.

## 12. Console lab: managed node and Session Manager

Use an existing disposable EC2 instance with a supported OS, SSM Agent and an instance profile containing the required managed-node permissions.

1. Open Systems Manager Fleet Manager and confirm the node is managed and online.
2. Open Session Manager and start a session.
3. Run non-destructive commands such as `hostname`, `whoami`, `uptime` and `df -h`.
4. Inspect session preferences and logging destination.
5. Review Run Command and document access without executing disruptive commands.
6. Inspect Patch Manager baseline and compliance views.
7. End the session and confirm audit evidence is available.

Do not expose SSH to the internet merely to make this lab work. If the node is offline, diagnose agent, IAM and networking before proceeding.

## 13. CLI lab

```bash
aws ssm describe-instance-information
aws ssm start-session --target i-0123456789abcdef0
aws ssm describe-sessions --state Active
aws ssm list-command-invocations --command-id <command-id> --details
aws ssm describe-instance-patch-states --instance-ids i-0123456789abcdef0
```

Use a disposable node and an authorised role. Do not send destructive commands to a fleet-wide tag target during practice.

## 14. Terraform lab: EC2 role and instance profile

This creates an IAM role/profile for EC2 managed-node access. It does not create an EC2 instance or VPC endpoints.

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = "us-east-1" }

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

resource "aws_iam_role" "ssm" {
  name               = "lab-ssm-managed-node"
  assume_role_policy = data.aws_iam_policy_document.ec2_trust.json
}

resource "aws_iam_role_policy_attachment" "ssm_core" {
  role       = aws_iam_role.ssm.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "ssm" {
  name = "lab-ssm-managed-node"
  role = aws_iam_role.ssm.name
}
output "instance_profile_name" { value = aws_iam_instance_profile.ssm.name }
```

The AWS managed policy may evolve; review its current permissions and use a controlled customer-managed equivalent if your organisation requires explicit policy ownership. Add VPC endpoints or NAT according to network design. Run format, validate and plan before applying.

## 15. Production fleet operating model

- Centralised node inventory and ownership.
- SSM Agent health monitoring.
- Session access restricted by role, tags and approvals.
- Session logs protected and retained.
- Patch rings with canaries and exception tracking.
- Run Command concurrency/error controls.
- Automation documents reviewed as code.
- Maintenance windows aligned to service SLOs.
- Private endpoint strategy for isolated networks.
- Clear ownership between AMI baking, configuration management and State Manager.
- Break-glass process and audit.

## 16. Interview questions

**Why Session Manager over SSH?** It avoids inbound SSH exposure and key distribution, integrates with IAM and can centralise session audit; it still requires secure host controls.

**What is SSM Agent?** The node-side agent that communicates with Systems Manager to support management features.

**Run Command vs State Manager?** Run Command executes an operation; State Manager maintains desired configuration through associations.

**Patch baseline vs maintenance window?** Baseline defines patch approval rules; maintenance window defines when tasks may execute.

**Why is a private node not online?** Check SSM Agent, instance role, DNS, outbound path or interface endpoints and endpoint security groups.

## 17. Completion criteria

You can onboard a node, troubleshoot Session Manager, design patch rings, execute safe fleet commands, define automation guardrails and implement a least-privilege managed-node profile.

## 18. Official references

- [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html)
- [Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-patch.html)
- [PrivateLink for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html)
- [Terraform IAM role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role)
