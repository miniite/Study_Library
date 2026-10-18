---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_hosted_skills"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build an event-driven AI app with Azure Functions hosted skills

**Learn page, split into 6 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and deploy an event-driven AI app that uses a model deployment, sandboxed execution, and optional MCP tools from a Microsoft 365 Outlook connector with Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you deploy an event-driven AI app to Azure Functions by using the Azure Developer CLI (`azd`). The sample includes two hosted skills:

+ A chat hosted skill that you can use to test the deployed app in a browser. This hosted skill can use sandboxed Python code execution and browse the web.
+ A timer-triggered hosted skill that gathers recent Microsoft blog posts, summarizes them, and can email the digest through MCP tools from a managed MCP server for a Microsoft 365 Outlook connector.

The project uses the [Azure Functions hosted skills](<../../09_AI_and_MCP/functions_hosted_skills/_index.md>). You define hosted skills in `.agent.md` files, configure app-wide runtime defaults in `agents.config.yaml`, connect remote MCP servers in `mcp.json`, and deploy the app like any other function app.

> **Important**
> Azure Functions hosted skills is currently in preview. Features, configuration names, and supported connectors can change before general availability.

The template provisions all required Azure resources, including compute, storage, monitoring, a model deployment, a session pool, and optional connector resources for email delivery.

Completing this quickstart can incur a small cost in your Azure account because the app uses the Flex Consumption plan and related Azure resources.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Initialize the project](<02_Initialize_the_project.md>)
3. [Review the project](<03_Review_the_project.md>)
4. [Authorize the connection](<04_Authorize_the_connection.md>)
5. [Use the debug chat UI](<05_Use_the_debug_chat_UI.md>)
6. [Monitor the execution](<06_Monitor_the_execution.md>)
