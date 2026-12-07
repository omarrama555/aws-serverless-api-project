# Architecture decisions

Each entry records the decision, the alternative that was rejected, and the reason.

## ADR-1 — DynamoDB instead of Amazon RDS

**Decision:** store assets in DynamoDB with `ownerId` as the partition key.

**Rejected:** RDS (MySQL/PostgreSQL).

**Why:** the access patterns are known in advance and are all key-based: list the assets
of one owner, fetch one asset, list by status. DynamoDB answers those in one request,
scales without capacity planning, and has no instance to patch or pay for while idle.
RDS would add a managed instance, a connection pool inside Lambda and a monthly bill for
a workload that never needs joins.

## ADR-2 — API Gateway instead of an Application Load Balancer

**Decision:** API Gateway REST API as the entry point.

**Rejected:** ALB in front of Lambda.

**Why:** the ALB cannot validate a Cognito JWT, so every function would have to verify the
token itself. API Gateway provides the Cognito authorizer, per-method throttling, request
validation and usage plans in the same resource, which removes duplicated code from all
five functions.

## ADR-3 — Cognito instead of authentication inside the Lambda

**Decision:** Cognito User Pool for sign-up, sign-in and token issuance.

**Rejected:** a users table plus password hashing inside the functions.

**Why:** password storage, hashing parameters, lockout, token expiry and refresh are
security-critical and easy to get wrong. A managed identity service handles them, and the
API only has to trust a signed token.

## ADR-4 — Provisioned capacity instead of on-demand for DynamoDB

**Decision:** 25 read and 25 write capacity units, provisioned.

**Rejected:** on-demand capacity.

**Why:** the AWS free allowance for DynamoDB applies to provisioned capacity. At this
traffic level the provisioned units are never exhausted, so the table stays inside the
Always Free allowance. On-demand would be billed from the first request.

## ADR-5 — No WAF, throttling instead

**Decision:** API Gateway stage throttling for abuse protection.

**Rejected:** AWS WAF with managed rule groups.

**Why:** WAF carries a fixed monthly cost per web ACL and per rule, which is not justified
for a project of this size, while throttling already stops a single client from exhausting
concurrency or capacity. For a public consumer API, WAF would be added at CloudFront.
