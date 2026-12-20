# AWS CodeBuild — Complete DevOps Engineering Guide

> **Outcome:** Design secure, reproducible builds; understand buildspec phases, roles, artifacts, caching, reports, Docker and VPC builds; configure Console and Terraform; troubleshoot failures.

## 1. Role in CI/CD

CodeBuild is a managed build/test execution service. It provisions a build environment, retrieves source, executes commands and publishes artifacts, reports and logs. CodePipeline may orchestrate it, but CodeBuild is the worker that actually runs the build.

A project defines source, environment image, compute, service role, buildspec, environment variables, cache, artifacts, reports, logs and optional VPC configuration. AWS manages build hosts; you own build reproducibility, dependency trust, artifact integrity and least privilege.

## 2. Build lifecycle and buildspec

Common buildspec phases:
- `install`: install runtimes/tools.
- `pre_build`: authenticate to registries, prepare dependencies and version metadata.
- `build`: compile, test, scan and package.
- `post_build`: publish artifact/image and metadata.

Example:

```yaml
version: 0.2
env:
  variables:
    APP_NAME: sample-api
phases:
  install:
    runtime-versions:
      python: 3.12
    commands:
      - python --version
  pre_build:
    commands:
      - python -m pip install --upgrade pip
      - pip install -r requirements.txt
  build:
    commands:
      - python -m compileall .
      - pytest -q
  post_build:
    commands:
      - echo "Build completed"
artifacts:
  files:
    - '**/*'
  base-directory: dist
reports:
  unit-tests:
    files:
      - reports/junit.xml
    file-format: JUNITXML
```

The artifact path must exist. Use lockfiles and pinned dependencies; do not depend on mutable package versions or a developer's local machine.

## 3. IAM trust and privilege boundary

The CodeBuild service role is assumed by CodeBuild. It is not the developer's role. Scope it to source read, logs write, artifact/cache bucket, exact ECR repository, approved secrets and required KMS keys. Restrict who can update the project and pass the role: someone who can modify build commands while using a privileged service role can exercise that role's permissions.

Treat pull-request source as untrusted. Never expose production credentials to builds from forks or untrusted branches. Separate validation projects/roles from trusted release builds.

## 4. Docker and image supply chain

Docker daemon builds may require privileged mode in supported Linux environments. Enable only when necessary. Consider BuildKit/rootless approaches supported by the selected environment. A secure image pipeline pins base image digests, uses a minimal build context, scans dependencies and image, generates SBOM/provenance, pushes to a dedicated ECR repository and deploys immutable digest rather than `latest`.

## 5. Cache and artifact design

Cache accelerates builds but must never be required for correctness. Test cold-cache builds. Poor cache keys can reuse stale dependencies or allow cache poisoning. Artifacts should contain only required output; exclude credentials, local config and test data. For container workflows, publish image digest and metadata rather than passing mutable tags.

Reports surface test/coverage results; verify the report file exists and matches declared format. Use explicit artifact retention and S3 lifecycle policies.

## 6. VPC builds

VPC mode lets builds access private dependencies such as internal registries or test databases. It requires subnets, SGs, route tables and DNS. It does not automatically provide internet access: configure NAT or VPC endpoints. VPC builds consume IPs and can incur network costs. Avoid broad production network reach.

## 7. Console lab

1. Create a small repo with source, test and `buildspec.yml`.
2. Open **CodeBuild → Build projects → Create build project**.
3. Configure name `sample-ci-lab`, source repository and branch.
4. Choose a current managed Linux image and small compute type.
5. Create a dedicated service role.
6. Select buildspec from repository root; enable CloudWatch Logs.
7. Create and start a build; inspect every phase and artifact/report.
8. Make a test fail, commit and rerun; inspect exit code and failed phase.
9. Run a cold-cache build to prove reproducibility.
10. Delete project and associated logs/cache/artifacts when finished.

## 8. Terraform lab: project and role

The example creates a no-source project to validate the build environment without requiring a Git connection. The policy is illustrative; production permissions must be scoped to exact log group, bucket prefix, source and repository.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }

