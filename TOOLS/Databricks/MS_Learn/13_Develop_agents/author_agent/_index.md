---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent)

<!-- explainer:start -->
> **From Microsoft Learn** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can deploy an agent to Databricks Apps with the MLflow `AgentServer`, an earlier agent server that the app templates use. For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>), which serves your agent with [`DurableAgentServer`](<../agent_server/_index.md>) and deploys it to [Agent Runtime](<../agent_runtime.md>).

## Sections (read in order)

1. [How this approach compares to Agent Server and Agent Runtime](<01_How_this_approach_compares_to_Agen.md>)
2. [Step 1. Clone the agent app template](<02_Step_1_Clone_the_agent_app_templat.md>)
3. [Step 2. Understand the agent application](<03_Step_2_Understand_the_agent_applic.md>)
4. [Step 3. Add tools to your agent](<04_Step_3_Add_tools_to_your_agent.md>)
5. [Step 4. Govern LLM usage from your agents on Databricks Apps with Unity Gateway](<05_Step_4_Govern_LLM_usage_from_your.md>)
6. [Advanced authoring topics](<06_Advanced_authoring_topics.md>)
7. [Step 5. Run the agent app locally](<07_Step_5_Run_the_agent_app_locally.md>)
8. [Step 6. Configure authentication](<08_Step_6_Configure_authentication.md>)
9. [Step 8. Deploy the agent to Databricks Apps](<09_Step_8_Deploy_the_agent_to_Databri.md>)
