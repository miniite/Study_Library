---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/enrich_traces/01_Requirements_Tags_and_metadata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enrich traces: tags, context, and feedback - Requirements + Tags and metadata

[← overview](<_index.md>) · [Add context to traces →](<02_Add_context_to_traces.md>) · section 1/4 of [Enrich traces: tags, context, and feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Attach tags, metadata, and context to MLflow traces, and collect end-user feedback as assessments — enriching traces for search, debugging, and quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Choose the appropriate package for your environment:

### Production

```bash
pip install --upgrade mlflow-tracing
```

The `mlflow-tracing` package has minimal dependencies and is optimized for production use.

### Development

```bash
pip install --upgrade "mlflow[databricks]>=3.1.0" openai "databricks-connect>=16.1"
```

Create an MLflow experiment by following [Set up your environment](<../agent_observability_and_quality.md>).

---

**Tags** are mutable key-value pairs you can set, update, or delete at any time — including after
the trace is logged. Use tags for dynamic information: review status, data quality labels, or
user feedback signals.

**Metadata** is immutable once the trace is logged. Use metadata for stable facts captured
at execution time: model version, environment, or configuration.

| API | When to use |
| --- | --- |
| [`mlflow.update_current_trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.update_current_trace) | Set tags or metadata on an **active** trace during execution |
| [`mlflow.set_trace_tag`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_trace_tag) | Set or update a tag on a **finished** trace |
| [`mlflow.delete_trace_tag`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.delete_trace_tag) | Remove a tag from a **finished** trace |
| MLflow UI | Set or update tags on a finished trace interactively |

### Set tags and metadata during execution

Call `mlflow.update_current_trace` inside a traced function to attach tags or metadata while
the trace is active:

```python
import mlflow

@mlflow.trace
def my_func(x):
    mlflow.update_current_trace(
        metadata={"model_version": "v1.2.3", "environment": "production"},
        tags={"fruit": "apple"}
    )
    return x + 1

my_func(10)
```

Note

`update_current_trace` adds a new key or overwrites an existing key for **tags**. For
**metadata**, attempting to update an existing key is silently ignored — metadata is
immutable once set.

### Set tags on a finished trace

To update or remove tags after a trace has been logged:

```python
import mlflow

@mlflow.trace
def process_data(data):
    return data.upper()

result = process_data("hello world")

trace_id = mlflow.get_last_active_trace_id()

mlflow.set_trace_tag(trace_id=trace_id, key="review_status", value="approved")
mlflow.set_trace_tag(trace_id=trace_id, key="data_quality", value="high")
mlflow.delete_trace_tag(trace_id=trace_id, key="data_quality")
```

### Set tags in the UI

Navigate to the trace, then click the pencil icon next to any tag to edit or delete it.



---
