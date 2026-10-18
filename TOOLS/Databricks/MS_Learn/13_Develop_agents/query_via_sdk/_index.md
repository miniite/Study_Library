---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk)

<!-- explainer:start -->
> **From Microsoft Learn** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Search, read, and analyze traces programmatically. Use [`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_traces) to query traces stored in Unity Catalog tables, the MLflow tracking server, or inference tables — and, for traces in Unity Catalog, query the Delta tables directly with SQL. Once you have a trace, read its object model — metadata, spans, assessments, and token usage — to inspect what happened. You can select subsets of traces to analyze or to create evaluation datasets.

## Sections (read in order)

1. [`mlflow.search_traces()` API](<01_mlflow_search_traces_API.md>)
2. [Search query syntax](<02_Search_query_syntax.md>)
3. [Query trace tables with SQL](<03_Query_trace_tables_with_SQL.md>)
4. [Read trace data](<04_Read_trace_data.md>)
5. [Basic metadata properties](<05_Basic_metadata_properties.md>)
6. [Token usage information](<06_Token_usage_information.md>)
7. [Assessments](<07_Assessments.md>)
8. [Work with spans](<08_Work_with_spans.md>)
9. [Best practices](<09_Best_practices.md>)
