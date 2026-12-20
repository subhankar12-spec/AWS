# Amazon Route 53 — Interview Questions and Answers

1. What is authoritative DNS? — It serves records for a zone after recursive resolution reaches the zone's authoritative name servers.
2. Hosted zone vs domain registration? — A hosted zone stores DNS records; registration delegates a domain through registrar/registry workflows.
3. Public vs private hosted zone? — Public zones answer internet DNS; private zones answer within associated VPC resolver contexts.
4. What is an alias record? — A Route 53-specific record that targets supported AWS resources and can be used at zone apex.
5. Why can DNS fail after a record change? — Delegation, TTL caches, resolver behavior, wrong zone or client cache may still serve old data.
6. What does TTL control? — How long resolvers may cache an answer; it does not force all clients to refresh immediately.
7. Weighted routing? — Distributes DNS answers according to configured weights, subject to resolver caching and client behavior.
8. Latency routing? — Returns an endpoint based on measured latency between user location and AWS Regions.
9. Failover routing? — Returns primary/secondary answers based on health-check state and routing configuration.
10. Geolocation vs geoproximity? — Geolocation uses geographic rules; geoproximity routes by geographic bias/distance and optional bias.
11. What is a health check? — A monitor for an endpoint or supported metric/alarm condition used in routing decisions.
12. Does DNS failover instantly move traffic? — No; TTLs, resolver caches and application connection behavior affect convergence.
13. How do private hosted zones resolve? — VPC Resolver answers names for associated VPCs, subject to resolver configuration.
14. What is Route 53 Resolver? — Managed DNS resolver with forwarding rules and inbound/outbound endpoints for hybrid DNS.
15. How do you debug NXDOMAIN? — Check zone authority, record name/type, delegation, private-zone association and resolver path.
16. What is DNSSEC? — DNS record signing and validation that helps protect DNS integrity.
17. Can alias target an ALB? — Yes, supported AWS resources can be alias targets.
18. Why use health checks with caution? — A shallow endpoint check can report healthy while user-facing dependencies fail.
19. What is multivalue answer routing? — Returns multiple healthy records, but is not a substitute for a load balancer.
20. How do you protect DNS changes? — Least privilege, change review, CloudTrail monitoring and controlled registrar access.
21. What is split-horizon DNS? — Different answers for the same name in different DNS views, often public and private zones.
22. What causes wrong NS delegation? — Registrar NS values do not match the hosted zone's authoritative name servers.
23. How do you validate DNS from outside AWS? — Use dig/nslookup against authoritative and recursive resolvers from multiple networks.
24. What does query logging provide? — DNS query visibility for supported resolver contexts, useful for diagnostics and security.
25. When choose Route 53 over an external DNS provider? — Consider AWS integration, routing/health features, operational model, registrar and governance requirements.

## Senior-level discussion

Explain the request flow, identity, network path, encryption, availability model, quotas, failure semantics, observability and cost. Defend at least one alternative design and describe how you would validate it in a sandbox.
