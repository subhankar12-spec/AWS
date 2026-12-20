# Amazon CloudFront — Interview Questions and Answers

1. What is CloudFront? — Global CDN caching/delivery from edge locations.
2. What is a distribution? — Configuration of origins, behaviors, certificates and caching.
3. What is an origin? — Backend such as S3, ALB or custom HTTP server.
4. What is a cache behavior? — Path pattern selecting origin and policies.
5. What is a cache policy? — Defines cache key components and TTL.
6. What is an origin request policy? — Controls values forwarded to origin independently of cache key.
7. Why cache key correctness? — Missing dimensions can leak one user's content to another.
8. What is OAC? — Origin Access Control for securing supported S3 origins.
9. Why keep S3 private? — Prevent direct origin bypass/exposure.
10. What is invalidation? — Request to remove cached objects, not substitute for versioned names.
11. What are signed URLs/cookies? — Controlled access to private content.
12. What is origin failover? — Secondary origin for eligible failures.
13. What is CloudFront Function? — Lightweight edge code for supported viewer events.
14. What is Lambda@Edge? — Lambda-based edge execution for richer supported events.
15. Where create ACM certificate? — us-east-1 for CloudFront viewer certificates.
16. What causes S3-origin 403? — OAC/bucket policy, object permissions or path configuration.
17. What causes 502/504? — Origin connection, TLS, DNS, timeout or health problem.
18. How debug stale content? — Check cache key, TTL, behavior, origin headers and invalidation/versioning.
19. What is cache hit ratio? — Requests served from cache; interpret with correctness and content mix.
20. How restrict origin access? — OAC for S3 and network/origin controls for custom origins.
21. What is WAF integration? — Web ACL filters viewer requests at edge.
22. What is alternate domain name? — Custom hostname mapped to distribution and certificate.
23. What drives cost? — Requests, transfer, invalidations, logs, WAF and edge compute.
24. How prevent cache poisoning? — Correct cache key and strict handling of untrusted headers/query values.
25. CloudFront vs Route 53? — CloudFront delivers HTTP content; Route 53 resolves DNS.

## Senior-level discussion

Draw the request/data flow, identify trust boundaries, explain failure and retry semantics, name metrics that prove health, estimate cost and defend an alternative design. Describe safe sandbox validation.
