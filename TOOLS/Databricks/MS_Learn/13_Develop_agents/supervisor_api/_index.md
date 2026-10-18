---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/supervisor_api"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervisor API (deprecated)

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Supervisor API to build custom agents with hosted tools, background mode, and model portability.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-bricks/supervisor-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

The Supervisor API reached end of life on September 30, 2026. It is no longer available. Azure Databricks recommends writing your own agent loop and deploying it with the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). See [Deploy agents on Azure Databricks](<../deploy.md>).

The Supervisor API simplifies [building custom agents](<../author_agent/_index.md>) on Azure Databricks with support for [background mode](#background-mode) for long-running tasks. You define the model, tools, and instructions in one request to an [OpenResponses](https://www.openresponses.org/)-compatible endpoint (`POST ai-gateway/mlflow/v1/responses`), and Azure Databricks runs the agent loop for you: repeatedly calling the model, selecting and executing tools, and synthesizing a final response.

There are three approaches to build a customized tool-calling agent on Azure Databricks:

- **[Agent Bricks Supervisor Agent](<../multi_agent_supervisor/_index.md>)**: Fully declarative with human feedback optimization for highest quality.
- **Supervisor API**: Build a custom agent programmatically—choose models at runtime, control which tools to use per request, or iterate during development. Also the right choice when you need control over model choice while offloading agent loop management to Azure Databricks.
- **[AI Gateway unified or native APIs](<../../12_Unity_Gateway/query_model_services.md>)**: Write your own agent loop. Azure Databricks provides only the LLM inference layer. Use unified APIs where possible to enable switching models, or provider-specific native APIs (`/openai`, `/anthropic`, `/gemini`) when porting existing code to Azure Databricks or using provider-specific features.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Add hosted tools to run the agent loop](<02_Step_2_Add_hosted_tools_to_run_the.md>)
3. [Step 3 (Optional): Connect to third party services with system managed connections](<03_Step_3_Optional_Connect_to_third_p.md>)
4. [Step 4 (Optional): Add a client-side function tool](<04_Step_4_Optional_Add_a_client_side.md>)
5. [Step 5: Enable tracing](<05_Step_5_Enable_tracing.md>)
6. [Background mode](<06_Background_mode.md>)
7. [Supported tools](<07_Supported_tools.md>)
8. [Supported parameters](<08_Supported_parameters.md>)
