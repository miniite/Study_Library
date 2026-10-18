---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses to inference tables

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Unity Gateway inference tables to monitor requests and responses for Unity Gateway model services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use inference tables to monitor [Unity Gateway](<../28_AI_governance/ai_gateway.md>) model services.

Note

Inference tables are a billed Unity Gateway feature. Azure Databricks charges for the requests and responses that inference tables log. See [Unity Gateway pricing](https://www.databricks.com/product/pricing/ai-gateway).

## What are Unity Gateway inference tables?

Unity Gateway inference tables log requests and responses from your model services to Unity Catalog Delta tables. You can use this data for monitoring, debugging, and optimizing your models.

Common use cases include:

- **Debugging**: Analyze request and response payloads to troubleshoot issues.
- **Monitoring**: Track model performance and identify anomalies.
- **Optimization**: Review interactions to improve model prompts and configurations.
- **Compliance**: Maintain audit logs of all model interactions.

## Requirements

- A Azure Databricks workspace in a [Unity Gateway supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#model-serving-features-availability).
- Unity Catalog enabled for your workspace. See [Enable a workspace for Unity Catalog](<../27_Unity_Catalog/enable_workspaces.md>).
- The `MANAGE` privilege on the model service. Both the creator and the modifier of the model service must have this privilege.
- The `CREATE TABLE` privilege in the specified Unity Catalog catalog and schema.
- The `USE CATALOG` privilege on the specified catalog.
- The `USE SCHEMA` privilege on the specified schema.
- The catalog cannot be an OpenSharing catalog to the current metastore.
- Databricks recommends enabling [predictive optimization](<../21_Tables/predictive_optimization/02_Enable_predictive_optimization.md#enable-predictive-optimization>) for improved performance.

To use a catalog backed by default storage, a workspace admin must enable **Zerobus Ingest Default Storage** in **Settings > Previews**. See [Manage Databricks previews](<../25_Administration/manage_previews.md>).

## Enable inference tables

Inference tables can only be configured after you create a model service.

To enable inference tables:

1. In the sidebar, click **AI Gateway**.
2. Click the model service name to open the model service page.
3. Click **Set Up** next to **Inference tables**.
4. Specify the catalog and schema where you want to store the inference table.
5. Click **Save**.

The owner of the inference table is the user who created the model service. All ACLs follow standard Unity Catalog permissions and can be modified by the table owner.

Note

Specifying an existing table is not supported. When you enable inference tables, Azure Databricks automatically creates a new one for you after the endpoint receives its first request. Rows can take up to an hour to appear in the table after the endpoint receives its first request.

Warning

The inference table could stop logging data or become corrupted if you do any of the following:

- Change the table schema.
- Change the table name.
- Delete the table.

## Disable inference tables

To disable inference tables:

1. In the sidebar, click **AI Gateway**.
2. Click the model service name to open the model service page.
3. Click the edit icon next to **Inference tables**.
4. Click **Disable inference tables**.

## Query the inference table

You can view the table in the UI, or query the table from Databricks SQL or a notebook.

To view the table in the UI, click the inference table link on the model service page to open the table in Catalog Explorer.

To query the table from Databricks SQL or a notebook:

```sql
SELECT * FROM <catalog>.<schema>.<payload_table>
```

Replace `<catalog>`, `<schema>`, and `<payload_table>` with your table location.

## Inference table schema

Unity Gateway inference tables have the following schema:

| Column name | Type | Description | Example |
| --- | --- | --- | --- |
| `request_id` | STRING | A unique identifier for the request. | `7a99b43cb46c432bb0a7814217701909` |
| `invocation_id` | STRING | A unique identifier for each individual inference call. Multiple invocations can share the same `request_id`, such as guardrail checks or multi-turn agent calls. Use `invocation_id` to distinguish them. | `c0a8012e-9f3b-4d21-8a7e-1b2c3d4e5f60` |
| `request_tags` | MAP | Tags associated with the request. | `{"team": "engineering"}` |
| `event_time` | TIMESTAMP | The timestamp when the request was received. | `2024-05-17T13:47:13.282-07:00` |
| `status_code` | INT | The HTTP status code of the response. | `200` |
| `sampling_fraction` | DOUBLE | The sampling fraction if down-sampling was used. A value of 1 means no down-sampling. | `1` |
| `latency_ms` | LONG | The total latency in milliseconds. | `300` |
| `time_to_first_byte_ms` | LONG | The time to first byte in milliseconds. | `200` |
| `request` | STRING | The raw JSON request payload. | `{"messages": [...], ...}` |
| `response` | STRING | The raw JSON response payload. | `{"choices": [...], ...}` |
| `destination_type` | STRING | The type of destination (for example, external model or foundation model). | `PAY_PER_TOKEN_FOUNDATION_MODEL` |
| `destination_name` | STRING | The name of the destination model or provider. | `system.ai.gpt-5-2` |
| `destination_model` | STRING | The specific model used for the request. | `GPT-5.2` |
| `logging_error_codes` | ARRAY | Error codes if logging failed (for example, `MAX_REQUEST_SIZE_EXCEEDED`). | `["MAX_RESPONSE_SIZE_EXCEEDED"]` |
| `requester` | STRING | The ID of the user or service principal that made the request. | `databricks.engineer@databricks.com` |
| `schema_version` | STRING | The schema version of the inference table record. | `0` |

## Limitations

- **Private endpoints not supported**: Inference tables cannot be created in storage secured through a private endpoint. See [Zerobus Ingest quotas](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-quotas).
- **Delivery backed by Zerobus**: Inference tables deliver logs through Zerobus and share its latency, at-least-once delivery, and retention behavior. See [Zerobus Ingest quotas](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-quotas).
- **Maximum payload size**: Requests and responses larger than 10 MiB aren't logged. The `logging_error_codes` column indicates when this occurs with `MAX_REQUEST_SIZE_EXCEEDED` or `MAX_RESPONSE_SIZE_EXCEEDED`.
- **Error responses**: Logs may not be populated for requests that return 401, 403, 429, or 500 errors.

## Additional resources

- [Track model usage](<usage_tracking/_index.md>)
- [Apply rate limits to model and MCP services](<rate_limits.md>)
- [Configure routing and fallbacks for models](<configure_traffic_splitting.md>)
