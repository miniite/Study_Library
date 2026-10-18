---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_custom_handlers/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions custom handlers - Overview

[← overview](<_index.md>) · [Application structure →](<02_Application_structure.md>) · section 1/5 of [Azure Functions custom handlers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn to use Azure Functions with any language or runtime version.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following diagram shows the relationship between the Functions host and a web server implemented as a custom handler.

![Azure Functions custom handler overview](<../../_media/azure_functions_custom_handlers_overview_1989db.png>)

1. Each event triggers a request sent to the Functions host. An event is any trigger that Azure Functions supports.
1. The Functions host then issues a [request payload](#request-payload) to the web server. The payload holds trigger and input binding data and other metadata for the function.
1. The web server executes the individual function, and returns a [response payload](#response-payload) to the Functions host.
1. The Functions host passes data from the response to the function's output bindings for processing.

An Azure Functions app implemented as a custom handler must configure the *host.json*, *local.settings.json*, and *function.json* files according to a few conventions.

## Deploy self-hosted MCP servers

Custom handlers also enables you to host MCP servers that you build by using official MCP SDKs in Azure Functions. Custom handlers provides a simple and streamlined experience for hosting your MCP servers in Azure. For more information, see [Self-hosted remote MCP server on Azure Functions](<../../06_Hosting_Scale_and_Networking/self_hosted_mcp_servers.md>). 

>**Note**
>The ability to have Azure Functions host MCP servers you create using official MCP SDKs is currently in preview.
