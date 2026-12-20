# Amazon CloudFront — Complete DevOps Engineering Guide

> **Outcome:** Understand CDN caching and edge delivery, configure origins and behaviors, secure private S3 origins with OAC, design cache keys and TTLs, integrate WAF/TLS, deploy through Console and Terraform, and troubleshoot cache/origin errors.

## 1. What CloudFront does

Amazon CloudFront is a global content delivery network (CDN). It serves content from edge locations close to viewers, reducing latency and origin load. It can deliver static assets, APIs, video and dynamic web content.

Request path:
1. Viewer resolves distribution hostname/custom domain.
2. Viewer establishes TLS to an edge location.
3. CloudFront evaluates cache behavior and cache key.
4. On cache hit, object is returned from cache.
5. On cache miss, CloudFront requests the configured origin.
6. Origin response is returned and may be cached according to policy.

CloudFront is not a replacement for application authorization or a database. A cache configuration error can expose personalized content, so cache-key correctness is a security control.

## 2. Distribution, origin and behavior

A distribution defines origins, cache behaviors, TLS, logging, WAF association and geographic/security settings.

- **Origin:** S3 bucket, ALB, API Gateway or custom HTTP server.
- **Default behavior:** applies when no path pattern matches.
- **Ordered behavior:** path pattern routes to selected origin and policy.
- **Cache policy:** defines cache key components and TTL.
- **Origin request policy:** defines headers/cookies/query strings forwarded to origin independently of cache key.
- **Response headers policy:** adds or controls response headers.
- **Origin Shield:** optional additional caching layer to reduce origin load.
- **Invalidation:** asks CloudFront to remove cached objects; versioned filenames are often a better release pattern.

Behavior precedence matters. A broad pattern can capture requests unexpectedly. Review path matching and allowed HTTP methods.

## 3. Cache key design

A cache key may include selected query strings, headers and cookies. Every included dimension increases cache variants and can lower hit ratio. Every omitted dimension can be dangerous if the origin response varies by that dimension.

Examples:
- Static versioned JS/CSS: minimal key, long TTL, immutable filenames.
- Public API: include only query parameters that change response; short TTL or disabled caching where needed.
- Authenticated/personalized response: usually disable shared caching or explicitly design safe private caching. Never cache user-specific output under a shared key.
- CORS: ensure Origin/header behavior is handled correctly and cache key reflects response variation where needed.

Cache policy and origin request policy are separate. Forwarding a header to origin does not automatically mean it is part of the cache key.

## 4. TTL, invalidation and deployment strategy

CloudFront TTL uses minimum/default/maximum settings and can be influenced by origin cache headers depending on policy. A zero TTL does not mean CloudFront can never cache under every configuration; validate effective policy.

Use content-hashed/versioned asset names for static releases. This avoids invalidating every object and supports rollback. Invalidation is useful for urgent purge but incurs request/cost considerations and does not fix wrong origin behavior or cache key.

## 5. Private S3 origin with Origin Access Control

For private static content:
1. Keep S3 Block Public Access enabled.
2. Configure CloudFront OAC for the S3 origin.
3. Update bucket policy to allow CloudFront service principal for the specific distribution/source ARN.
4. Do not make bucket public.
5. Validate object path, origin path and default root object.
6. Test direct S3 URL denial and CloudFront URL success.

OAC is preferred over older OAI for supported modern setups. A CloudFront distribution can still return 403 if bucket policy, object path or KMS permissions are wrong.

## 6. TLS, custom domains and WAF

For a custom viewer domain, add alternate domain name and attach an ACM certificate in **us-east-1** for CloudFront viewer TLS. DNS record should alias to distribution. Certificate SAN must cover hostname. Use modern TLS security policy.

AWS WAF can attach a web ACL to filter viewer requests. WAF rules should be tested in count mode before block actions where possible. Origin access restrictions are separate from viewer WAF. For custom origins, restrict direct origin access so attackers cannot bypass CloudFront/WAF.

## 7. Console lab: private S3 website delivery

1. Create a private S3 bucket; keep Block Public Access enabled.
2. Upload a static `index.html` and asset files.
3. Open **CloudFront → Distributions → Create distribution**.
4. Choose S3 bucket as origin and configure OAC; do not enable public bucket access.
5. Update bucket policy using the generated distribution-specific statement.
6. Set default root object to `index.html`.
7. Configure default cache behavior for GET/HEAD and a suitable cache policy.
8. Create distribution and wait for deployment.
9. Open CloudFront domain; verify content.
10. Test direct S3 object URL is denied while CloudFront works.
11. Upload a changed file using a new versioned filename; request it through CloudFront.
12. Test invalidation only on a disposable object if needed.
13. Delete distribution (disable and wait for deployment), OAC and bucket objects when finished.

## 8. Terraform lab: distribution with private S3 origin and OAC

This creates an S3 bucket, OAC, distribution and restrictive bucket policy. For production, add logging, WAF, custom domain/certificate, response headers policy and carefully selected cache policies.

