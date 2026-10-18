---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api/05_Step_5_Enable_tracing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated) - Step 5: Enable tracing

[← Step 4 (Optional): Add a client-side function tool](<04_Step_4_Optional_Add_a_client_side.md>) · [Background mode →](<06_Background_mode.md>) · section 5/8 of [Supervisor API (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pass a `trace_destination` in the request body to send traces from the agent loop to Unity Catalog tables. Each request generates a trace capturing the full sequence of model calls and tool executions. If you don't set `trace_destination`, no traces are written. For setup details, see [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>).

Using the `databricks-openai` Python client, pass it via `extra_body`:

```python
response = client.responses.create(
  model="databricks-claude-sonnet-4-5",
  input=[{"type": "message", "role": "user", "content": "Tell me about Databricks"}],
  tools=[...],
  extra_body={
    "trace_destination": {
      "catalog_name": "<catalog>",
      "schema_name": "<schema>",
      "table_prefix": "<table-prefix>"
    }
  }
)
```

To also return the trace directly in the API response, pass `"databricks_options": {"return_trace": True}` in `extra_body`.

You can also use [MLflow distributed tracing](https://mlflow.org/docs/latest/genai/tracing/app-instrumentation/distributed-tracing/) to combine traces from your application code and the Supervisor API agent loop into a single end-to-end trace. Propagate trace context headers using the `extra_headers` field:

```python
import mlflow
from mlflow.tracing import get_tracing_context_headers_for_http_request

with mlflow.start_span("client-root") as root_span:
  root_span.set_inputs({"input": "Tell me about Databricks"})

  trace_headers = get_tracing_context_headers_for_http_request()

  response = client.responses.create(
    model="databricks-claude-sonnet-4-5",
    input=[{"type": "message", "role": "user", "content": "Tell me about Databricks"}],
    tools=[...],
    extra_body={
      "trace_destination": {
        "catalog_name": "<catalog>",
        "schema_name": "<schema>",
        "table_prefix": "<table-prefix>"
      }
    },
    extra_headers=trace_headers,
  )
```
