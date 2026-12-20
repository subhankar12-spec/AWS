# Amazon S3 — Interview Questions and Answers

1. **What is S3?** Regional object storage addressed by bucket and key, not a POSIX filesystem.
2. **What is an object?** Data plus key, metadata and version identity where versioning is enabled.
3. **Are folders real?** Usually no; they are key prefixes displayed as folders.
4. **Is S3 strongly consistent?** S3 provides strong read-after-write consistency for object PUT/DELETE and metadata reads; it does not provide multi-object transactions.
5. **What is multipart upload?** A way to upload large objects in parts, improving throughput and retry behavior.
6. **Why abort incomplete multipart uploads?** Parts consume storage until completed or aborted; lifecycle can clean them up.
7. **S3 bucket ARN versus object ARN?** Bucket ARN is used for bucket actions like ListBucket; object ARN for GetObject/PutObject.
8. **IAM policy versus bucket policy?** IAM policy attaches to caller identity; bucket policy attaches to bucket and specifies principals/actions/resources.
9. **What is Block Public Access?** Controls that block public ACL/policy access at account/bucket scope.
10. **What is Object Ownership bucket-owner-enforced?** Bucket owner owns uploaded objects and ACLs are disabled for modern policy-based access.
11. **SSE-S3 versus SSE-KMS?** S3-managed encryption versus KMS-integrated key control/audit and additional authorization/cost.
12. **Why can encrypted object download fail while unencrypted works?** Missing KMS decrypt authorization, key policy/grant or encryption context.
13. **What is DSSE-KMS?** Dual-layer server-side encryption with AWS KMS for supported compliance requirements.
14. **What is versioning?** Preserves object versions and uses delete markers for ordinary deletes.
15. **Does versioning prevent deletion?** No; versions can be permanently deleted by authorized principals. Add governance/retention controls as required.
16. **What is Object Lock?** WORM retention controls with governance/compliance modes and legal holds.
17. **CRR versus SRR?** Cross-Region versus same-Region replication; both require versioning and are asynchronous.
18. **Is replication immediate?** No, it is asynchronous; define recovery objectives and monitor replication status.
19. **What is lifecycle management?** Automated transition/expiration of current and noncurrent objects, plus multipart cleanup.
20. **How do storage classes differ?** Cost, availability, minimum duration, retrieval fees and latency.
21. **What is an S3 access point?** Named access endpoint with its own policy for delegated access to bucket data.
22. **Gateway endpoint versus interface endpoint for S3?** Gateway endpoint uses route tables; interface endpoint uses PrivateLink ENIs and DNS.
23. **How do S3 events behave?** At-least-once delivery and no general ordering guarantee; consumers must be idempotent.
24. **How do you audit object reads?** Enable appropriately scoped CloudTrail S3 data events or other supported access logging.
25. **Why not enable all data events everywhere?** High-volume data events can increase cost and noise; scope to sensitive data and required audit coverage.
26. **How do you prevent public exposure?** Block Public Access, bucket policy review, least privilege, Access Analyzer and CloudTrail monitoring.
27. **How do you serve private static content?** CloudFront with Origin Access Control and a private S3 origin.
28. **How do you recover overwritten data?** Versioning and restore of prior version; ensure permissions and lifecycle retention preserve needed versions.
29. **How do you protect backups from ransomware?** Separate account, least privilege, versioning/Object Lock where suitable, immutable retention and tested recovery.
30. **Why does ListBucket fail but GetObject succeed?** Separate permissions and resource scopes; listing is not implied by object read.
31. **Why can a request fail through VPC endpoint?** Endpoint policy, route association, DNS, SG for interface endpoint, IAM or bucket policy.
32. **How to handle event duplicates?** Idempotency keys, object version/ETag tracking, deduplication and retry-safe processing.
33. **What is S3 Select?** A feature for querying subsets of supported object formats; evaluate current support/availability and alternatives.
34. **How to optimize cost?** Lifecycle, intelligent tiering where suitable, multipart cleanup, inventory, request/data-transfer analysis and retention review.
35. **How do you design a data lake bucket?** Prefix/data-zone design, encryption, access points or scoped policies, lifecycle, catalog/governance integration, audit and separation of raw/curated access.