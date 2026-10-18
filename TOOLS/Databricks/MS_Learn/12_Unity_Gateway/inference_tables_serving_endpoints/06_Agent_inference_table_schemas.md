---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/06_Agent_inference_table_schemas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Agent inference table schemas

[← Inference table schema for AI Gateway (legacy)](<05_Inference_table_schema_for_AI_Gate.md>) · [Fast inference table for custom model serving endpoints →](<07_Fast_inference_table_for_custom_mo.md>) · section 6/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Request logs and assessment logs are deprecated and will be removed in a future release. See [request logs and assessment logs deprecation](<../../13_Develop_agents/request_assessment_logs/_index.md>) for migration guidance.

For agents, Databricks creates three inference tables for each deployment to log requests and responses to and from the model serving endpoint:

| Inference table | Example Azure Databricks table name | Table contents |
| --- | --- | --- |
| Payload | `{catalog_name}.{schema_name}.{model_name}_payload` | Raw JSON request and response payloads |
| Payload request logs | `{catalog_name}.{schema_name}.{model_name}_payload_request_logs` | Formatted request and responses, MLflow traces |
| Payload assessment logs | `{catalog_name}.{schema_name}.{model_name}_payload_assessment_logs` | Formatted feedback, as provided in the Review App, for each request |

Users can expect the data in payload tables within one hour of interacting with the serving endpoint. Payload request logs and assessment logs might take longer to populate, and are derived from the raw payload table. You can extract request and assessment logs from the payload table yourself. Deletions and updates to the payload table are not reflected in the payload request logs or the payload assessment logs.

Note

If you have Azure Storage Firewall enabled, reach out to your Databricks account team to enable inference tables for your endpoints.

The following shows the schema for the Payload request logs table:

| Column name | Description | Type |
| --- | --- | --- |
| `databricks_request_id` | A Azure Databricks generated request identifier attached to all model serving requests. | STRING |
| `client_request_id` | An optional client generated request identifier that can be specified in the model serving request body. | STRING |
| `date` | The UTC date on which the model serving request was received. | DATE |
| `timestamp_ms` | The timestamp in epoch milliseconds on when the model serving request was received. | LONG |
| `timestamp` | Timestamp of the request. | TIMESTAMP |
| `status_code` | The HTTP status code that was returned from the model. | INT |
| `sampling_fraction` | The sampling fraction used in the event that the request was down-sampled. This value is between 0 and 1, where 1 represents that 100% of incoming requests were included. | DOUBLE |
| `execution_time_ms` | The execution time in milliseconds for which the model performed inference. This does not include overhead network latencies and only represents the time it took for the model to generate predictions. | LONG |
| `conversation_id` | The conversation id extracted from request logs. | STRING |
| `request` | The last user query from the user's conversation. | STRING |
| `response` | The last response to the user. | STRING |
| `request_raw` | The string representation of request. | STRING |
| `response_raw` | String representation of response. | STRING |
| `trace` | String representation of trace extracted from the `databricks_options` of response Struct. | STRING |
| `request_metadata` | A map of metadata related to the model serving endpoint associated with the request. This map contains the endpoint name, model name, and model version used for your endpoint. | MAP<STRING, STRING> |
| `schema_version` | The schema version. | STRING |

The following shows the schema for the Payload assessment logs table:

| Column name | Description | Type |
| --- | --- | --- |
| `request_id` | A Databricks request ID. | STRING |
| `step_id` | The step ID, derived from retrieval assessment. | STRING |
| `source` | A struct field containing the information on who created the assessment. | STRUCT |
| `timestamp` | Timestamp of request. | TIMESTAMP |
| `text_assessment` | Thee data for any feedback on the agent's responses from the review app. | STRING |
| `retrieval_assessment` | The data for any feedback on the documents retrieved for a response. | STRING |
