# AWS CodePipeline — Complete DevOps Engineering Guide

> **Outcome:** Design secure multi-stage releases, understand artifacts and execution modes, connect source/build/test/deploy providers, configure approvals and cross-account deployments, build through Console and Terraform, and troubleshoot failed releases.

## 1. What CodePipeline does

CodePipeline orchestrates release workflows. It connects source, build, test, approval and deployment actions. Providers such as CodeBuild, CodeDeploy, ECS, Lambda and third-party tools perform the work; CodePipeline coordinates stages and artifact handoff.

A pipeline includes:
- **Source stage:** repository/provider and exact revision.
- **Build/test stages:** compile, test, scan and package.
- **Approval stage:** human change authorization.
- **Deploy stage:** sends artifact to target provider.
- **Artifact store:** stores outputs passed between actions.
- **Service/action roles:** grant orchestration and provider access.

A green pipeline means configured actions passed. It does not prove application SLOs, security posture or business correctness after deployment.

## 2. Artifact flow and immutable promotion

An action can consume input artifacts and produce output artifacts. A secure release captures source commit, builds once, tests/scans that output, publishes an immutable artifact/image digest, promotes the same bytes through environments, records approvals and runs post-deploy checks.

Do not rebuild independently for production if that can produce different bytes from QA. For containers, pass the ECR image digest—not a mutable `latest` tag. Preserve source SHA, build ID, artifact checksum, SBOM and deployment ID for traceability.

## 3. Execution modes and concurrency

Execution modes determine how overlapping source changes are handled. Understand whether executions are queued, superseded or run in parallel for the selected mode and pipeline type. Parallel execution is unsafe when multiple runs deploy to the same shared test environment.

Choose based on release semantics:
- Serial/ordered processing when every change must deploy in sequence.
- Queued behavior to preserve order.
- Parallel only when environments are isolated.
- Superseding when newer commits make pending older executions obsolete.

Do not rely on defaults without documenting the expected behavior.

## 4. Cross-account and cross-Region pipelines

A central tooling account can own the pipeline while workload accounts host deployment targets. Cross-account actions require:
1. Pipeline role permission to assume target action role.
2. Target role trust policy for pipeline account/role.
3. Target role permissions for deployment resources.
4. Artifact bucket access and KMS decrypt/encrypt permissions.
5. Region-specific artifact store configuration for supported cross-Region actions.

Trust alone does not grant deployment permission; identity permission alone does not establish trust. Organization SCPs, permission boundaries and key policies can still deny access.

## 5. Manual approval and governance

Approval gates are useful for production authorization and compliance evidence. Define approver, evidence, timeout and escalation. Approval does not replace automated tests, scans or policy-as-code. Separate pipeline mutation, approval and deployment permissions. Protect source branches and restrict who can edit pipeline actions.

## 6. Source connections and triggers

Source actions integrate with supported providers using connections or other source mechanisms. Protect connection creation and use. Restrict triggers to approved branches/tags and never expose production credentials to untrusted pull requests. Record source repository, branch/tag and commit SHA for every execution.

## 7. Security and supply chain

- Pipeline role orchestrates only required actions.
- Action roles are separate by trust boundary/environment.
- Restrict `iam:PassRole` and pipeline update permissions.
- Encrypt artifact stores; scope bucket and KMS access.
- Prevent untrusted source from accessing production credentials.
- Use artifact signing, SBOM, provenance and scanning where required.
- Keep secrets out of pipeline variables, logs and artifacts.
- Promote immutable outputs and record release evidence.

## 8. Console lab: source → build → approval

Prerequisites: source repository with buildspec, CodeBuild project and artifact bucket.

1. Open **CodePipeline → Pipelines → Create pipeline**.
2. Name it `sample-release-lab`; select pipeline type and service role.
3. Configure artifact store and encryption.
4. Add source action for a repository/branch you control.
5. Add build action using CodeBuild; verify input/output artifact names.
6. Add manual approval before production stage; configure notification/evidence.
7. Optionally add a deploy action only when you have a disposable target.
8. Run pipeline and inspect source revision, action logs and artifact.
9. Commit a change and verify a new execution starts.
10. Cause a build test failure; confirm later stages are blocked.
11. Reject/approve a pending execution and inspect history.
12. Remove pipeline, connection and test artifact objects when finished.

## 9. Terraform lab: S3 source and CodeBuild action

This demonstrates pipeline shape. It assumes a versioned source bucket, artifact bucket, existing CodeBuild project and a pipeline role with narrowly scoped access. Validate provider schema against your pinned AWS provider version.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }
variable "pipeline_role_arn" { type = string }
variable "source_bucket" { type = string }
variable "source_object_key" { type = string }
variable "artifact_bucket" { type = string }
variable "codebuild_project_name" { type = string }

