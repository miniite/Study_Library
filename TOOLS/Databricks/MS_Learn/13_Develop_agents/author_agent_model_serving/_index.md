---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent_model_serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author an agent and deploy it on Model Serving

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving)

<!-- explainer:start -->
> **From Microsoft Learn** - Author an agent in Python, using Custom Agents and popular agent authoring libraries like LangGraph, PyFunc, and OpenAI. Deploy the Agent to Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<../agent_server/_index.md>) on [Agent Runtime](<../agent_runtime.md>). See [Deploy agents on Azure Databricks](<../deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

This page shows how to author an agent in Python using Custom Agents and popular agent authoring libraries like LangGraph and OpenAI.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Use `ResponsesAgent` to author agents](<02_Use_ResponsesAgent_to_author_agent.md>)
3. [What if I already have an agent?](<03_What_if_I_already_have_an_agent.md>)
4. [Streaming responses](<04_Streaming_responses.md>)
5. [Advanced features](<05_Advanced_features.md>)
6. [Deployment considerations](<06_Deployment_considerations.md>)
