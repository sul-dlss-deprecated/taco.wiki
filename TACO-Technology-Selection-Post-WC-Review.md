This page reviews our technology selections for the TACO prototype at the end of the work cycle. See the documentation and motivating factors for our original technology selections here: https://github.com/sul-dlss-labs/taco/wiki/TACO-Technology-Selection-Info-Page

| Technology | Pros | Cons | General Notes |
| ---------- | ---- | ---- | ------------- |
| AWS dynamodb |     | Cannot handle empty strings; Number casting for round-tripping is a pain; need to cast empty arrays to keep them in data for round-tripping; limited number of indexes available; |               |
| AWS ECS (elastic container service) | | | |
| AWS kinesis | | | |
| AWS s3 | | | |
| CircleCI | | | |
| Docker | | | |
| Functional Reactive Programming (FRP) backend for processing | | | |
| Go (golang)  | | | |
| go-swagger framework | | | |
| Swagger 2.0 (REST API Specification) | | | |
