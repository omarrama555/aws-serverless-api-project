# Architecture diagram — source and export

Files in this folder:

- `architecture.drawio` — editable source (open with https://app.diagrams.net)
- `architecture.png` — the exported image embedded in the README

## How the diagram was built

1. Open https://app.diagrams.net, choose **Blank Diagram**.
2. Enable AWS shapes: **More Shapes** (bottom left) → **Networking** → **AWS 2024**.
3. Place the shapes left to right:
   - Client (technician / Postman)
   - CloudFront
   - API Gateway (REST API)
   - Cognito User Pool, above API Gateway, with an arrow into API Gateway labelled `JWT authorizer`
   - Five Lambda functions stacked: createAsset, getAsset, listAssets, updateAsset, deleteAsset
   - DynamoDB table `Assets`, with one arrow from each Lambda
   - X-Ray at the bottom, with dashed arrows from API Gateway, the Lambdas and DynamoDB
4. Label every arrow with what travels on it: `HTTPS`, `JSON`, `JWT`.
5. Export: **File → Export as → PNG**, then save as `architecture.png` in this folder.
