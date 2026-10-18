---
id: "TOOLS/Databricks/MS_Learn/25_Administration/pipeline_events/02_Detailed_schema_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline events system table reference - Detailed schema reference

[← Requirements](<01_Requirements.md>) · [Example queries →](<03_Example_queries.md>) · section 2/6 of [Pipeline events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Reference for the pipeline events system table for Lakeflow pipelines. Documents the schema, severity levels, common event types, and example queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Pipeline events table schema

The pipeline events table is append-only. Each row records a single event emitted by a pipeline update at the time it was emitted, and rows are never modified or deleted in place.

Which fields are populated on a row depends on the event type. `error`, `update_id`, and many `origin.*` sub-fields are set only on events where they apply, and the structure of the `details` field also varies by `event_type`.

Use this table to query historical pipeline activity, to build alerts on pipeline failures, and to correlate pipeline behavior with other Lakeflow system tables.

**Table path**: `system.lakeflow_pipeline_events_preview.pipeline_events`

**Primary key**: `(account_id, pipeline_event_id)`

| Column name | Data type | Description | Notes |
| --- | --- | --- | --- |
| `account_id` | string | The ID of the account this pipeline event belongs to |  |
| `workspace_id` | string | The ID of the workspace this pipeline event belongs to |  |
| `pipeline_id` | string | The ID of the pipeline that emitted the event |  |
| `update_id` | string | The ID of the pipeline update that emitted the event |  |
| `pipeline_event_id` | string | Globally unique identifier for the event |  |
| `event_type` | string | The type of event (for example, `flow_progress`, `update_progress`, `create_update`) | See [Event type values](#event-type) for the full set of values. |
| `origin` | struct | Contextual metadata about the origin of the event like cloud provider, region, pipeline type, table or flow names, and other identifiers | See [Origin struct fields](#origin-struct). |
| `message` | string | Human-readable description of the event | May be empty for some events. |
| `level` | string | Severity level of the event | One of `INFO`, `WARN`, `ERROR`, `METRICS`. See [Level values](#event-level). |
| `maturity_level` | string | Stability of the event schema | One of `STABLE`, `EVOLVING`, `DEPRECATED`. See [Maturity level values](#maturity-level). |
| `error` | struct | Error details. Populated only for events that carry error information | See [Error struct fields](#error-struct). |
| `details` | variant | Event-specific payload. The fields it contains depend on the `event_type` | See [Details field](#details-field). |
| `event_time` | timestamp | The time the event was emitted by the pipeline | Timezone recorded as `+00:00` (UTC). |

### Origin struct fields

| Sub-field | Data type | Description |
| --- | --- | --- |
| `cloud` | string | Cloud provider (for example, `AWS`, `AZURE`, `GCP`) |
| `region` | string | Cloud provider region |
| `org_id` | bigint | Workspace organization ID |
| `pipeline_type` | string | The type of pipeline |
| `pipeline_name` | string | The user-supplied name of the pipeline |
| `cluster_id` | string | The compute cluster ID backing the pipeline update |
| `maintenance_id` | string | The ID of the maintenance update, if the event is from a maintenance run |
| `dataset_name` | string | The name of the dataset (table or view) the event refers to |
| `sink_name` | string | The name of the sink the event refers to |
| `catalog_name` | string | The Unity Catalog catalog name |
| `schema_name` | string | The Unity Catalog schema name |
| `flow_id` | string | The ID of the flow the event refers to |
| `flow_name` | string | The name of the flow the event refers to |
| `batch_id` | bigint | The micro-batch ID for streaming flows. `bigint` for compatibility |
| `request_id` | string | The request ID that initiated the action |
| `materialization_name` | string | The materialization name |
| `operation_id` | string | The operation ID |
| `source_name` | string | The name of the data source |
| `uc_table_id` | string | The Unity Catalog table ID |
| `ingestion_source_type` | string | The type of ingestion source (for example, `SQL_SERVER`, `SALESFORCE`) |
| `ingestion_source_connection_name` | string | The connection name for the ingestion source |
| `ingestion_source_catalog_name` | string | The source catalog name in the upstream system |
| `ingestion_source_schema_name` | string | The source schema name in the upstream system |
| `ingestion_source_table_name` | string | The source table name in the upstream system |
| `ingestion_source_table_version` | string | The source table version, where applicable |

### Error struct fields

| Sub-field | Data type | Description |
| --- | --- | --- |
| `fatal` | boolean | Whether the error caused the update to terminate |
| `exceptions` | array<struct> | Chain of exceptions associated with the error (root cause last) |
| `exceptions[].sql_state` | string | SQLSTATE code, if available |
| `exceptions[].error_class` | string | Databricks error class, if available |

### Details field

The `details` column is a `VARIANT`, and the fields it contains depend on the `event_type`. For the fields available under each event type, see [Pipeline event log schema](<../../07_Data_Engineering/monitor_event_log_schema/_index.md>). Use the `variant_get` function or dot syntax to read nested values. See the example queries below for typical access patterns.

The `event_type` key wraps the payload. For example, a `flow_progress` event's metrics are at `$.flow_progress.metrics`, not `$.metrics`. Include the event-type key in every path.

```sql
-- Using variant_get (lets you cast to a specific type)
SELECT
  pipeline_id,
  event_time,
  variant_get(details, '$.flow_progress.status', 'STRING')                       AS flow_status,
  variant_get(details, '$.flow_progress.metrics.num_output_rows', 'BIGINT')      AS rows_written,
  variant_get(details, '$.flow_progress.metrics.backlog_bytes', 'BIGINT')        AS backlog_bytes
FROM
  system.lakeflow_pipeline_events_preview.pipeline_events
WHERE
  event_type = 'flow_progress'
  AND event_time >= current_timestamp() - INTERVAL 1 HOUR
```

```sql
-- Using dot syntax (returns VARIANT, cast when needed)
SELECT
  pipeline_id,
  event_time,
  details:flow_progress.status::STRING               AS flow_status,
  details:flow_progress.metrics.num_output_rows::BIGINT AS rows_written
FROM
  system.lakeflow_pipeline_events_preview.pipeline_events
WHERE
  event_type = 'flow_progress'
  AND event_time >= current_timestamp() - INTERVAL 1 HOUR
```
