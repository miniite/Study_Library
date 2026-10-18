---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/03_The_mlflow_start_span_context_mana"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - The `mlflow.start_span()` context manager

[← The `@mlflow.trace` decorator](<02_The_mlflow_trace_decorator.md>) · [Node.js / TypeScript →](<04_Node_js_TypeScript.md>) · section 3/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [`mlflow.start_span()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.start_span) to trace any code block within a function. Like the decorator, it manages parent-child relationships and exception recording automatically. Unlike the decorator, you set the span's name, inputs, and outputs through the [`LiveSpan`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.LiveSpan) object it returns.

```python
import mlflow

with mlflow.start_span(name="my_span") as span:
    x, y = 1, 2
    span.set_inputs({"x": x, "y": y})
    z = x + y
    span.set_outputs(z)
```

### Span events

[`SpanEvent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.SpanEvent) objects record specific occurrences during a span's lifetime — with the current timestamp, a specific timestamp in nanoseconds, or from an exception:

```python
from mlflow.entities import SpanEvent, SpanType
import time

with mlflow.start_span(name="pipeline_step", span_type=SpanType.CHAIN) as span:
    span.add_event(SpanEvent(
        name="validation_completed",
        attributes={"records_validated": 1000, "errors_found": 3},
    ))
    span.add_event(SpanEvent(
        name="data_checkpoint",
        timestamp=int(time.time() * 1e9),
        attributes={"checkpoint_id": "ckpt_123"},
    ))
    try:
        raise ValueError("Invalid input format")
    except Exception as e:
        # SpanEvent.from_exception captures exception.message, exception.type, exception.stacktrace
        mlflow.get_current_active_span().add_event(SpanEvent.from_exception(e))
```

### Span status

[`SpanStatus`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.SpanStatus) marks whether a span succeeded or failed. The context manager overwrites the status on exit (`OK` on clean exit, `ERROR` on exception), so set it before the `with` block closes if you need custom status:

```python
from mlflow.entities import SpanStatus, SpanStatusCode, SpanType

with mlflow.start_span(name="my_span", span_type=SpanType.CHAIN) as span:
    span.set_status(SpanStatus(SpanStatusCode.OK))
    # String shortcuts also work: span.set_status("OK") or span.set_status("ERROR")
```

Query status from a completed span:

```python
trace = mlflow.get_trace(mlflow.get_last_active_trace_id())
for span in trace.data.spans:
    print(span.status.status_code)
```

### RETRIEVER spans

Use [`SpanType.RETRIEVER`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.SpanType) when your span retrieves documents from a data store. RETRIEVER spans must output a list of `Document` objects so the UI renders them correctly:

```python
from mlflow.entities import Document, SpanType

@mlflow.trace(span_type=SpanType.RETRIEVER)
def retrieve_documents(query: str):
    span = mlflow.get_current_active_span()
    documents = [
        Document(
            page_content="The content of the document...",
            metadata={"doc_uri": "path/to/document.md", "relevance_score": 0.95},
            id="doc_123",
        ),
        Document(
            page_content="Another relevant section...",
            metadata={"doc_uri": "path/to/other.md", "relevance_score": 0.87},
        ),
    ]
    span.set_outputs(documents)
    return [doc.to_dict() for doc in documents]

retrieve_documents(query="What is ML?")
```
