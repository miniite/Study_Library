---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent_model_serving/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author an agent and deploy it on Model Serving - Requirements

[← overview](<_index.md>) · [Use `ResponsesAgent` to author agents →](<02_Use_ResponsesAgent_to_author_agent.md>) · section 1/6 of [Author an agent and deploy it on Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Author an agent in Python, using Custom Agents and popular agent authoring libraries like LangGraph, PyFunc, and OpenAI. Deploy the Agent to Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Databricks recommends installing the latest version of the MLflow Python client when developing agents.

To author and deploy agents using the approach on this page, install the following:

- `databricks-agents` 1.2.0 or above
- `mlflow` 3.1.3 or above
- Python 3.10 or above.
  - Use serverless compute or Databricks Runtime 13.3 LTS or above to meet this requirement.

```
%pip install -U -qqqq databricks-agents mlflow
```

Databricks also recommends installing [Databricks AI Bridge](https://github.com/databricks/databricks-ai-bridge) integration packages to author agents. These integration packages provide a shared layer of APIs that interact with Databricks AI features, such as Genie Agents and AI Search, across agent authoring frameworks and SDKs.

### OpenAI

```
%pip install -U -qqqq databricks-openai
```

### LangChain/LangGraph

```
%pip install -U -qqqq databricks-langchain
```

### DSPy

```
%pip install -U -qqqq databricks-dspy
```

### Pure Python agents

```
%pip install -U -qqqq databricks-ai-bridge
```