resource "aws_codepipeline" "release" {
  name     = "sample-release-lab"
  role_arn = var.pipeline_role_arn

  artifact_store {
    location = var.artifact_bucket
    type     = "S3"
    encryption_key {
      id   = "alias/aws/s3"
      type = "KMS"
    }
  }

  stage {
    name = "Source"
    action {
      name             = "S3Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "S3"
      version          = "1"
      output_artifacts = ["source_output"]
      configuration = {
        S3Bucket            = var.source_bucket
        S3ObjectKey         = var.source_object_key
        PollForSourceChanges = "false"
      }
    }
  }

  stage {
    name = "Build"
    action {
      name             = "BuildAndTest"
      category         = "Build"
      owner            = "AWS"
      provider         = "CodeBuild"
      version          = "1"
      input_artifacts  = ["source_output"]
      output_artifacts = ["build_output"]
      configuration = {
        ProjectName = var.codebuild_project_name
      }
    }
  }
}
```

The source object must be updated through a supported trigger pattern; configure EventBridge/polling according to current provider behavior. Add approval/deployment only after roles and target resources are configured. Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; start an execution and inspect actions. For production, use a dedicated versioned artifact bucket with encryption, lifecycle and restrictive policies.

## 10. CLI and evidence

```bash
aws codepipeline list-pipelines
aws codepipeline get-pipeline --name sample-release-lab
aws codepipeline start-pipeline-execution --name sample-release-lab
aws codepipeline list-pipeline-executions --pipeline-name sample-release-lab
aws codepipeline get-pipeline-state --name sample-release-lab
aws codepipeline get-pipeline-execution --pipeline-name PIPELINE --pipeline-execution-id EXECUTION_ID
```

Record execution ID, source revision, stage/action status, artifact location and provider logs.

## 11. Troubleshooting

| Symptom | Cause | Investigation |
|---|---|---|
| Source action fails | Connection, source policy, branch/event mismatch | Inspect provider connection and revision. |
| Build cannot start | Pipeline role cannot invoke CodeBuild or pass role | Inspect pipeline role, build role and PassRole. |
| Artifact AccessDenied | Bucket/KMS policy missing | Check artifact Region, role and key permissions. |
| Cross-account deployment fails | Trust or target role incomplete | Validate AssumeRole trust and target permissions. |
| Wrong commit deployed | Trigger/ref mapping or artifact bug | Trace source SHA through every action. |
| Concurrent runs collide | Execution mode/shared target conflict | Set mode and isolate environments. |
| Approval stuck | No approver/notification/timeout | Inspect action and governance workflow. |
| Green pipeline, broken app | No post-deploy health gate | Add smoke tests and SLO alarms. |

## 12. Cost and design trade-offs

Cost depends on pipeline type and action/provider usage under current pricing. Build minutes, artifact storage, logs, cross-Region transfer, KMS and target infrastructure add cost. Parallel stages shorten lead time but increase compute and deployment collision risk. Use lifecycle policies for artifact retention and retain enough history for rollback/audit.

## 13. Interview questions and model answers

1. **What is CodePipeline?** Managed orchestrator for source, build, test, approval and deployment actions.
2. **Stage vs action?** Stage is logical phase; action is provider integration performing work.
3. **What is artifact?** Output passed between actions and stored in artifact store.
4. **Why immutable promotion?** Same tested bits reach production.
5. **What is pipeline role?** Role used to orchestrate actions and access artifacts.
6. **Why action roles?** Isolate privileges by integration/environment.
7. **How cross-account deploy?** Assume target role; trust, target permissions and artifact/KMS access must align.
8. **What is manual approval?** Human gate with evidence before later stages.
9. **Does approval replace tests?** No, it supplements automated quality controls.
10. **Why artifact encryption?** Protect deployment packages at rest.
11. **What is source revision?** Exact commit/tag/object that triggered execution.
12. **How prevent wrong version?** Trace source SHA and immutable digest through each stage.
13. **What causes AccessDenied?** Pipeline/action/service role, bucket policy, KMS or PassRole.
14. **Why execution mode matters?** Controls overlap/order and prevents deployment races.
15. **How secure PR workflow?** Isolate untrusted source from production roles/secrets.
16. **How rollback?** Redeploy known-good immutable artifact or provider rollback; account for DB/data compatibility.
17. **Is green pipeline proof of SLO?** No; post-deploy synthetic and business metrics required.
18. **Pipeline vs CodeBuild?** Pipeline orchestrates; CodeBuild executes build/test.
19. **Pipeline vs CodeDeploy?** Pipeline orchestrates; CodeDeploy handles deployment/traffic shifting.

## 14. Senior design exercise

Design a multi-account delivery platform: central tooling account, isolated build, signed immutable image and SBOM, ECR digest, QA integration/security tests, production approval, target role assumption, canary deployment and post-deploy SLO rollback. Explain KMS cross-account access, PassRole, branch protection, concurrent executions and schema compatibility.

## 15. Production readiness checklist

- [ ] Source revision and trigger policy explicit.
- [ ] Pipeline/action roles least-privileged.
- [ ] Artifact store encrypted, versioned and access-controlled.
- [ ] Same immutable artifact promoted.
- [ ] Untrusted source cannot access production secrets.
- [ ] Cross-account trust and KMS permissions tested.
- [ ] Execution mode matches release concurrency.
- [ ] Approval gate has owner/evidence/timeout.
- [ ] Rollback and post-deploy health gates configured.
- [ ] Execution IDs, logs and artifacts retained.

## 16. Official references

- [CodePipeline User Guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [Pipeline structure](https://docs.aws.amazon.com/codepipeline/latest/userguide/pipeline-structure.html)
- [Cross-account actions](https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-create-cross-account.html)
- [Terraform CodePipeline](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codepipeline)
