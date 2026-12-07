# IT Asset Registry API — Serverless REST API on AWS

**Student:** Omar Ramadan
**Course:** AWS Solutions Architect – Associate (SAA-C03), Manara
**Project type:** Serverless REST API with Cognito authentication, DynamoDB and CloudFront

---

## 1. Overview

The IT Asset Registry API is a serverless REST API that lets an IT team keep a single
source of truth for company devices: laptops, desktops, monitors, printers, network
gear, CCTV recorders and fingerprint/attendance terminals.

Each technician signs in, and the API returns only the records that belong to their
account. Records can be created, read, updated and deleted through a JSON API, and every
request is authenticated with a Cognito-issued JWT before any business logic runs.

The project was chosen because it mirrors a real problem in an IT department: asset
records usually live in spreadsheets that go stale, and the people who need them most
(on-site technicians) need them from a phone, not from a shared drive.

## 2. Architecture

![Architecture diagram](diagram/architecture.png)

```mermaid
flowchart LR
    U[Technician / Postman] -->|HTTPS| CF[CloudFront]
    CF --> APIGW[API Gateway - REST API]
    APIGW -->|JWT authorizer| COG[Cognito User Pool]
    APIGW --> F1[Lambda - createAsset]
    APIGW --> F2[Lambda - getAsset]
    APIGW --> F3[Lambda - listAssets]
    APIGW --> F4[Lambda - updateAsset]
    APIGW --> F5[Lambda - deleteAsset]
    F1 --> DDB[(DynamoDB - Assets table)]
    F2 --> DDB
    F3 --> DDB
    F4 --> DDB
    F5 --> DDB
    APIGW -.traces.-> XR[AWS X-Ray]
    F1 -.traces.-> XR
    DDB -.traces.-> XR
```

The diagram is also provided as `diagram/architecture.drawio` (editable source) and
`diagram/architecture.png` (the exported image used above).

## 3. AWS Services and Why

