---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk/09_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces - Best practices

[← Work with spans](<08_Work_with_spans.md>) · [overview ↑](<_index.md>) · section 9/9 of [Programmatic access to traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Keyword arguments

Always use keyword (named) arguments with `mlflow.search_traces()`. It allows positional arguments, but the function arguments are evolving.

Good practice: `mlflow.search_traces(filter_string="trace.status = 'OK'")`

Bad practice: `mlflow.search_traces([], "trace.status = 'OK'")`

### `filter_string` gotchas

When searching using the `filter_string` argument to `mlflow.search_traces()`, remember to:

- Use prefixes: `trace.`, `tag.`, or `metadata.`
- Use backticks if tag or attribute names have dots: `` tag.`mlflow.traceName` ``
- Use single quotes only: `'value'` not `"value"`
- Use Unix timestamp (milliseconds) for time: `1749006880539` not dates
- Use AND only: No OR support

See [Search query syntax](#search-query-syntax) for the full list of supported fields and operators.

### SQL warehouse integration

A [Databricks SQL warehouse](<../../18_Compute/sql_warehouse.md>) is **required** to read traces stored in Unity Catalog experiments. Set `MLFLOW_TRACING_SQL_WAREHOUSE_ID` before calling [`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_traces) or [`mlflow.get_trace()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_trace) on a Unity Catalog-backed experiment. Without this env var set, the read fails with `SQL warehouse ID is required for accessing traces in UC tables.` See [Store traces in Unity Catalog](<../trace_unity_catalog/01_Requirements.md#requirements>) for setup.

For large non-Unity Catalog datasets such as inference tables, a SQL warehouse is optional and improves query performance.

```python
import os

os.environ['MLFLOW_TRACING_SQL_WAREHOUSE_ID'] = 'fa92bea7022e81fb'

# Required for UC-backed experiments. Improves performance for large non-UC datasets.
traces = mlflow.search_traces(
    filter_string="trace.status = 'OK'",
    locations=['my_catalog.my_schema'],
)
```

### Pagination

`mlflow.search_traces()` returns results in memory, which works well for smaller result sets. To handle large result sets, use [`MlflowClient.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.search_traces) since it supports pagination.

## Additional resources

- [Detect and monitor issues across MLflow traces](<../analyze_traces.md>) - Let MLflow detect issues across your traces.
- [Trace data model reference](<../manual_tracing/08_Trace_data_model_reference.md#trace-data-model-reference>) - The full trace object model: spans, span types, and lifecycle.
- [Enrich traces: tags, context, and feedback](<../enrich_traces/_index.md>) - Enrich traces with tags, metadata, and context for richer search.
- [Build evaluation datasets](<../build_eval_dataset/_index.md>) - Convert queried traces into test datasets.

**Next step:** [Collect feedback and build datasets](<../human_feedback.md>)
