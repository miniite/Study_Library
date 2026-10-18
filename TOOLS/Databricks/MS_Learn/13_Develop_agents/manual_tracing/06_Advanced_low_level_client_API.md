---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/06_Advanced_low_level_client_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - Advanced: low-level client API

[← Combine automatic and manual tracing](<05_Combine_automatic_and_manual_traci.md>) · [Custom OpenTelemetry instrumentation →](<07_Custom_OpenTelemetry_instrumentati.md>) · section 6/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [`MlflowClient`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient) API gives you direct control over every aspect of the trace lifecycle. Most agents don't need it — use the decorator or context manager instead. Reach for the client API when you need custom trace ID schemes or integration with an existing observability system.

Important

Client APIs don't interoperate with the decorator or `mlflow.start_span()`. Use one style consistently within a given trace.

### Lifecycle

Every `start_trace` or `start_span` call must have a matching `end_trace` or `end_span`. Unclosed spans produce incomplete traces.

![The trace and span lifecycle: start_trace, start_span, end_span, end_trace.](<../../_media/trace_span_lifecycle_0ef0b4_1e6372.svg>)

| Identifier | Description | Use |
| --- | --- | --- |
| `request_id` | Unique trace identifier | Links all spans in the trace |
| `span_id` | Unique span identifier | Identifies which span to end |
| `parent_id` | Parent span's `span_id` | Creates the parent-child hierarchy |

### Basic usage

```python
from mlflow import MlflowClient

client = MlflowClient()

root_span = client.start_trace(
    name="my_agent_flow",
    inputs={"user_id": "123", "action": "generate_report"},
    attributes={"environment": "production", "version": "1.0.0"},
)
request_id = root_span.request_id

data_span = client.start_span(
    name="fetch_user_data",
    request_id=request_id,
    parent_id=root_span.span_id,
    inputs={"user_id": "123"},
    attributes={"database": "users_db"},
)

client.end_span(
    request_id=data_span.request_id,
    span_id=data_span.span_id,
    outputs={"record_count": 42},
    status="OK",
)

client.end_trace(
    request_id=request_id,
    outputs={"report_url": "https://example.com/report/123"},
    status="OK",
)
```

### Error handling

Always close spans even when exceptions occur. A reusable context manager makes this safe and concise:

```python
from contextlib import contextmanager

@contextmanager
def traced_span(client, name, request_id, parent_id=None, **kwargs):
    span = client.start_span(name=name, request_id=request_id, parent_id=parent_id, **kwargs)
    try:
        yield span
    except Exception as e:
        client.end_span(request_id=span.request_id, span_id=span.span_id,
                        status="ERROR", attributes={"error": str(e)})
        raise
    else:
        client.end_span(request_id=span.request_id, span_id=span.span_id, status="OK")

# Usage
with traced_span(client, "my_operation", request_id, parent_id) as span:
    result = perform_operation()
```

### Common pitfalls

1. **Forgetting to end spans** — always use try/finally or the context manager pattern above.
2. **Incorrect parent IDs** — verify you're passing the right `span_id` as `parent_id`.
3. **Hardcoded trace IDs** — always generate unique IDs.
4. **Thread safety** — client APIs are not thread-safe by default; manage concurrency explicitly.
5. **Using `mlflow.log_metric()`** — this writes to an MLflow Run, not to the current span. Use `span.set_attribute()` or `span.set_attributes()` instead.
