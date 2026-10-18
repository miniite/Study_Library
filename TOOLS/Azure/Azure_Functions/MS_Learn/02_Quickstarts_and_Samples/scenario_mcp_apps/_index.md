---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_mcp_apps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build MCP Apps using Azure Functions

**Learn page, split into 6 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and deploy an MCP App that returns interactive UI using Azure Functions. This quickstart uses the Azure Developer CLI to deploy an MCP App project that enables AI clients to access tools with rich interactive interfaces hosted on Azure's Flex Consumption plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-mcp-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you create a [Model Context Protocol (MCP) App](https://modelcontextprotocol.io/extensions/apps/overview) from a template project built using the Azure Functions MCP extension. MCP Apps are MCP servers with tools that return results in rich, interactive user interfaces instead of text. You deploy the app using the Azure Developer CLI (`azd`). You can also use the Azure Functions MCP extension to create MCP servers that have [text-based tools](<../scenario_custom_remote_mcp_server/_index.md>).

After running the project locally and verifying your code by using GitHub Copilot, you deploy it to a new serverless function app in Azure Functions that follows current best practices for secure and scalable deployments.

![Screenshot of a weather app UI for Seattle showing drizzle, temperature, humidity, wind, and report timestamp.](<../../_media/mcp_weather_app_seattle_b3d8d4.png>)

Because the new app runs on the Flex Consumption plan, which follows a _pay-for-what-you-use_ billing model, completing this quickstart incurs a small cost of a few USD cents or less in your Azure account.

>**Important**
>The MCP extension doesn't currently support PowerShell apps.

This article supports version 4 of the Node.js programming model for Azure Functions.
This article supports version 2 of the Python programming model for Azure Functions.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Initialize the project](<02_Initialize_the_project.md>)
3. [Build the MCP Apps UI](<03_Build_the_MCP_Apps_UI.md>)
4. [Verify by using GitHub Copilot](<04_Verify_by_using_GitHub_Copilot.md>)
5. [Review the code (optional)](<05_Review_the_code_optional.md>)
6. [Deploy to Azure](<06_Deploy_to_Azure.md>)
