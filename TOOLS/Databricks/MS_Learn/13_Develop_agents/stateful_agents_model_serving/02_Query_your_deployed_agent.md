---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/stateful_agents_model_serving/02_Query_your_deployed_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/stateful-agents-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory (Model Serving) - Query your deployed agent

[← Requirements](<01_Requirements.md>) · [Short-term memory time travel →](<03_Short_term_memory_time_travel.md>) · section 2/3 of [Agent memory (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to build agents with memory capabilities using Custom Agents with Lakebase as the durable memory store for both short-term and long-term memory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/stateful-agents-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/stateful-agents-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you deploy your agent to a Model Serving endpoint, see [Query a legacy agent on Model Serving](<../query_llms/_index.md>) for query instructions.

To pass in a thread id, use the `extra_body` param. The following example shows you how to pass in a thread ID to a `ResponsesAgent` endpoint:

```python
   response1 = client.responses.create(
    model=endpoint,
    input=[{"role": "user", "content": "What are stateful agents?"}],
    extra_body={
        "custom_inputs": {"thread_id": thread_id}
    }
)
```

If you are using a client that automatically passes [ChatContext](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.types.html#mlflow.types.agent.ChatContext) like the Playground or Review app, the conversation id and user id will automatically be passed in for short-term/long-term memory use cases.
