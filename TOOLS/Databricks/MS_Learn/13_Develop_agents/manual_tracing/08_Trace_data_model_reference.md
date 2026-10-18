---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/08_Trace_data_model_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - Trace data model reference

[← Custom OpenTelemetry instrumentation](<07_Custom_OpenTelemetry_instrumentati.md>) · [Additional resources →](<09_Additional_resources.md>) · section 8/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The span attributes, span types, and lifecycle concepts below apply to any span you create, whether through a decorator, a context manager, or the low-level client.

### Span attributes

Attributes are key-value pairs that provide insight into an operation's configuration and execution context.

You can add platform-specific attributes to enrich observability. For example, you can add the [Unity Catalog objects](<../../27_Unity_Catalog/unity_catalog.md>) the span touched, the [model serving endpoint](<../../15_Machine_learning/model_serving/_index.md>), or the [compute resource](<../../18_Compute/compute.md>).

For example, set attributes on a span that wraps an LLM call:

```python
span.set_attributes({
    "ai.model.name": "claude-3-5-sonnet-20241022",
    "ai.model.version": "2024-10-22",
    "ai.model.provider": "anthropic",
    "ai.model.temperature": 0.7,
    "ai.model.max_tokens": 1000,
})
```

### Span types

MLflow provides predefined [`SpanType`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.SpanType) values for common operations. For specialized cases, pass a custom string value as the span type.

| Type | Description |
| --- | --- |
| `CHAT_MODEL` | Query to a chat model (specialized LLM interaction) |
| `CHAIN` | Chain of operations |
| `AGENT` | Autonomous agent operation |
| `TOOL` | Tool execution (typically by agents), such as search queries |
| `EMBEDDING` | Text embedding operation |
| `RETRIEVER` | Context retrieval operation such as vector database queries |
| `PARSER` | Parsing operation transforming text to structured format |
| `RERANKER` | Re-ranking operation ordering contexts by relevance |
| `MEMORY` | Memory operation persisting context in long-term storage |
| `UNKNOWN` | Default type used when no other type is specified |

You assign a span type when you create the span. See [Customize spans](#decorator) for how to set `span_type` on the decorator, or [the context manager](#context-manager) for a span block.

### Active vs. finished traces and spans

An **active** trace is one that MLflow is currently writing, for example, while a [function decorated with `@mlflow.trace`](#decorator) is running. After the decorated function exits, the trace is **finished**, but you can still annotate it with new data.

Spans follow the same lifecycle. An active span, represented by [`LiveSpan`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.LiveSpan), is produced by a decorated function or a [span context manager](#context-manager). After the function exits or the context manager closes, the span is finished and becomes an immutable [`Span`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Span).

To work with active or recent traces and spans, use these methods:

- [`mlflow.get_active_trace_id()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_active_trace_id): Returns the ID of the currently active trace.
- [`mlflow.get_last_active_trace_id()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_last_active_trace_id): Returns the ID of the most recent finished trace.
- [`mlflow.get_current_active_span()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_current_active_span): Returns the active span so you can modify it.
