---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_llms/02_Query_an_agent_that_uses_the_legac"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query agents deployed on Azure Databricks - Query an agent that uses the legacy MLflow `AgentServer`

[← Query an agent that uses `DurableAgentServer`](<01_Query_an_agent_that_uses_DurableAg.md>) · [Query a legacy agent on Model Serving →](<03_Query_a_legacy_agent_on_Model_Serv.md>) · section 2/3 of [Query agents deployed on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Query agents on Databricks: DurableAgentServer agents through the invocation API, legacy AgentServer agents through the Responses API, and Model Serving agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms](https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this section for agents that you [deploy on Databricks Apps with the legacy agent server](<../author_agent/_index.md>): the MLflow `AgentServer` or `LongRunningAgentServer`, with the `ResponsesAgent` interface. These agents serve the OpenAI Responses API at `/responses`.

`LongRunningAgentServer` serves the same API, so the following examples also apply to it. It also supports background runs: set `background` to `true` in the request, and then retrieve the response with `GET /responses/<response-id>?stream=true&starting_after=<sequence-number>`, which streams the events after that sequence number.

### Databricks OpenAI client

Databricks recommends the [Databricks OpenAI client](https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_openai.html#databricks_openai.DatabricksOpenAI) for these agents. Include the `apps/` prefix in the model name.

```python
from databricks.sdk import WorkspaceClient
from databricks_openai import DatabricksOpenAI

input_msgs = [{"role": "user", "content": "What does Databricks do?"}]
app_name = "<agent-app-name>"

# The WorkspaceClient must use OAuth authentication.
w = WorkspaceClient()
client = DatabricksOpenAI(workspace_client=w)

# Non-streaming request
response = client.responses.create(model=f"apps/{app_name}", input=input_msgs)
print(response)

# Streaming request
streaming_response = client.responses.create(
    model=f"apps/{app_name}", input=input_msgs, stream=True
)
for chunk in streaming_response:
    print(chunk)
```

To pass `custom_inputs`, use the `extra_body` parameter:

```python
response = client.responses.create(
    model=f"apps/{app_name}",
    input=input_msgs,
    extra_body={"custom_inputs": {"id": 5}},
)
```

To get the trace ID for a request, include the `x-mlflow-return-trace-id` header. Then use MLflow [`get_trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.get_trace) to retrieve the full trace.

```python
response = client.responses.create(
    model=f"apps/{app_name}",
    input=input_msgs,
    extra_headers={"x-mlflow-return-trace-id": "true"},
)
trace_id = response.metadata["trace_id"]
trace = client.get_trace(trace_id)
```

### REST API

Send requests to the `/responses` path of the app URL. The request body follows the OpenAI Responses API, so you can use any HTTP client or tool that supports it.

```bash
curl --request POST \
  --url <app-url>/responses \
  --header 'Authorization: Bearer <OAuth token>' \
  --header 'content-type: application/json' \
  --data '{
    "input": [{ "role": "user", "content": "hi" }],
    "stream": true
  }'
```

To pass `custom_inputs`, add them to the request body:

```bash
curl --request POST \
  --url <app-url>/responses \
  --header 'Authorization: Bearer <OAuth token>' \
  --header 'content-type: application/json' \
  --data '{
    "input": [{ "role": "user", "content": "hi" }],
    "custom_inputs": { "id": 5 }
  }'
```

To get the trace ID, include the `x-mlflow-return-trace-id: true` header. The response body includes the trace ID in a `metadata.trace_id` field. For streaming requests, the trace ID arrives as a separate SSE event (`data: {"trace_id": "tr-..."}`) near the end of the stream.
