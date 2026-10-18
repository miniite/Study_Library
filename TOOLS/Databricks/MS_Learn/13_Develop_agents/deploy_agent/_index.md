---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deploy_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy an agent for AI applications (Model Serving)

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to deploy an agent for your AI application on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<../agent_server/_index.md>) on [Agent Runtime](<../agent_runtime.md>). See [Deploy agents on Azure Databricks](<../deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

Deploy your agent on Model Serving using the `deploy()` function from the [Custom Agents Python API](https://api-docs.databricks.com/python/databricks-agents/latest/databricks_agent_framework.html). Deployment creates a serving endpoint with built-in scalability, monitoring, and collaboration tools.

Your deployed agent automatically integrates with [MLflow 3 evaluation and monitoring](<../agent_observability_and_quality.md>) capabilities, including real-time tracing, the Review App for stakeholder feedback, and monitoring.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Deploy agents using `deploy()`](<02_Deploy_agents_using_deploy.md>)
3. [Retrieve and delete agent deployments](<03_Retrieve_and_delete_agent_deployme.md>)
4. [Networking for agent deployments](<04_Networking_for_agent_deployments.md>)
5. [Detailed deployment actions](<05_Detailed_deployment_actions.md>)
