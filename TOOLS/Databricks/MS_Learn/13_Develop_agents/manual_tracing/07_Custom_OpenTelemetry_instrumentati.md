---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/07_Custom_OpenTelemetry_instrumentati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - Custom OpenTelemetry instrumentation

[← Advanced: low-level client API](<06_Advanced_low_level_client_API.md>) · [Trace data model reference →](<08_Trace_data_model_reference.md>) · section 7/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Custom OTel instrumentation sending traces to Azure Databricks uses the **OTel tracing preview**. Make sure this preview is enabled in your workspace before proceeding.

If your agent uses the OTel SDK directly rather than a pre-built integration, set the span attributes described in this section so MLflow renders span types, inputs, outputs, and token counts correctly. Pre-built integrations set these attributes automatically.

Note

The OTel attribute mappings for Azure Databricks managed MLflow differ from those for OSS MLflow. For the OSS attribute mapping, see the [MLflow documentation](https://mlflow.org/docs/latest/genai/tracing/opentelemetry/attribute-mapping/).

### Requirements

This section requires a Unity Catalog-backed experiment with an OTel trace location and the OTel tracing preview enabled in your workspace. See  [Requirements](<../trace_unity_catalog/01_Requirements.md#requirements>).

### Set span type

Set `gen_ai.operation.name` to identify the operation type. MLflow reads this attribute and displays the corresponding [MLflow span type](https://mlflow.org/docs/latest/genai/concepts/span/#span-types) in the trace UI. The value follows the [OpenTelemetry GenAI Semantic Convention](https://opentelemetry.io/docs/specs/semconv/gen-ai/).

| OTel `gen_ai.operation.name` value | MLflow span type |
| --- | --- |
| `chat` | `CHAT_MODEL` |
| `text_completion` | `LLM` |
| `generate_content` | `LLM` |
| `response` | `LLM` |
| `embeddings` | `EMBEDDING` |
| `execute_tool` | `TOOL` |
| `create_agent` | `AGENT` |
| `invoke_agent` | `AGENT` |

```python
span.set_attribute("gen_ai.operation.name", "chat")
```

### Set inputs and outputs

Set `gen_ai.input.messages` and `gen_ai.output.messages` on each span that should display inputs and outputs. Setting them on the **root span** also populates the trace-level request and response previews.

| OTel attribute | MLflow attribute |
| --- | --- |
| `gen_ai.input.messages` | `mlflow.spanInputs` |
| `gen_ai.output.messages` | `mlflow.spanOutputs` |

Values can be plain strings or JSON-serialized strings. JSON arrays of message objects with `role` and `content` fields enable richer rendering in the MLflow UI (labeled "User" and "Assistant" bubbles):

```python
import json

# Plain string — displays as-is in the UI
span.set_attribute("gen_ai.input.messages", "What is the weather today?")

# JSON message array — renders with role labels in the UI
span.set_attribute("gen_ai.input.messages", json.dumps([
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is the weather today?"}
]))
span.set_attribute("gen_ai.output.messages", json.dumps([
    {"role": "assistant", "content": "It is sunny and 72°F in San Francisco."}
]))
```

### Set token usage

Set `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` on the **root span** to display token counts in the UI trace summary. MLflow reads these values from the root span because it aggregates counts at the trace level.

| OTel `gen_ai.usage.*` attribute | MLflow token field |
| --- | --- |
| `gen_ai.usage.input_tokens` | Input token count |
| `gen_ai.usage.output_tokens` | Output token count |
| *(not set — calculated automatically)* | Total token count |

```python
root.set_attribute("gen_ai.usage.input_tokens", 150)
root.set_attribute("gen_ai.usage.output_tokens", 42)
```

### Set session and user

Set [`session.id`](https://opentelemetry.io/docs/specs/semconv/registry/attributes/session/) and [`user.id`](https://opentelemetry.io/docs/specs/semconv/registry/attributes/user/) to associate traces with a specific session or user. MLflow reads these from the root span and displays them as trace-level metadata. Setting `session.id` enables the session tab in the MLflow UI.

| OTel attribute | MLflow metadata field |
| --- | --- |
| `session.id` | Session or conversation identifier |
| `user.id` | Agent end-user identifier |

```python
span.set_attribute("session.id", "conversation-123")
span.set_attribute("user.id", "user-456")
```

### Full example: a Python agent with an LLM child span

The following example puts all four attribute categories together in a simple agent with an LLM child span. It assumes you have already configured the OTLP exporter to send traces to Azure Databricks.

```python
import json
from opentelemetry import trace

tracer = trace.get_tracer("my-agent")

def run_agent(query: str) -> str:
    with tracer.start_as_current_span("agent-run") as root:
        # Child LLM span — set gen_ai attributes for this individual call
        with tracer.start_as_current_span("chat") as llm:
            llm.set_attribute("gen_ai.operation.name", "chat")
            messages = [
                {"role": "system", "content": "You are a helpful assistant."},
                {"role": "user", "content": query}
            ]
            response = call_llm(messages)
            llm.set_attribute("gen_ai.input.messages", json.dumps(messages))
            llm.set_attribute("gen_ai.output.messages", json.dumps([
                {"role": "assistant", "content": response}
            ]))
            llm.set_attribute("gen_ai.usage.input_tokens", 150)
            llm.set_attribute("gen_ai.usage.output_tokens", 42)

        # Root span — MLflow reads inputs, outputs, token usage, and session ID
        # from the root span to populate the trace summary in the UI.
        root.set_attribute("gen_ai.operation.name", "chat")
        root.set_attribute("session.id", "conversation-123")
        root.set_attribute("user.id", "user-456")
        root.set_attribute("gen_ai.input.messages", json.dumps([
            {"role": "user", "content": query}
        ]))
        root.set_attribute("gen_ai.output.messages", json.dumps([
            {"role": "assistant", "content": response}
        ]))
        root.set_attribute("gen_ai.usage.input_tokens", 150)
        root.set_attribute("gen_ai.usage.output_tokens", 42)
        return response
```

### Verify in the MLflow UI

After you call `run_agent()`, open the **Traces** tab in your MLflow experiment. A correctly instrumented trace shows:

- **Span types**: Each span displays its type label (for example, `chat`) instead of `UNKNOWN`.
- **Request and response**: The root span shows the input and output messages.
- **Token usage**: The trace summary displays input, output, and total token counts.
- **Session and user**: The trace appears in the session tab under the specified session identifier, and the user ID appears in the trace metadata.

![OTel GenAI trace in MLflow](<../../_media/otel_mlflow_ui_fd2adb_a2bc30.png>)

### Search for traces by OTel span attributes

After traces are ingested into Unity Catalog — whether from Langfuse or from a custom OTel-instrumented agent — use the `span.attributes.*` prefix in `mlflow.search_traces()` to filter by the OTel attribute values you set. The attribute name after the prefix is the same name passed to `span.set_attribute()`.

```python
import mlflow

# experiment_id is visible in the MLflow UI URL and experiment details panel
mlflow.set_experiment(experiment_id="<experiment-id>")

# Find traces from a specific session (set using session.id)
traces = mlflow.search_traces(
    filter_string="span.attributes.session.id = 'conversation-123'"
)

# Find traces from a specific user (set using user.id)
traces = mlflow.search_traces(
    filter_string="span.attributes.user.id = 'user-456'"
)

# Find traces from a specific model (set using gen_ai.request.model)
traces = mlflow.search_traces(
    filter_string="span.attributes.gen_ai.request.model LIKE '%gpt%'"
)

# Find traces by operation type (set using gen_ai.operation.name)
traces = mlflow.search_traces(
    filter_string="span.attributes.gen_ai.operation.name = 'chat'"
)

# Find high-token traces (set using gen_ai.usage.input_tokens)
traces = mlflow.search_traces(
    filter_string="span.attributes.gen_ai.usage.input_tokens > 1000"
)
```

For the full `filter_string` syntax including supported operators and comparators, see [Programmatic access to traces](<../query_via_sdk/_index.md>).

### Limitations

Custom OTel span attributes are not surfaced as MLflow trace tags. Attributes set with `span.set_attribute()` outside the recognized OTel-to-MLflow mappings do not appear in:

- The **Tags** column or the unified trace view in the MLflow UI.
- The `_traces_unified` Unity Catalog table.
- The `tags` field returned by [`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.search_traces).

These attributes are preserved on the underlying span. They remain visible in the **Attributes** tab of the trace UI and are queryable through the `<prefix>_otel_spans.attributes` field of the OTel spans table.

To attach searchable tags that appear in the unified trace view, use the MLflow tag APIs. See [Enrich traces: tags, context, and feedback](<../enrich_traces/_index.md>).
