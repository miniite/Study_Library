---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_mcp_tutorial"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Host an MCP server on Azure Functions

**Learn page, split into 11 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Host your MCP server on Azure Functions with ease. Learn to configure endpoints, enable authentication, and deploy scalable serverless solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to host remote [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) (MCP) servers on Azure Functions. You also learn how to use built-in authentication to configure server endpoint authorization and better secure your AI tools. 

There are two ways to host a remote MCP server in Azure Functions:

| MCP server option | Description | Best for... |
| ---- | ---- | ---- | 
| [**MCP extension server**](<_index.md>) | Uses the [Azure Functions MCP extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) to create custom MCP servers, where the extension trigger lets you define your tool endpoints. These servers are developed, deployed, and managed as any other function app in a [supported language](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>). | When you're already familiar with Functions and its [bindings-based programming model](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>). |
| [**Self-hosted server**](<_index.md>) | Functions can host an MCP server project created using the standard MCP SDKs. | When you've already built your server using the official MCP SDKs and are looking for event-driven, serverless, and scalable hosting in Azure. |

>**Note**
>The ability to have Azure Functions host MCP servers you create using official MCP SDKs is currently in preview.

This tutorial covers both MCP server options supported by Functions. Select the tab that best fits your scenario. 

**MCP extension server**

In this tutorial, you use Visual Studio Code to:

> [!div class="checklist"]
> * Create an MCP server project using the MCP extension.
> * Run and verify your MCP server locally.
> * Create a function app in Azure.
> * Deploy your MCP server project.
> * Enable built-in authentication.

**Self-hosted server**

In this tutorial, you use Visual Studio Code to:

> [!div class="checklist"]
> * Create a self-hosted MCP server project.
> * Run and verify your MCP server locally.
> * Create a function app in Azure.
> * Deploy your MCP server project.
> * Enable built-in authentication.

---

> **Important**
> This article currently supports only C#, Python, and TypeScript. To complete the quickstart, select one of these supported languages at the top of the article.
This article supports version 4 of the Node.js programming model for Azure Functions.
This article supports version 2 of the Python programming model for Azure Functions.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create your MCP server project](<02_Create_your_MCP_server_project.md>)
3. [Start the MCP server locally](<03_Start_the_MCP_server_locally.md>)
4. [Test the server](<04_Test_the_server.md>)
5. [Create the function app in Azure](<05_Create_the_function_app_in_Azure.md>)
6. [Deploy the MCP server project](<06_Deploy_the_MCP_server_project.md>)
7. [Remote MCP server authorization](<07_Remote_MCP_server_authorization.md>)
8. [Enable built-in MCP authentication in Azure portal](<08_Enable_built_in_MCP_authentication.md>)
9. [Connect to server](<09_Connect_to_server.md>)
10. [Alternative: Manually configure built-in authentication](<10_Alternative_Manually_configure_bui.md>)
11. [Server authorization protocol](<11_Server_authorization_protocol.md>)
