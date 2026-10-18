---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_host_mcp_server_sdks"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Host servers built with MCP SDKs on Azure Functions

**Learn page, split into 6 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to host servers built with Anthropic MCP SDKs on Azure Functions. This quickstart shows how to deploy MCP SDK based servers as custom handlers in Azure Functions, using serverless scale and security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-host-mcp-server-sdks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you learn how to host on Azure Functions Model Context Protocol (MCP) servers that you create by using official MCP SDKs. Flex Consumption plan hosting lets you take advantage of Azure Functions' serverless scale, pay-for-what-you-use billing model, and built-in security features. It's perfect for MCP servers that use the streamable-http transport.

This article uses a sample MCP server project built by using official MCP SDKs. 

>**Tip**
>Functions also provides an MCP extension that enables you to create MCP servers by using Azure Functions programming model. For more information, see [Quickstart: Build a custom remote MCP server using Azure Functions](<../scenario_custom_remote_mcp_server/_index.md>). 

Because the new server runs in a Flex Consumption plan, which follows a _pay-for-what-you-use_ billing model, completing this quickstart incurs a small cost of a few cents or less in your Azure account.

> **Important**
> While [hosting your MCP servers using Custom Handlers](<../../06_Hosting_Scale_and_Networking/self_hosted_mcp_servers.md>) is supported for all languages, this quickstart scenario currently only has examples for C#, Python, and TypeScript. To complete this quickstart, select one of these supported languages at the top of the article.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Get started with a sample project](<02_Get_started_with_a_sample_project.md>)
3. [Test server by using GitHub Copilot](<03_Test_server_by_using_GitHub_Copilo.md>)
4. [Deploy to Azure](<04_Deploy_to_Azure.md>)
5. [Connect to the remote MCP server](<05_Connect_to_the_remote_MCP_server.md>)
6. [Review the code (optional)](<06_Review_the_code_optional.md>)
