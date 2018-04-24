This page reviews our technology selections for the TACO prototype at the end of the work cycle. See the documentation and motivating factors for our original technology selections here: https://github.com/sul-dlss-labs/taco/wiki/TACO-Technology-Selection-Info-Page

| Technology | Pros | Cons | General Notes |
| ---------- | ---- | ---- | ------------- |
| AWS dynamodb |     | Cannot handle empty strings; Number casting for round-tripping is a pain; need to use a custom marshal/unmarshal to keep empty arrays in the data for round-tripping[1]; limited number of indexes available; |               |
| AWS ECS (elastic container service) | | | |
| AWS kinesis | | | |
| AWS s3 | | | |
| CircleCI | | | |
| Docker | | | |
| Functional Reactive Programming (FRP) backend for processing | | | |
| Go (golang)  | | | |
| go-swagger framework | | | |
| Swagger 2.0 (REST API Specification) | | | |

1. The need to store empty strings, nulls, and empty arrays is related to the requirements for Updating a resource's metadata - i.e., someone may pass in an empty array to indicate a required deletion of the existing values in that array in the DynamoDB database record for that resource.