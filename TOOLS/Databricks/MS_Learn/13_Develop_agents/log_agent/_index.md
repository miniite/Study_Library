---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/log_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log and register agents (Model Serving)

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create, parameterize, and log AI application agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<../agent_server/_index.md>) on [Agent Runtime](<../agent_runtime.md>). See [Deploy agents on Azure Databricks](<../deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

Log agents using Custom Agents. Logging an agent forms the basis of the development process. Logging captures a "point in time" of the agent's code and configuration so you can evaluate its quality.

## Sections (read in order)

1. [Requirements + Code-based logging](<01_Requirements_Code_based_logging.md>)
2. [Infer Model Signature during logging](<02_Infer_Model_Signature_during_loggi.md>)
3. [Code-based logging with LangChain](<03_Code_based_logging_with_LangChain.md>)
4. [Code-based logging with PyFunc](<04_Code_based_logging_with_PyFunc.md>)
