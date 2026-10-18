---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_authentication_model_serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authentication for agents (Model Serving)

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about authentication methods for agents accessing Databricks and external resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-authentication-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<../agent_server/_index.md>) on [Agent Runtime](<../agent_runtime.md>). See [Deploy agents on Azure Databricks](<../deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

Agents often need to authenticate to other resources to complete tasks. For example, a deployed agent might need to access an AI Search index to query unstructured data or the Prompt Registry to load dynamic prompts.

This page covers the authentication methods available when developing and deploying agents using Custom Agents.

## Sections (read in order)

1. [Authentication methods](<01_Authentication_methods.md>)
2. [Authenticate to legacy workspace MCP endpoints](<02_Authenticate_to_legacy_workspace_M.md>)
3. [Automatic authentication passthrough](<03_Automatic_authentication_passthrou.md>)
4. [On-behalf-of-user authentication](<04_On_behalf_of_user_authentication.md>)
5. [Manual authentication](<05_Manual_authentication.md>)
