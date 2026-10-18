---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_mcp"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model Context Protocol bindings for Azure Functions overview

**Learn page, split into 5 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how you can expose your functions as model context protocol (MCP) tools using bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-mcp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Model Context Protocol (MCP)](https://github.com/modelcontextprotocol) is a client-server protocol designed to help language models and agents more efficiently discover and use external data sources and tools. 

The Azure Functions MCP extension enables you to use Azure Functions to create remote MCP servers. These servers can host MCP tool trigger functions that MCP clients, such as language models and agents, can query and access to perform specific tasks. The extension also supports [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/), which lets your tools return interactive user interfaces instead of plain text by combining tool triggers with resource triggers.

| Action | Type |
| --------- | --------- |
| Run a function from an MCP tool call request | [Tool trigger](<../functions_bindings_mcp_tool_trigger/_index.md>) |
| Expose a function as an MCP resource | [Resource trigger](<../functions_bindings_mcp_resource_trigger/_index.md>) |
| Expose a function as an MCP prompt | [Prompt trigger](<../functions_bindings_mcp_prompt_trigger/_index.md>) |

>**Important**
>The MCP extension doesn't currently support PowerShell apps.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Install extension](<02_Install_extension.md>)
3. [Install bundle](<03_Install_bundle.md>)
4. [host.json settings](<04_host_json_settings.md>)
5. [Connect to your MCP server](<05_Connect_to_your_MCP_server.md>)
