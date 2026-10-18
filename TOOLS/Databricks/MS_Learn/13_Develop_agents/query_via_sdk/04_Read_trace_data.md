---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk/04_Read_trace_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces - Read trace data

[← Query trace tables with SQL](<03_Query_trace_tables_with_SQL.md>) · [Basic metadata properties →](<05_Basic_metadata_properties.md>) · section 4/9 of [Programmatic access to traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An MLflow [`Trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace) has two components:

- [`TraceInfo`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceInfo), metadata about the trace:

  - [ID and status](#basic-metadata)
  - [Preview data](#preview-data)
  - [Timing](#timing)
  - [Tags](#tags)
  - [Token usage](#token-usage)
  - [Assessments](#assessments)
- [`TraceData`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceData), the execution data:

  - [Spans](#spans)
  - [Full request and response data](#request-response)

For the full trace object model and schema, see [Trace data model reference](<../manual_tracing/08_Trace_data_model_reference.md#trace-data-model-reference>).
