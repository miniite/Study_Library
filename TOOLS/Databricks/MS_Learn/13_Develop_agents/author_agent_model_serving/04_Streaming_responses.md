---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent_model_serving/04_Streaming_responses"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author an agent and deploy it on Model Serving - Streaming responses

[← What if I already have an agent?](<03_What_if_I_already_have_an_agent.md>) · [Advanced features →](<05_Advanced_features.md>) · section 4/6 of [Author an agent and deploy it on Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Author an agent in Python, using Custom Agents and popular agent authoring libraries like LangGraph, PyFunc, and OpenAI. Deploy the Agent to Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Streaming allows agents to send responses in real-time chunks instead of waiting for the complete response. To implement streaming with [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent), emit a series of delta events followed by a final completion event:

1. **Emit delta events**: Send multiple [`output_text.delta`](https://platform.openai.com/docs/api-reference/responses_streaming/response/output_text/delta) events with the same `item_id` to stream text chunks in real-time.
2. **Finish with done event**: Send a final [`response.output_item.done`](https://platform.openai.com/docs/api-reference/responses_streaming/response/output_item/done) event with the same `item_id` as the delta events containing the complete final output text.

Each delta event streams a chunk of text to the client. The final done event contains the complete response text and signals Databricks to do the following:

- Trace your agent's output with MLflow tracing
- Aggregate streamed responses in AI Gateway inference tables
- Show the complete output in the AI Playground UI

### Streaming error propagation

Azure Databricks propagates any errors encountered while streaming with the last token under `databricks_output.error`. It is up to the calling client to properly handle and surface this error.

```bash
{
  "delta": …,
  "databricks_output": {
    "trace": {...},
    "error": {
      "error_code": BAD_REQUEST,
      "message": "TimeoutException: Tool XYZ failed to execute."
    }
  }
}
```
