---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk/03_Query_trace_tables_with_SQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces - Query trace tables with SQL

[← Search query syntax](<02_Search_query_syntax.md>) · [Read trace data →](<04_Read_trace_data.md>) · section 3/9 of [Programmatic access to traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When traces are stored in Unity Catalog, you can query them with Databricks SQL in addition to the SDK. The MLflow service stores span data in OpenTelemetry-compliant tables and automatically creates Databricks SQL views that transform that data into the MLflow format. To set up Unity Catalog trace storage, see [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>).

Azure Databricks recommends querying the views (or using the SDK) rather than the underlying OpenTelemetry tables, whose schemas can change over time. For large trace volumes, view performance can degrade: create a [materialized view](<../../07_Data_Engineering/materialized_views.md>) over the views and update it incrementally, or use the SDK for best performance on recent data.

### `{table_prefix}_trace_unified`

A unified view of all trace data, grouped by trace ID. Each row holds the raw span data plus the trace metadata (MLflow tags, metadata, and assessments). Top-level columns:

```text
trace_id: STRING
client_request_id: STRING
request_time: TIMESTAMP
state: STRING
execution_duration_ms: DOUBLE
request: STRING
response: STRING
trace_metadata: VARIANT
tags: MAP<STRING, STRING>
spans: LIST<STRUCT>          # per-span records: name, kind, timing, attributes, status, events, links
assessments: LIST<STRUCT>    # feedback and expectation records with source, value, rationale, metadata
```

The `trace_metadata` column and span `attributes` fields are [`VARIANT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/variant-type). Read them with colon-path syntax and cast to the type you need, rather than with map key lookup:

```sql
SELECT spans[0].attributes:`mlflow.spanInputs`::STRING FROM my_catalog.my_schema.my_prefix_trace_unified
```

### `{table_prefix}_trace_metadata`

Contains only the MLflow tags, metadata, and assessments grouped by trace ID. It is more performant than the unified view when you need MLflow annotation data but not span data. Columns: `trace_id`, `client_request_id`, `tags`, `trace_metadata`, and `assessments` (same structure as in the unified view).

### Annotation data formats

MLflow annotation entities (metadata, tags, assessments, and run links) are also stored in the `{table_prefix}_otel_annotations` table, one row per entity with a typed `annotation_type` (`METADATA`, `TAG`, `FEEDBACK`, `EXPECTATION`, or `RUN_LINK`). The table is append-only with soft deletes, so de-duplicate on retrieval: take the latest row per `annotation_id` (order by `updated_at` descending) and drop rows where `deleted_at` is set. The `value` and `metadata` columns are `VARIANT` (JSON). For assessments, user-supplied metadata sits alongside internal MLflow keys (prefixed `mlflow.`); ignore the internal keys when reading user metadata.

### Analyze query performance

To diagnose slow queries, inspect query profiles in the SQL warehouse [query history](<../../09_Data_warehousing/query_history.md>): open the **SQL warehouses** page, select your warehouse, and click **Query history**. Filter for queries with **MLflow** as the source, then open a query to view its profile and check:

- **Scheduling time**: High scheduling time means queries are queued behind heavy warehouse load. Switch to a different warehouse in the MLflow UI, or configure a different warehouse in your client.
- **Overall query performance**: For consistently slow queries, use a [larger SQL warehouse](<../../18_Compute/create/_index.md>), tighten the bounds on `trace.timestamp_ms`, and remove other filter predicates where possible.
