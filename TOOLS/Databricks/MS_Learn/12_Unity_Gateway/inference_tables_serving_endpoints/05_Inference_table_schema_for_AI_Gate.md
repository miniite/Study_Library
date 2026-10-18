---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/05_Inference_table_schema_for_AI_Gate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Inference table schema for AI Gateway (legacy)

[← Query and analyze results in the inference table](<04_Query_and_analyze_results_in_the_i.md>) · [Agent inference table schemas →](<06_Agent_inference_table_schemas.md>) · section 5/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Inference tables enabled using AI Gateway (legacy) have the following schema:

| Column name | Description | Type |
| --- | --- | --- |
| `request_date` | The UTC date on which the model serving request was received. | DATE |
| `databricks_request_id` | A Azure Databricks generated request identifier attached to all model serving requests. | STRING |
| `client_request_id` | The user-provided request identifier that can be specified in the model serving request body. | STRING |
| `request_time` | The timestamp at which the request is received. | TIMESTAMP |
| `status_code` | The HTTP status code that was returned from the model. | INT |
| `sampling_fraction` | The sampling fraction used in the event that the request was down-sampled. This value is between 0 and 1, where 1 represents that 100% of incoming requests were included. | DOUBLE |
| `execution_duration_ms` | The time in milliseconds for which the model performed inference. This does not include overhead network latencies and only represents the time it took for the model to generate predictions. | BIGINT |
| `request` | The raw request JSON body that was sent to the model serving endpoint. | STRING |
| `response` | The raw response JSON body that was returned by the model serving endpoint. | STRING |
| `served_entity_id` | The unique ID of the served entity. | STRING |
| `logging_error_codes` | The errors that occurred when the data could not be logged. Error codes include `MAX_REQUEST_SIZE_EXCEEDED` and `MAX_RESPONSE_SIZE_EXCEEDED`. | ARRAY |
| `requester` | The ID of the user or service principal whose permissions are used for the invocation request of the serving endpoint. This field returns `NULL` for [route-optimized](<../../15_Machine_learning/route_optimization.md>) custom model endpoints. | STRING |
