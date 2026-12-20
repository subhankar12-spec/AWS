# Amazon ECR — Interview Questions and Answers

1. **What is ECR?** Managed registry for container images/artifacts integrated with IAM and AWS security services.
2. **Tag versus digest?** Tag is a mutable/immutable human reference; digest identifies exact manifest content.
3. **Why deploy by digest?** Ensures exact tested artifact is deployed and avoids tag movement.
4. **What does image immutability do?** Prevents overwriting tags according to repository settings; it does not replace digest verification.
5. **How does Docker authenticate to ECR?** Uses AWS credentials to obtain a temporary authorization token.
6. **Push versus pull permissions?** Push needs upload/put actions; pull needs image/layer read actions. Scope repository access.
7. **What is GetAuthorizationToken scope?** The action commonly requires Resource "*"; actual image actions can be scoped to repository ARN.
8. **How does EKS pull images?** Node/runtime uses the compute identity path (node role for common managed node groups; execution role for Fargate) with network access to ECR and S3 layer path.
9. **What is ImagePullBackOff?** Kubernetes retry/backoff state after image pull failure; inspect events for root cause.
10. **Why can private EKS nodes fail to pull images without NAT?** Missing ECR API/DKR endpoint, S3 endpoint, DNS, endpoint policy or IAM.
11. **Why is S3 needed for ECR pulls?** Image layers are delivered through S3-backed paths; network design must allow it.
12. **What is scan-on-push?** Scanning triggered when image is pushed, according to configured scanning mode.
13. **Does scan success guarantee safety?** No; findings, exploitability, provenance and policy still require evaluation.
14. **What is an SBOM?** Software bill of materials listing components/dependencies in an artifact.
15. **Why sign images?** Establish artifact provenance/integrity and enable verification against supply-chain policy.
16. **How do you promote images?** Build once, test digest, promote same digest across environments and deploy by digest.
17. **What is lifecycle policy?** Rules that expire images based on tag status/count/age; protect release rollback candidates.
18. **How do you replicate ECR?** Configure registry replication rules and destination permissions; replication is asynchronous.
19. **Cross-account pull design?** Caller identity policy plus repository policy in owning account, with exact repository scope.
20. **ECR versus Docker Hub?** ECR is AWS-integrated private registry; public registry may be used for public images but supply-chain and rate controls differ.
21. **How do you encrypt ECR?** Use repository encryption configuration and govern KMS key policy where customer-managed keys are used.
22. **Why does push fail after login?** Login success only authenticates; PutImage/upload actions, repo policy, KMS and account/Region may still deny.
23. **Why can one image work on x86 but fail on Arm?** Image manifest/platform does not include compatible architecture or binary dependencies.
24. **How do you reduce ECR cost?** Lifecycle cleanup, avoid duplicate layers/images, retention policies and replication review.
25. **How do you audit image deletion?** CloudTrail repository/image API events and controlled lifecycle policy changes.
26. **What is a multi-architecture manifest?** Manifest list/index referencing platform-specific image manifests.
27. **How to protect production tags?** Immutable tags, controlled push role, branch protection, approval and digest pinning.
28. **How to debug ECR pull from EKS?** Inspect pod events, node role, repository policy, endpoints/DNS, S3 path, KMS and image reference.
29. **Why separate build and deploy identities?** Limits blast radius; build can publish while deployment role only reads and updates deployment target.
30. **What is artifact promotion?** Moving the same validated artifact through environments instead of rebuilding each time.