```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}
provider "aws" { region = var.aws_region }
variable "aws_region" { type = string }

resource "aws_s3_bucket" "site" {
  bucket_prefix = "cloudfront-private-site-"
}

resource "aws_s3_bucket_public_access_block" "site" {
  bucket                  = aws_s3_bucket.site.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_cloudfront_origin_access_control" "site" {
  name                              = "private-site-oac"
  description                       = "CloudFront access to private S3 origin"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

resource "aws_cloudfront_distribution" "site" {
  enabled             = true
  default_root_object = "index.html"

  origin {
    domain_name              = aws_s3_bucket.site.bucket_regional_domain_name
    origin_id                = "private-s3-origin"
    origin_access_control_id = aws_cloudfront_origin_access_control.site.id
  }

  default_cache_behavior {
    target_origin_id       = "private-s3-origin"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true
    cache_policy_id        = "658327ea-f89d-4fab-a63d-7e88639e58f6"
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }

  depends_on = [aws_s3_bucket_public_access_block.site]
}

data "aws_iam_policy_document" "cloudfront_read" {
  statement {
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.site.arn}/*"]
    principals {
      type        = "Service"
      identifiers = ["cloudfront.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "AWS:SourceArn"
      values   = [aws_cloudfront_distribution.site.arn]
    }
  }
}

resource "aws_s3_bucket_policy" "site" {
  bucket = aws_s3_bucket.site.id
  policy = data.aws_iam_policy_document.cloudfront_read.json
}
```

The cache policy ID shown is AWS's managed CachingOptimized policy; verify current ID and behavior before use. Terraform dependency ordering and bucket-policy timing matter. Upload content separately (for example, with a controlled CI artifact step). Run `terraform init`, `fmt -check`, `validate`, `plan`, `apply`; test distribution URL and direct S3 denial; then disable/delete distribution and clean up bucket.

## 9. CLI and troubleshooting

```bash
aws cloudfront list-distributions
aws cloudfront get-distribution --id DISTRIBUTION_ID
aws cloudfront list-invalidations --distribution-id DISTRIBUTION_ID
aws cloudfront create-invalidation --distribution-id DISTRIBUTION_ID --paths "/index.html"
aws cloudfront get-invalidation --distribution-id DISTRIBUTION_ID --id INVALIDATION_ID
```

| Symptom | Likely cause | Investigation |
|---|---|---|
| S3 origin 403 | OAC/bucket policy/object key/KMS | Check distribution ARN condition, object path and key policy. |
| 502/504 | Origin TLS/DNS/connection/timeout | Test origin directly and inspect origin health/logs. |
| Stale content | TTL/cache key/origin headers | Inspect behavior policy and response headers; version assets. |
| Personalized data leaks | Missing cache-key dimension/shared cache | Disable shared caching or include safe dimensions; purge exposure. |
| Custom domain TLS error | Wrong cert Region/SAN/alias | Confirm ACM cert in us-east-1 and alternate domain. |
| WAF blocks valid users | Rule false positive | Inspect WAF logs; test count mode and tune. |
| Origin bypass possible | Public origin or unrestricted ALB | Restrict origin access to CloudFront path/source. |

## 10. Observability, cost and design trade-offs

Monitor requests, bytes, cache hit ratio, 4xx/5xx, origin latency, origin load, WAF blocks and logs. Cost includes request volume by geography, data transfer, invalidations, real-time/standard logs, WAF and edge functions. High cache hit ratio can reduce origin cost, but correctness and privacy matter more than maximizing hit ratio.

CloudFront vs Route 53: CloudFront delivers/caches HTTP content; Route 53 resolves DNS. CloudFront vs ALB: CloudFront is edge CDN; ALB routes live application traffic at regional load balancer.

## 11. Interview questions

1. **What is CloudFront?** Global CDN that caches/delivers content at edge locations.
2. **What is origin?** Backend source such as S3, ALB or custom HTTP server.
3. **What is cache behavior?** Path-based routing to origin and policies.
4. **Cache policy vs origin request policy?** Cache policy defines cache key/TTL; origin request policy controls forwarded values.
5. **Why cache key matters?** Missing response dimensions can leak personalized content.
6. **What is OAC?** Origin Access Control for CloudFront access to supported S3 origins.
7. **Why private S3?** Prevent direct origin exposure/bypass.
8. **Why ACM us-east-1?** CloudFront viewer certificate must be in us-east-1.
9. **What is invalidation?** Request to remove cached objects; versioned assets are often better.
10. **What causes 403 from S3?** Bucket policy/OAC/object path/KMS permission.
11. **What causes 502/504?** Origin connectivity, TLS, DNS or timeout.
12. **How prevent cache poisoning?** Correct cache key and strict handling of untrusted headers/query values.
13. **What is Origin Shield?** Optional additional cache layer to reduce origin load.
14. **How integrate WAF?** Associate web ACL and tune rules with logs/count mode.
15. **How prevent origin bypass?** Keep S3 private with OAC; restrict custom origin access.
16. **CloudFront vs Route 53?** Content delivery vs DNS resolution.
17. **CloudFront vs ALB?** Edge cache vs regional request load balancing.
18. **How debug stale content?** Inspect TTL, cache key, behavior and origin response; use versioning/invalidation.

## 12. Senior design exercise

Design a secure multi-region web front end: CloudFront with private S3 origin/OAC for static assets, ALB/API origin for dynamic traffic, WAF, ACM, versioned assets, separate cache policies and origin failover where justified. Explain how authenticated API responses avoid shared-cache leakage and how to investigate origin 5xx.

## 13. Production readiness checklist

- [ ] S3 origin private with OAC and restrictive bucket policy.
- [ ] Cache key includes all safe response-varying dimensions.
- [ ] Personalized content is not shared-cached accidentally.
- [ ] TLS certificate in us-east-1 and hostname validated.
- [ ] WAF and origin bypass controls tested.
- [ ] TTL/versioning/invalidation strategy documented.
- [ ] Logs and 4xx/5xx/origin latency monitored.
- [ ] Origin health, capacity and failover tested.
- [ ] Cost by requests/transfer/WAF/logging reviewed.

## 14. Official references

- [CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Cache and origin request policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
- [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Terraform CloudFront distribution](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudfront_distribution)
