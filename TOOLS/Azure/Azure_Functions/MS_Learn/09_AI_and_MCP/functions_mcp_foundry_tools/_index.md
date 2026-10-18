---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_mcp_foundry_tools"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an MCP server on Azure Functions to a Foundry Agent Service agent

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect your MCP server hosted on Azure Functions to Foundry Agent Service, enabling your agents to use custom tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to connect your [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) (MCP) server hosted on Azure Functions to Microsoft Foundry Agent Service. After completing this guide, your agent can discover and invoke the tools exposed by your MCP server.

This article follows this basic process for configuring the MCP server connection from Foundry Agent Service: 

> [!div class="checklist"]
> * Create and deploy an MCP server to your function app in Azure.
> * Get the MCP server endpoint URL.
> * Get the authentication credentials (as required).
> * Disable key-based authentication (when not needed).
> * Add an MCP server tool connection to an existing agent.

## Sections (read in order)

1. [Prerequisites + Review connection options](<01_Prerequisites_Review_connection_op.md>)
2. [Get credentials](<02_Get_credentials.md>)
3. [Add your MCP server](<03_Add_your_MCP_server.md>)
4. [Related articles](<04_Related_articles.md>)
