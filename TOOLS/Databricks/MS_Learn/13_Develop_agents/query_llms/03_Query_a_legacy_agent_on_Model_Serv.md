---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_llms/03_Query_a_legacy_agent_on_Model_Serv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query agents deployed on Azure Databricks - Query a legacy agent on Model Serving

[← Query an agent that uses the legacy MLflow `AgentServer`](<02_Query_an_agent_that_uses_the_legac.md>) · [overview ↑](<_index.md>) · section 3/3 of [Query agents deployed on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Query agents on Databricks: DurableAgentServer agents through the invocation API, legacy AgentServer agents through the Responses API, and Model Serving agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms](https://learn.microsoft.com/en-us/azure/databricks/agents/query-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this section for legacy [agents deployed to Model Serving endpoints](<../deploy_agent/_index.md>). You can authenticate with a Databricks OAuth token or a personal access token. To move these agents to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

### Databricks OpenAI client

For agents that use the `ResponsesAgent` interface, call `responses.create` with the endpoint name as the model:

```python
from databricks_openai import DatabricksOpenAI

input_msgs = [{"role": "user", "content": "What does Databricks do?"}]
endpoint = "<agent-endpoint-name>"

client = DatabricksOpenAI()

# Non-streaming request. Calls predict.
response = client.responses.create(model=endpoint, input=input_msgs)
print(response)

# Streaming request. Calls predict_stream.
streaming_response = client.responses.create(model=endpoint, input=input_msgs, stream=True)
for chunk in streaming_response:
    print(chunk)
```

For agents that use the legacy [`ChatAgent` or `ChatModel` interfaces](<../agent_legacy_schema/_index.md>), use the chat completions client:

```python
from databricks.sdk import WorkspaceClient

messages = [{"role": "user", "content": "What does Databricks do?"}]
endpoint = "<agent-endpoint-name>"

client = WorkspaceClient().serving_endpoints.get_open_ai_client()
response = client.chat.completions.create(model=endpoint, messages=messages)
print(response)
```

With either client, pass `custom_inputs` or `databricks_options` through the `extra_body` parameter. For example, `extra_body={"databricks_options": {"return_trace": True}}` returns the trace with the response.

### REST API

For agents that use the `ResponsesAgent` interface, send a request to `/serving-endpoints/responses` with the endpoint name as the model:

```bash
curl --request POST \
  --url https://<workspace-url>/serving-endpoints/responses \
  --header 'Authorization: Bearer <token>' \
  --header 'content-type: application/json' \
  --data '{
    "model": "<agent-endpoint-name>",
    "input": [{ "role": "user", "content": "hi" }],
    "stream": true
  }'
```

For agents that use the `ChatAgent` or `ChatModel` interfaces, send a request to `/serving-endpoints/chat/completions` with a `messages` list instead of `input`. To pass `custom_inputs` or `databricks_options`, add them to the request body. You can also send requests to the endpoint's `/serving-endpoints/<agent-endpoint-name>/invocations` URL. See [Query individual models behind an endpoint](<../../15_Machine_learning/serve_multiple_models_to_serving_endpoint.md#query>).

### AI Playground

To chat with an agent on Model Serving without writing code, open [AI Playground](<../ai_playground.md>) and select the agent's serving endpoint. To pass `custom_inputs` to the agent from AI Playground, see [Provide `custom_inputs` in the AI Playground and review app](<../author_agent_model_serving/_index.md>).

### SQL with

Use `ai_query` to query an agent on Model Serving from SQL. See [`ai_query` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_query) for syntax and parameters.

```sql
SELECT ai_query(
  "<agent-endpoint-name>", question
) FROM (VALUES ('what is MLflow?'), ('how does MLflow work?')) AS t(question);
```

## Additional resources

- [Agent Server](<../agent_server/_index.md>)
- [Agent Runtime](<../agent_runtime.md>)
- [Set up production monitoring](<../production_monitoring/_index.md>)
- [Query foundation and embedding models](<../../12_Unity_Gateway/query_model_services.md>): Query foundation models and other models directly, instead of an agent.
