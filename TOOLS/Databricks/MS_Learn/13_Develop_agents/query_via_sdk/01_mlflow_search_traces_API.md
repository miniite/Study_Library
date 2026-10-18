---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk/01_mlflow_search_traces_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces - `mlflow.search_traces()` API

[← overview](<_index.md>) · [Search query syntax →](<02_Search_query_syntax.md>) · section 1/9 of [Programmatic access to traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

```python
def mlflow.search_traces(
    experiment_ids: list[str] | None = None,
    filter_string: str | None = None,
    max_results: int | None = None,
    order_by: list[str] | None = None,
    extract_fields: list[str] | None = None,
    run_id: str | None = None,
    return_type: Literal['pandas', 'list'] | None = None,
    model_id: str | None = None,
    sql_warehouse_id: str | None = None,
    include_spans: bool = True,
    locations: list[str] | None = None,
) -> pandas.DataFrame | list[Trace]
```

[`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_traces) lets you filter and select data along a few dimensions:

- Filter by a query string
- Filter by locations: experiment, run, model, or Unity Catalog schema
- Limit data: max results, include or exclude spans
- Adjust return value format: data format, data order

`search_traces()` returns either a pandas DataFrame or a list of [`Trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace) objects, which can then be analyzed further or reshaped into evaluation datasets. See the [schema details](https://mlflow.org/docs/latest/genai/tracing/search-traces/#return-format) of these return types.

See the [`mlflow.search_traces()` API docs](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_traces) for full details.

Note

Databricks-managed MLflow and OSS (open source software) MLflow share most search query syntax but have a few field-level differences. See [Differences from OSS MLflow](#differences-from-oss-mlflow) for details.

### `mlflow.search_traces()` parameters

| Category | `parameter: type` | Description | Example |
| --- | --- | --- | --- |
| **Filter by query string** | `filter_string: str` | See [Search query syntax](#search-query-syntax) for supported filters and comparators. | `trace.status = 'OK' AND tag.environment = 'production'` |
| **Filter by locations** | `locations: list[str]` | This argument can be list of experiment IDs or Unity Catalog `catalog.schema` locations for filtering. Use this to search traces stored in inference or Unity Catalog tables. | `['591498498138889', '782498488231546']` or `['my_catalog.my_schema']` |
|  | `run_id: str` | MLflow run ID | `35464a26b0144533b09d8acbb4681985` |
|  | `model_id: str` | MLflow model ID | `acc4c426-5dd7-4a3a-85de-da1b22ce05f1` |
| **Limit data** | `max_results: int` | Max number of traces (rows) to return | `100` |
|  | `include_spans: bool` | Include or exclude spans from the results. Spans include trace details and can make result sizes much larger. | `True` |
| **Return value format** | `order_by: list[str]` | See the [syntax and supported keys](https://mlflow.org/docs/latest/genai/tracing/search-traces/#ordering-results). | `["timestamp_ms DESC", "status ASC"]` |
|  | `return_type: Literal['pandas', 'list']` | This function can return either a pandas DataFrame or a list of [`Trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace) objects. See [schema details](https://mlflow.org/docs/latest/genai/tracing/search-traces/#return-format). | `'pandas'` |
| **Deprecated** | `experiment_ids: list[str]` | Use `locations` instead. |  |
|  | `extract_fields: list[str]` | Select fields in the returned DataFrame or trace objects instead. |  |
|  | `sql_warehouse_id: str` | Use the [`MLFLOW_TRACING_SQL_WAREHOUSE_ID` environment variable](#sql-warehouse-integration) instead. |  |
