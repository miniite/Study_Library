---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/agent_legacy_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Legacy input and output agent schema (Model Serving)

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - The agent schemas ChatAgent, ChatModel, SplitChatMessageRequest, and StringResponse have been deprecated. If you use any of these legacy schemas, Databricks recommends migrating to the ResponsesAgent schema.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/agent-legacy-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<../agent_server/_index.md>) on [Agent Runtime](<../agent_runtime.md>). See [Deploy agents on Azure Databricks](<../deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

Note

Databricks recommends migrating to the `ResponsesAgent` schema to author agents. See [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>).

Agents must adhere to specific input and output schema requirements to be compatible with other features on Databricks. This page explains how to use the legacy agent authoring signatures and interfaces: `ChatAgent` interface, `ChatModel` interface, the `SplitChatMessageRequest` input schema, and the `StringResponse` output schema.

## Sections (read in order)

1. [Author a legacy ChatAgent agent](<01_Author_a_legacy_ChatAgent_agent.md>)
2. [Author a legacy ChatModel agent](<02_Author_a_legacy_ChatModel_agent.md>)
