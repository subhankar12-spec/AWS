# AWS CodeDeploy — Complete DevOps Engineering Guide

> **Outcome:** Understand deployment groups, AppSpec, lifecycle hooks, in-place vs blue/green, ECS/Lambda traffic shifting, health checks and rollback; deploy through Console and Terraform and troubleshoot failed releases.

## 1. What CodeDeploy does

CodeDeploy automates application deployments to supported EC2/on-premises instances, ECS services and Lambda functions. It coordinates deployment lifecycle and traffic shifting. It does not design your release strategy or guarantee application compatibility.

Key terms:
- **Application:** logical deployment container.
- **Deployment group:** target selection, service role and deployment settings.
- **Revision:** code/configuration being deployed.
- **AppSpec:** deployment instructions and lifecycle hooks.
- **Deployment configuration:** minimum healthy hosts or traffic-shift strategy.
- **Service role:** role CodeDeploy assumes to interact with target services.
- **Agent:** EC2/on-premises component that receives and executes deployments.
- **Lifecycle event:** deployment phase where scripts/actions run.

## 2. Deployment models

### EC2/on-premises in-place
CodeDeploy updates existing instances. It deploys in batches while maintaining configured minimum healthy capacity. Instances may be unavailable depending on hooks and traffic management.

### EC2 blue/green
A replacement fleet is provisioned and updated. After validation, traffic shifts from original to replacement fleet. Rollback can shift traffic back only while the old fleet and compatible data state remain available.

### ECS blue/green
CodeDeploy coordinates task sets and load balancer target groups. Traffic can shift all at once, linearly or canary-style. Validate listeners, target groups, health checks and task readiness.

### Lambda traffic shifting
CodeDeploy can shift alias traffic between Lambda versions using canary/linear configurations and CloudWatch alarms. The alias provides a stable invocation target.

Deployment strategy is not the same as application rollback. Database schema changes, messages already emitted and external side effects may not be reversible.

## 3. EC2 AppSpec and lifecycle hooks

AppSpec defines files and lifecycle hooks. Common EC2 hooks include ApplicationStop, BeforeInstall, Install, AfterInstall, ApplicationStart and ValidateService. Scripts must be executable, correctly located and idempotent.

Example:

```yaml
version: 0.0
os: linux
files:
  - source: app/
    destination: /opt/sample-app
hooks:
  BeforeInstall:
    - location: scripts/prepare.sh
      timeout: 120
      runas: root
  AfterInstall:
    - location: scripts/configure.sh
      timeout: 120
      runas: root
  ApplicationStart:
    - location: scripts/start.sh
      timeout: 120
      runas: appuser
  ValidateService:
    - location: scripts/healthcheck.sh
      timeout: 60
      runas: appuser
```

This is a structural example; paths and scripts must match the artifact and OS. A safe hook fails fast, returns non-zero on error, uses explicit paths, avoids secret output, is retry-safe and checks application readiness—not merely process existence.

## 4. Health checks and rollback

Combine load balancer target health, application readiness endpoint, synthetic transaction, error/latency alarms and business success metrics. A process being active does not prove it is ready. A shallow HTTP 200 endpoint may miss dependency failure.

Automatic rollback can respond to deployment failure or configured alarms. It cannot reverse every DB migration. Use expand/contract migrations: deploy code compatible with old and new schema, migrate safely, then remove old schema in a later release.

## 5. IAM and supply-chain security

Separate CodeDeploy service role, EC2 instance profile, ECS task execution/task roles, Lambda execution role and CI/CD initiating role. Restrict deployment-group changes, artifact access, PassRole and target selection. AppSpec hooks are executable code: review and protect artifacts. Retrieve secrets at runtime.

## 6. Console lab: EC2 deployment

This lab needs EC2 instances, S3 artifact storage and IAM roles; these resources may cost money.

1. Prepare two disposable EC2 instances in one Region with tags `App=sample` and `Environment=lab`.
2. Attach an instance profile that permits the agent to retrieve artifacts and report status.
3. Install/start CodeDeploy agent using current AWS instructions for the selected OS.
4. Create a private S3 bucket for revision ZIPs.
5. Create CodeDeploy service role with documented trust and target permissions.
6. Open **CodeDeploy → Applications → Create application**, choose EC2/on-premises.
7. Create a deployment group selecting instances by tags and choose a deployment configuration.
8. Configure load-balancer integration only if the lab includes a load balancer.
9. Upload a revision containing AppSpec, scripts and app files.
10. Deploy and inspect lifecycle events and agent logs.
11. Cause a validation hook to fail in the disposable lab; inspect failure.
12. Restore script, deploy known-good revision and verify app health.
13. Terminate instances and remove test artifacts, roles and deployment resources.

## 7. Terraform lab: EC2 application and deployment group

The role ARN must trust CodeDeploy and permit required actions. Instances need the agent and instance profile. This creates a tag-targeted in-place deployment group; it does not provision EC2.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }
variable "codedeploy_service_role_arn" { type = string }

