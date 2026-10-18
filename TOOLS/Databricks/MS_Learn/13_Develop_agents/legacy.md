---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/legacy/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy agent offerings

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/legacy/)

<!-- explainer:start -->
> **From Microsoft Learn** - Legacy agent offerings on Databricks are no longer recommended for new agents. Find the recommended replacement for each legacy offering.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/legacy/](https://learn.microsoft.com/en-us/azure/databricks/agents/legacy/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Legacy agent offerings are earlier Azure Databricks agent products that are no longer best practice for building agents. They remain documented so that you can maintain and migrate existing agents. Don't use them for new agents. For how Azure Databricks defines support lifecycles, see [Databricks support lifecycles](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver).

For new agents written in code, Databricks recommends the [Agent Bricks CLI](<agent_bricks_cli/_index.md>), which serves your agent with [`DurableAgentServer`](<agent_server/_index.md>) and deploys it to [Agent Runtime](<agent_runtime.md>). See [Deploy agents on Azure Databricks](<deploy.md>). For new agents built without code, use [Genie Agents](<../11_Genie/genie_agents.md>).

## Legacy offerings and their replacements

| Legacy offering | Use instead |
| --- | --- |
| [Knowledge Assistant](<knowledge_assistant/_index.md>) | [Genie Agents](<../11_Genie/genie_agents.md>) for low-code agents over your documents and data. |
| [Supervisor Agent](<multi_agent_supervisor/_index.md>) | [Genie Agents](<../11_Genie/genie_agents.md>) for low-code agents. To coordinate multiple agents in code, use the [Agent Bricks CLI](<agent_bricks_cli/_index.md>). |
| [Supervisor API](<supervisor_api/_index.md>) (deprecated) | Write your own agent loop and deploy it with the [Agent Bricks CLI](<agent_bricks_cli/_index.md>). See [Deploy agents on Azure Databricks](<deploy.md>). |
| [Build a custom multi-agent system](<multi_agent_apps.md>) | The [Agent Bricks CLI](<agent_bricks_cli/_index.md>). To give your agent Genie Agents as tools, run `agentbricks tools add genie-agent`. |
| [Run agents on Databricks Apps using the legacy agent server](<author_agent/_index.md>) | The [Agent Bricks CLI](<agent_bricks_cli/_index.md>), with [`DurableAgentServer`](<agent_server/_index.md>) on [Agent Runtime](<agent_runtime.md>). |
| [Create a chat agent front-end](<chat_app.md>) | Projects that you create with the [Agent Bricks CLI](<agent_bricks_cli/_index.md>) include a chat UI. |
| [Custom Agent on Model Serving](<author_agent_model_serving/_index.md>) | The [Agent Bricks CLI](<agent_bricks_cli/_index.md>). To move an existing agent, see [Migrate an agent from Model Serving to Databricks Apps](<migrate_agent_to_apps/_index.md>). |
| [Create a custom LLM agent](<custom_llm/_index.md>) | [AI Functions](<ai_functions/_index.md>), such as `ai_query`. |
| [Managed memory stores (legacy)](<managed_memory_stores/_index.md>) | [Agent memory](<managed_memory/_index.md>). |
| [AI Playground](<ai_playground.md>) | To query models, see [Query foundation and embedding models](<../12_Unity_Gateway/query_model_services.md>). To build and test agents, use the [Agent Bricks CLI](<agent_bricks_cli/_index.md>) and run your agent locally with `agentbricks dev`. To query a deployed agent, see [Query agents deployed on Azure Databricks](<query_llms/_index.md>). |

The [Self-managed agent memory (Lakebase)](<self_managed_memory.md>) page is also legacy. Use [agent memory](<managed_memory/_index.md>) and [agent sessions](<managed_sessions/_index.md>) instead.
