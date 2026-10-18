---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk/02_Search_query_syntax"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces - Search query syntax

[← `mlflow.search_traces()` API](<01_mlflow_search_traces_API.md>) · [Query trace tables with SQL →](<03_Query_trace_tables_with_SQL.md>) · section 2/9 of [Programmatic access to traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `filter_string` argument uses a SQL-like query language to filter traces. String values must be wrapped in single quotes (for example, `trace.status = 'OK'`), and numeric values must not be quoted (for example, `trace.execution_time_ms > 1000`). Combine conditions with `AND`. The `OR` operator is not supported.

### Supported filters and comparators

The following fields and comparators are supported on Databricks-managed MLflow.

Note

Filters marked **(UC only)** are supported only for MLflow traces stored in Unity Catalog. See [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>).

| Field type | Fields | Comparators | Example |
| --- | --- | --- | --- |
| **Trace status** | `trace.status` | `=`, `!=` | `trace.status = 'OK'` |
| **Trace timestamps** | `trace.timestamp_ms`, `trace.execution_time_ms`, `trace.end_time_ms` (UC only) | `=`, `!=`, `>`, `<`, `>=`, `<=` | `trace.end_time_ms > 1762408895531` |
| **Trace IDs** | `trace.run_id` | `=` | `trace.run_id = 'run_id'` |
| **String fields** | `trace.client_request_id` (UC only), `trace.name` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE` | `trace.name LIKE '%Generate%'` |
| **Request and response content** (UC only) | `trace.request`, `trace.response` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE` | `trace.request LIKE '%weather%'` |
| **Token count** (UC only) | `trace.token_count` | `=`, `!=`, `>`, `<`, `>=`, `<=` | `trace.token_count > 1000` |
| **Linked prompts** | `prompt` | `=` (format: `'name/version'`) | `prompt = 'qa-system-prompt/4'` |
| **Span name, type, status, and service name** (UC only) | `span.name`, `span.type`, `span.status`, `span.service_name` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE` | `span.type RLIKE '^LLM'` |
| **OTel span attributes** (UC only) | `span.attributes.<key>` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE`, `IS NULL`, `IS NOT NULL` | `span.attributes.gen_ai.request.model = 'gpt-4'` |
| **Tags** | `tag.<key>` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE`, `IS NULL`, `IS NOT NULL` For MLflow traces stored in an experiment (not in Unity Catalog), only `=` and `!=` are supported. | `tag.environment = 'production'` |
| **Metadata** | `metadata.<key>` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE`, `IS NULL`, `IS NOT NULL` For MLflow traces stored in an experiment (not in Unity Catalog), only `=` and `!=` are supported. | `` metadata.`mlflow.trace.user` = 'user_123' `` |
| **Feedback** (UC only) | `feedback.<name>` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE` | `feedback.rating = 'excellent'` |
| **Expectations** (UC only) | `expectation.<name>` | `=`, `!=`, `LIKE`, `ILIKE`, `RLIKE` | `expectation.result = 'pass'` |

### Differences from OSS MLflow

The search query syntax on Databricks-managed MLflow closely tracks [OSS MLflow](https://mlflow.org/docs/latest/genai/tracing/search-traces/#search-query-syntax), with the following differences:

| Field | Databricks-managed MLflow | OSS MLflow | Notes |
| --- | --- | --- | --- |
| `trace.request`, `trace.response` | Supported (UC only) | Not supported | Use these fields to filter on serialized request and response content. |
| `trace.token_count` | Supported (UC only) | Not supported | Filter traces by total token count. |
| `span.attributes.<key>` | Supported (UC only) | Not supported | Filter traces by OpenTelemetry span attributes. |
| `trace.text` | Not supported | Supported (SQLAlchemy store only) | OSS exposes `trace.text` for full-text search across trace content. On Databricks, use `trace.request` and `trace.response` to filter on trace content instead. |
| `trace.prompt` | Not supported | Supported (mapped to linked prompts tag) | On Databricks, use the top-level `prompt` field. |
| `trace.request_id` | Not supported | Supported | On Databricks, use `trace.client_request_id` instead. |
| `issue.id` | Not supported | Supported | Filter traces linked to a specific issue ID. |

### Search for third-party OpenTelemetry spans

To search traces ingested from third-party OpenTelemetry tools such as Langfuse, use the `span.attributes.*` prefix instead. See [Search for traces by OTel span attributes](<../manual_tracing/_index.md>).