resource "aws_codedeploy_app" "sample" {
  name             = "sample-ec2-app"
  compute_platform = "Server"
}
resource "aws_codedeploy_deployment_group" "sample" {
  app_name               = aws_codedeploy_app.sample.name
  deployment_group_name  = "sample-lab-group"
  service_role_arn       = var.codedeploy_service_role_arn
  deployment_config_name = "CodeDeployDefault.OneAtATime"

  ec2_tag_set {
    ec2_tag_filter {
      key   = "App"
      type  = "KEY_AND_VALUE"
      value = "sample"
    }
    ec2_tag_filter {
      key   = "Environment"
      type  = "KEY_AND_VALUE"
      value = "lab"
    }
  }

  deployment_style {
    deployment_type   = "IN_PLACE"
    deployment_option = "WITHOUT_TRAFFIC_CONTROL"
  }

  auto_rollback_configuration {
    enabled = true
    events  = ["DEPLOYMENT_FAILURE"]
  }
}
```

Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`. For production, add load-balancer traffic control, alarms, blue/green or ECS/Lambda deployment settings. Avoid broad admin roles.

## 8. CLI and evidence

```bash
aws deploy list-applications
aws deploy get-application --application-name sample-ec2-app
aws deploy list-deployment-groups --application-name sample-ec2-app
aws deploy get-deployment --deployment-id DEPLOYMENT_ID
aws deploy list-deployment-instances --deployment-id DEPLOYMENT_ID
aws deploy get-deployment-instance --deployment-id DEPLOYMENT_ID --instance-id INSTANCE_ID
```

Capture deployment ID, revision identity, lifecycle event, target instance and hook output.

## 9. Troubleshooting

| Symptom | Likely cause | Investigation |
|---|---|---|
| Instance not targeted | Tag mismatch, agent missing | Inspect tag filters, agent and instance profile. |
| Revision download fails | S3/KMS/network permission | Inspect service role, instance role and bucket/key policy. |
| AppSpec invalid | YAML/path/permissions | Inspect exact artifact contents and AppSpec location. |
| Hook fails | Script exit/user/path/dependency | Inspect lifecycle output and agent logs. |
| Deploy green, app broken | Weak health check | Add readiness, synthetic and business checks. |
| Traffic shift stalls | Target health/listener/role | Inspect target groups, listener and service role. |
| Rollback fails | Old artifact missing or schema incompatible | Preserve known-good revision and use backward-compatible migrations. |

## 10. Cost and trade-offs

Service orchestration cost depends on target type and current pricing. EC2/on-premises deployment pricing differs from some other target models. Main costs are target compute, load balancers, duplicate blue/green capacity, artifact storage and logs. Blue/green reduces deployment risk but temporarily requires extra capacity.

## 11. Interview questions

1. **What is CodeDeploy?** Managed deployment orchestration for supported EC2/on-premises, ECS and Lambda targets.
2. **What is AppSpec?** Manifest describing deployment files and lifecycle hooks.
3. **What is a deployment group?** Target set plus role and deployment settings.
4. **In-place vs blue/green?** Update existing targets vs deploy replacement capacity and shift traffic.
5. **What is lifecycle hook?** Script/action executed at a deployment phase.
6. **Why idempotent hooks?** Retries/reruns must not repeat unsafe changes.
7. **What does ValidateService do?** Checks deployed application readiness.
8. **How does rollback work?** Redeploy prior revision or shift traffic back; data changes may not reverse.
9. **Canary vs linear?** Canary sends a small fraction first; linear shifts in increments.
10. **Why alarms?** Abort/rollback on runtime health regression.
11. **Why can deployment succeed but app fail?** Validation is shallow or only part of the runtime path was tested.
12. **What does agent do?** Downloads revision and runs lifecycle steps on EC2/on-premises.
13. **Why separate service role and instance profile?** Service role orchestrates; instance role grants instance/agent access.
14. **How avoid downtime during DB migration?** Expand/contract schema and support old/new app versions during rollout.
15. **How secure hooks?** Review code, scope roles, protect artifacts and avoid embedded secrets.
16. **What is minimum healthy hosts?** Availability threshold during in-place rollout.
17. **How deploy Lambda?** Publish versions, use alias and traffic shifting with alarms.
18. **How deploy ECS?** ECS blue/green with target groups/listeners and task health.

## 12. Senior design exercise

Design a zero-downtime release for a stateful API: immutable artifact, blue/green capacity, canary shift, readiness/synthetic checks, error/latency alarms, backward-compatible DB migration and fast traffic rollback. Explain why code rollback cannot reverse data and how to handle messages emitted by the new version.

## 13. Production readiness checklist

- [ ] Deterministic target selection and correct service/target roles.
- [ ] Agent/runtime prerequisites and artifact permissions verified.
- [ ] AppSpec and hooks version-controlled and idempotent.
- [ ] Health checks validate user-visible readiness.
- [ ] Traffic shift and rollback tested.
- [ ] DB migrations backward-compatible.
- [ ] Secrets excluded from artifacts.
- [ ] Deployment events and alarms monitored.
- [ ] Known-good revisions and rollback capacity retained.

## 14. Official references

- [CodeDeploy User Guide](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)
- [AppSpec reference](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html)
- [Deployment configurations](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html)
- [Terraform deployment group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codedeploy_deployment_group)
