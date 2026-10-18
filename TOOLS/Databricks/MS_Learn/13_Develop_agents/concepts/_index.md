---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Agent Bricks?

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/)

<!-- explainer:start -->
> **From Microsoft Learn** - Agent Bricks is the Databricks agent developer platform. Learn the components of an agent and how Agent Bricks deploys, connects, observes, and governs them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agent Bricks is the Azure Databricks agent developer platform. Use it to build and deploy the agents that power your agentic products and workflows. Agent Bricks is built for developers who write code. You bring an agent built with any framework or harness and choose any model.

Agent Bricks supports the core workflows for building a production agent:

- **Deploy your agent**: [Agent Runtime](<../agent_runtime.md>) hosts agents built with any framework or harness, stateful or stateless, and [AgentKit](<../agent_server/_index.md>) adds durable execution so that runs survive restarts and crashes.
- **Run code safely**: Agents run the code they write in [Databricks Sandbox](<../sandbox.md>), an isolated environment whose home directory persists across sessions.
- **Enrich your agent's context**: [Agent memory and sessions](<../stateful_agents.md>) let your agent recall what it learned in earlier conversations, so it can personalize responses and reduce token costs.
- **Debug and test your agent**: [MLflow Tracing](<../overview.md>) records each step that your agent takes, and you can store and govern traces at scale in Unity Catalog.

The [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) scaffolds agent code that connects to these services. You can iterate locally, including with coding agents, and then deploy your agent.

How Agent Bricks relates to other Azure Databricks offerings:

- **[Genie Agents](<../../11_Genie/genie_agents.md>)**: Genie Agents is for creating agents without code, such as agents that answer questions over your tables and documents. Agent Bricks is for developers who write their own agent code. A custom agent can call Genie Agents as tools.
- **[Genie One](<../../11_Genie/genie_one/_index.md>)**: Genie One is for business users who want to ask questions about data, view dashboards, and use apps without writing code. Agent Bricks is for developers who build the agents themselves. A custom agent can call Genie One as a tool to draw on your business context.
- **[Omnigent](<../../14_Agent_meta_harness_Omnigent/omnigent.md>)**: Omnigent is a meta-harness that composes and coordinates multiple agents, such as coding agents. You can use Omnigent to develop a custom agent that you deploy and run on Agent Bricks.

## Sections (read in order)

1. [Components of an agent](<01_Components_of_an_agent.md>)
2. [Challenges of building agents in production](<02_Challenges_of_building_agents_in_p.md>)
3. [How Agent Bricks addresses these challenges](<03_How_Agent_Bricks_addresses_these_c.md>)
4. [Agent development lifecycle](<04_Agent_development_lifecycle.md>)
5. [Agent Bricks and other agent offerings on Azure Databricks](<05_Agent_Bricks_and_other_agent_offer.md>)
