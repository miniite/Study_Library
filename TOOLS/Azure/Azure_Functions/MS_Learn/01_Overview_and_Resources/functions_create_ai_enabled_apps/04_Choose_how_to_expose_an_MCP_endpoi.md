---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/04_Choose_how_to_expose_an_MCP_endpoi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - Choose how to expose an MCP endpoint

[← Tools and MCP servers](<03_Tools_and_MCP_servers.md>) · [Choose queue-based Azure Functions tools for Microsoft Foundry Agent Service →](<05_Choose_queue_based_Azure_Functions.md>) · section 4/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Functions supports these options for exposing capabilities through MCP:

+ Enable the built-in MCP endpoint for Azure Functions hosted skills to expose AI-powered tools defined in `.agent.md` files. _Hosted skills are currently in preview._
+ Use the [MCP binding extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) to create and host deterministic MCP tools as you would any other function app.
+ Self-host MCP servers created by using the official MCP SDKs. _This hosting option is currently in preview._

Here's a comparison of the current MCP endpoint options provided by Functions:

| Feature | [Built-in MCP endpoint for hosted skills](<../../09_AI_and_MCP/functions_hosted_skills_reference/11_Built_in_endpoints.md#built-in-endpoints>) | [MCP binding extension] | [Self-hosted MCP servers](<../../06_Hosting_Scale_and_Networking/self_hosted_mcp_servers.md>) |
| --- | --- | --- | --- |
| Best fit | Expose an AI-powered hosted skill as an MCP tool. | Build deterministic MCP tools with Functions triggers and bindings. | Host an existing server built with an official MCP SDK. |
| Current support level | Preview | Generally available | Preview<sup>*</sup> |
| Programming model | `.agent.md` hosted skill | [Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) | Standard MCP SDKs |
| Stateful execution | Session history supported | Supported | Not currently supported |
| Custom code languages | Python (optional custom tools) | C# (isolated process)<br/>Python<br/>TypeScript<br/>JavaScript<br/>Java | C# (isolated process)<br/>Python<br/>TypeScript<br/>Java |
| Hosting plan | Flex Consumption<br/>Premium<br/>Dedicated (App Service) | Supported Azure Functions hosting plans | Flex Consumption only |
| Other requirements | Enable `builtin_endpoints.mcp` in the hosted skill | None | Stateless server that uses Streamable HTTP transport |
| How implemented | Built-in MCP endpoint in the hosted-skills runtime | [MCP binding extension] | [Custom handlers](<../../04_Languages_and_Development/functions_custom_handlers/_index.md>) |

<sup>*</sup>Configuration details for self-hosted MCP servers change during the preview. 

Use the following language-specific resources to get started with remote MCP servers in Functions:

For C#, compare these resources for the MCP extension and SDK-based hosting:

| Options | MCP binding extension | Self-hosted MCP servers |
| --- | --- | --- |
| Documentation | [MCP binding extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) | Not applicable |
| Samples | [Remote custom MCP server](https://github.com/Azure-Samples/remote-mcp-functions-dotnet) | [Weather server](https://github.com/Azure-Samples/mcp-sdk-functions-hosting-dotnet) |
| Templates | [HelloTool](https://github.com/Azure/azure-functions-templates/tree/dev/Functions.Templates/Templates/McpToolTrigger-CSharp-Isolated) | Not applicable |

For Python, compare these resources for the MCP extension and SDK-based hosting:

| Options | MCP binding extension | Self-hosted MCP servers |
| --- | --- | --- |
| Documentation | [MCP binding extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) | Not applicable |
| Samples | [Remote custom MCP server](https://github.com/Azure-Samples/remote-mcp-functions-python) | [Weather server](https://github.com/Azure-Samples/mcp-sdk-functions-hosting-python) |

For TypeScript, compare these resources for the MCP extension and SDK-based hosting:

| Options | MCP binding extension | Self-hosted MCP servers |
| --- | --- | --- |
| Documentation | [MCP binding extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) | Not applicable |
| Samples | [Remote custom MCP server](https://github.com/Azure-Samples/remote-mcp-functions-typescript) | [Weather server](https://github.com/Azure-Samples/mcp-sdk-functions-hosting-node) |

For JavaScript, use the MCP extension resources. SDK-based hosting is supported, but a JavaScript quickstart isn't currently available.

| Options | MCP binding extension | Self-hosted MCP servers |
| --- | --- | --- |
| Documentation | [MCP binding extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) | Not applicable |
| Samples | Not yet available | Not yet available |

For Java, use the MCP extension documentation. Language-specific samples aren't currently available.

| Options | MCP binding extension | Self-hosted MCP servers |
| --- | --- | --- |
| Documentation | [MCP binding extension](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) | Not applicable |
| Samples | Not yet available | Not yet available |

PowerShell isn't currently supported for either MCP server hosting option.