data "aws_iam_policy_document" "trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals { type = "Service", identifiers = ["codebuild.amazonaws.com"] }
  }
}
resource "aws_iam_role" "build" {
  name               = "sample-ci-lab-role"
  assume_role_policy = data.aws_iam_policy_document.trust.json
}
data "aws_iam_policy_document" "permissions" {
  statement {
    actions = ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"]
    resources = ["arn:aws:logs:*:*:log-group:/aws/codebuild/sample-ci-lab:*"]
  }
}
resource "aws_iam_role_policy" "build" {
  name   = "sample-ci-lab-logs"
  role   = aws_iam_role.build.id
  policy = data.aws_iam_policy_document.permissions.json
}
resource "aws_codebuild_project" "ci" {
  name         = "sample-ci-lab"
  service_role = aws_iam_role.build.arn
  artifacts { type = "NO_ARTIFACTS" }
  environment {
    compute_type                = "BUILD_GENERAL1_SMALL"
    image                       = "aws/codebuild/standard:7.0"
    type                        = "LINUX_CONTAINER"
    image_pull_credentials_type = "CODEBUILD"
  }
  source {
    type = "NO_SOURCE"
    buildspec = <<-YAML
      version: 0.2
      phases:
        build:
          commands:
            - echo "Build environment ready"
            - uname -a
    YAML
  }
  logs_config {
    cloudwatch_logs { status = "ENABLED" }
  }
  tags = { Environment = "lab", ManagedBy = "Terraform" }
}
```

Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; start with `aws codebuild start-build --project-name sample-ci-lab`; inspect build status/logs; then destroy. Add source, ECR and artifact permissions only when needed.

## 9. CLI and operational evidence

```bash
aws codebuild list-projects
aws codebuild batch-get-projects --names sample-ci-lab
aws codebuild start-build --project-name sample-ci-lab
aws codebuild batch-get-builds --ids BUILD_ID
aws codebuild list-builds-for-project --project-name sample-ci-lab
```

Record build ID, source revision, image version, phase status, artifact identity and log link. This evidence helps distinguish source, build, artifact and deployment failures.

## 10. Troubleshooting

| Symptom | Cause | Investigation |
|---|---|---|
| Buildspec not found | Wrong path/branch | Check source revision and buildspec override. |
| AccessDenied | Service role missing permission | Identify API action and resource; inspect role and SCP. |
| Artifact missing | Wrong base directory/glob | Verify files exist before artifact phase. |
| Docker daemon unavailable | Privileged mode/runtime mismatch | Check supported environment; enable only if required. |
| Dependency download fails | Network/DNS/proxy/package outage | Inspect VPC routes, NAT/endpoints and registry. |
| Only cached builds pass | Hidden dependency/cache poisoning | Run cold build and pin inputs. |
| Secret leaked | Echo/debug/trace | Rotate it, restrict logs and remove output. |
| PR accesses production | Shared role/secret boundary | Separate untrusted validation and trusted release roles. |

## 11. Security, observability and cost

Pin build images and dependencies, use lockfiles, scan source/dependencies/images, produce SBOM/provenance, sign artifacts where required, protect artifact bucket/KMS and restrict PassRole. Logs must not expose secrets. Cost is primarily build compute × duration, plus logs, artifact/cache storage, transfer and downstream services. Benchmark compute; parallel builds reduce lead time but increase spend and downstream pressure.

## 12. Interview questions

1. **What is CodeBuild?** Managed service executing build/test commands in managed environments.
2. **What is buildspec?** YAML defining phases, commands, artifacts, cache and reports.
3. **Common phases?** install, pre_build, build, post_build.
4. **What is service role?** Role CodeBuild assumes for build-time AWS access.
5. **Why separate developer and build roles?** Runtime automation should have constrained, auditable authority.
6. **What is privileged mode?** Enables capabilities needed for supported Docker daemon builds; avoid by default.
7. **Why cold-cache test?** Proves build correctness independent of cached state.
8. **How handle secrets?** Retrieve from secret store at runtime; never print/package.
9. **How secure PR builds?** Treat source as untrusted and isolate production roles/secrets.
10. **Why pin build image?** Control toolchain and improve reproducibility.
11. **How push to ECR?** Scoped role authenticates and pushes to approved repo; deploy digest.
12. **Why reports?** Surface test/coverage results to quality gates.
13. **What does VPC build require?** Subnets, SG, routes, DNS and egress/endpoints.
14. **How debug missing artifact?** Check declared path and actual files.
15. **Does green build prove runtime health?** No, it only proves configured build actions passed.
16. **How prevent supply-chain risk?** Pin, scan, generate SBOM/provenance and protect artifacts.

## 13. Senior design exercise

Design a microservice build system: isolated project/role per trust boundary; untrusted PRs run tests without production secrets; trusted main build creates signed immutable image and SBOM; image is pushed to ECR; exact digest is promoted to environments; logs/reports have retention. Explain cache poisoning, PassRole abuse, secret exfiltration and artifact provenance.

## 14. Production readiness checklist

- [ ] Buildspec reviewed and version-controlled.
- [ ] Service role least-privileged and unique.
- [ ] Untrusted PR builds isolated.
- [ ] Toolchain/dependencies pinned and reproducible.
- [ ] Cold-cache build passes.
- [ ] Artifacts immutable and traceable to source SHA.
- [ ] Logs/reports retained and secret-free.
- [ ] VPC access/privileged mode justified.
- [ ] Scanning/SBOM/provenance included.
- [ ] Build duration and cost monitored.

## 15. Official references

- [CodeBuild User Guide](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [Buildspec reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
- [Security best practices](https://docs.aws.amazon.com/codebuild/latest/userguide/security-best-practices.html)
- [Terraform CodeBuild project](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codebuild_project)