| Service | Role in this project | Why this service |
|---|---|---|
| Amazon Cognito (User Pool) | Sign-up, sign-in and JWT issuance. The API trusts only tokens signed by this pool. | Authentication is a solved problem. Writing password hashing, lockout and token rotation by hand would be more code and more risk than using a managed identity service. |
| Amazon API Gateway (REST API) | Single entry point. Validates the JWT with a Cognito authorizer, applies throttling, routes to the right Lambda, and returns the response. | It provides the authorizer, per-method throttling and usage plans in one place. An Application Load Balancer cannot validate a Cognito token, so every Lambda would have to do it again. |
| AWS Lambda (5 functions) | One function per operation: createAsset, getAsset, listAssets, updateAsset, deleteAsset. | The workload is bursty and low volume. Paying for idle servers would be waste, and each function scales independently with no patching. |
| Amazon DynamoDB | Stores the asset records. Partition key `ownerId`, sort key `assetId`. | Access patterns are known in advance (list a technician's assets, fetch one asset). A key-value design answers them in a single request, with no joins and no schema migration. A GSI covers the "filter by status" case. |
| Amazon CloudFront | Sits in front of the API, terminates TLS at the edge and caches GET responses. | Lower latency for technicians working from different sites, basic DDoS absorption, and caching removes repeat reads from Lambda and DynamoDB. |
| AWS X-Ray | Traces each request across API Gateway, Lambda and DynamoDB. | When a call is slow, the trace shows whether the time went to cold start, the function, or the database, instead of guessing. |

### Deliberate omissions

- **No WAF.** For a project at this scale, API Gateway throttling (rate and burst limits
  per method) plus the Cognito authorizer covers abuse and cost protection without the
  fixed monthly cost of a web ACL. In production with a public consumer audience, WAF
  managed rule groups would be added at the edge.
- **No VPC.** Lambda talks to DynamoDB over the AWS network; putting the functions in a
  VPC would add ENI management and NAT cost for no security benefit here, because
  DynamoDB is not reachable from the internet.

## 4. Request Flow

1. The technician signs in through the Cognito hosted UI. Cognito returns an ID token,
   an access token and a refresh token.
2. The client calls the API, for example `GET /assets`, and sends the access token in the
   `Authorization` header.
3. The request reaches CloudFront, which forwards it to the API Gateway origin.
4. API Gateway runs the Cognito authorizer: it validates the token signature against the
   User Pool's JWKS, checks the issuer and the expiry.
5. If the token is missing, expired or invalid, API Gateway returns `401 Unauthorized`.
   The Lambda function is never invoked, so no compute is spent on unauthenticated calls.
6. If the token is valid, API Gateway invokes the matching Lambda and passes the verified
   claims in the request context.
7. The Lambda reads `sub` (the stable user identifier) from the token claims — never from
   the request body or query string — and uses it as the DynamoDB partition key.
8. DynamoDB returns the items for that partition, and the Lambda returns a JSON response
   with the appropriate status code.
9. X-Ray records the segment timings for the whole path.

## 5. Data Model

Single-table design, one item per asset.

```
Table: Assets
Partition key: ownerId  (String)  -- Cognito user sub
Sort key:      assetId  (String)  -- UUID generated by the create function

GSI: status-index
  Partition key: ownerId (String)
  Sort key:      status  (String)
  Projection:    INCLUDE (name, type, serialNumber, assignedTo)
```

Example item:

```json
{
  "ownerId": "8f14e45f-ceea-467a-9d0b-1a2b3c4d5e6f",
  "assetId": "a1b2c3d4-0001-4a2b-9c3d-000000000001",
  "name": "Dell Latitude 5540",
  "type": "Laptop",
  "status": "In use",
  "serialNumber": "5CD1234ABC",
  "assignedTo": "Nour Hassan",
  "location": "Head Office - 3rd floor",
  "purchaseDate": "2026-02-14",
  "createdAt": "2026-12-07T10:15:00Z",
  "updatedAt": "2026-12-07T10:15:00Z"
}
```

Access patterns:

| Access pattern | Operation | Index |
|---|---|---|
| List all assets for the signed-in technician | Query `ownerId = sub` | base table |
| Fetch one asset | GetItem `ownerId + assetId` | base table |
| List assets by status (e.g. all "Under repair") | Query `ownerId = sub AND status = :s` | `status-index` |
| Delete one asset | DeleteItem `ownerId + assetId` | base table |

`ownerId` is the partition key on purpose: the most frequent question is "what does this
technician own", and that becomes a single partition query. Keeping `assetId` as the sort
key allows a direct GetItem for one record without a scan.

## 6. Security Design

- **Authentication** is delegated to Cognito. The API never sees a password.
- **Authorisation by ownership.** The `ownerId` used in every DynamoDB operation comes
  from the verified token claim (`sub`), not from user input. A caller cannot read or
  modify another technician's records by changing a request parameter.
- **Least privilege.** Each Lambda has its own IAM execution role, scoped to the
  `Assets` table and its index with the specific actions it needs
  (`dynamodb:GetItem`, `PutItem`, `UpdateItem`, `DeleteItem`, `Query`). There is no
  wildcard resource and no permission on any other service.
- **Input validation** happens in the function before any write: required fields, allowed
  `type` and `status` values, and a maximum length per field.
- **Transport** is HTTPS end to end; CloudFront enforces TLS to viewers and to the origin.
- **Abuse protection** is API Gateway throttling on the stage (rate and burst limits), so
  a single client cannot exhaust the Lambda concurrency or the DynamoDB capacity.
- **No secrets in code.** Configuration such as the table name is passed as an
  environment variable; nothing sensitive is stored in the repository.

## 7. Cost Considerations

The design was chosen so that an idle month costs effectively nothing:

| Service | Free allowance used | Notes |
|---|---|---|
| AWS Lambda | 1 million requests and 400,000 GB-seconds per month (Always Free) | A 256 MB function for a few hundred calls a day stays far inside it |
| Amazon DynamoDB | 25 GB storage and 25 read / 25 write capacity units in provisioned mode (Always Free) | Provisioned mode is used deliberately, because the free allowance applies to provisioned capacity, not on-demand |
| Amazon CloudFront | 1 TB data transfer out and 10 million HTTP/HTTPS requests per month (Always Free) | JSON responses are small |
| Amazon API Gateway | Billed per million REST calls | Small at this volume; covered by new-account credits on the AWS Free plan |
| Amazon Cognito | Priced on monthly active users, with a free tier | Negligible for a team-sized user base |
| AWS X-Ray | Billed per trace recorded | Sampling keeps the volume low |

What was avoided on purpose: NAT Gateway (about USD 32 per month if left running), EC2
instances, RDS and WAF, none of which the architecture needs.

## 8. Testing

The following cases define the expected behaviour of the API. Each one is a request that
can be replayed with Postman or curl against the deployed stage.

| # | Test | Request | Expected result |
|---|---|---|---|
| 1 | Sign-up and sign-in | Cognito hosted UI | Tokens returned; user appears in the User Pool |
| 2 | Call without a token | `GET /assets` | `401 Unauthorized`, no Lambda invocation |
| 3 | Call with an expired token | `GET /assets` with an old token | `401 Unauthorized` |
| 4 | Create an asset | `POST /assets` with a valid token | `201 Created`, `assetId` returned |
| 5 | Create with a missing field | `POST /assets` without `name` | `400 Bad Request` with the field named |
| 6 | List assets | `GET /assets` | `200 OK`, only the caller's items |
| 7 | Fetch one asset | `GET /assets/{assetId}` | `200 OK` for the owner, `404` for anyone else |
| 8 | Update an asset | `PUT /assets/{assetId}` | `200 OK`, `updatedAt` changed |
| 9 | Delete an asset | `DELETE /assets/{assetId}` | `204 No Content`, item gone on the next read |
| 10 | Throttling | Burst above the stage limit | `429 Too Many Requests` |

Test 7 is the one that proves the ownership model: the same `assetId` requested by a
different user must return `404`, not the record.

## 9. Deployment Outline

1. Create the Cognito User Pool and an app client with the hosted UI enabled.
2. Create the `Assets` DynamoDB table with the keys above and the `status-index` GSI.
3. Create five Lambda functions (Python 3.12 or Node.js 20) with the table name in an
   environment variable, and one IAM role per function scoped to the table.
4. Create the REST API in API Gateway, add the Cognito authorizer, and wire the five
   routes: `POST /assets`, `GET /assets`, `GET /assets/{assetId}`,
   `PUT /assets/{assetId}`, `DELETE /assets/{assetId}`.
5. Enable throttling on the stage and enable X-Ray tracing on the stage and the functions.
6. Create the CloudFront distribution with the API Gateway stage as origin, and cache
   only `GET` requests.
7. Deploy to the `prod` stage and run the test cases in section 8.

## 10. What I Would Improve Next

1. **Pagination.** `GET /assets` returns the whole partition today. A `limit` and a
   `nextToken` based on `LastEvaluatedKey` would keep responses small as the table grows.
2. **API Gateway caching.** Enabling the stage cache for `GET` would cut Lambda
   invocations further; it is left off here because the cache has an hourly cost that is
   not justified at this volume.
3. **CI/CD and alarms.** A pipeline (SAM or CDK plus GitHub Actions) to deploy both
   stages, and CloudWatch alarms on Lambda errors, throttles and p95 latency, so a
   regression is caught before a technician reports it.
