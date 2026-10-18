---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_mcp_foundry_tools/01_Prerequisites_Review_connection_op"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an MCP server on Azure Functions to a Foundry Agent Service agent - Prerequisites + Review connection options

[← overview](<_index.md>) · [Get credentials →](<02_Get_credentials.md>) · section 1/4 of [Connect an MCP server on Azure Functions to a Foundry Agent Service agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to connect your MCP server hosted on Azure Functions to Foundry Agent Service, enabling your agents to use custom tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Before you begin, make sure you have these resources in place:

* An MCP server hosted as a function app. You can create your MCP server [using the Azure Functions MCP extension](<../../02_Quickstarts_and_Samples/scenario_custom_remote_mcp_server/_index.md>).
* [Enable built-in MCP authentication on the server](<../../03_Tutorials/functions_mcp_tutorial/08_Enable_built_in_MCP_authentication.md#enable-built-in-mcp-authentication-in-azure-portal>), when using Microsoft Entra ID-based authentication.
* [An existing Foundry project and model](https://learn.microsoft.com/en-us/azure/ai-foundry/tutorials/quickstart-create-foundry-resources?view=foundry&tabs=portal&preserve-view=true).
* [An existing agent](https://learn.microsoft.com/en-us/azure/ai-foundry/quickstarts/get-started-code?view=foundry&preserve-view=true#create-an-agent).

This table summarizes the currently supported options for authenticating your agent connection to an MCP server in Foundry Agent Service: 

| Method | Description | Use case | Additional setup | Functions supports |
| ------ | ----------- | -------- | ---------------- | ------------------- |
| **Key-based** (default) | Agent authenticates by passing a shared [function access key](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) in the request header. This method is the default authentication for HTTP endpoints in Functions. | Use during development or when the MCP server doesn't require Microsoft Entra authentication. | None | Yes |
| **Microsoft Entra** | Agent authenticates using either its own identity (*agent identity*) or the shared identity of the Foundry project (*project managed identity*). | Use agent identity for production scenarios, but limit shared identity to development. | [Enable built-in MCP authentication](<../../03_Tutorials/functions_mcp_tutorial/08_Enable_built_in_MCP_authentication.md#enable-built-in-mcp-authentication-in-azure-portal>), which also disables key-based authentication. | Project managed (shared) identity |
| **OAuth identity passthrough** | Agent prompts users to sign in and authorize access, using the provided token to authenticate. | Use in production when each user must authenticate with their own identity and user context must be persisted. | [Enable built-in MCP authentication](<../../03_Tutorials/functions_mcp_tutorial/08_Enable_built_in_MCP_authentication.md#enable-built-in-mcp-authentication-in-azure-portal>), which also disables key-based authentication. | Yes |
| **Unauthenticated access** | Agent makes unauthenticated calls. | Use during development or when your MCP server accesses only public information. | [Disable key-based authentication](<../../03_Tutorials/functions_mcp_tutorial/10_Alternative_Manually_configure_bui.md#disable-key-based-auth>). | Yes |

To learn more about the MCP server authentication options that the Foundry Agent Service supports, see [Set up authentication for MCP tools](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/mcp-authentication?view=foundry&preserve-view=true).

## Get the remote MCP server endpoint

Before you can connect the agent to a Functions-hosted MCP server, you must get the endpoint URL for the service. The specific URL format depends on how you created and deployed your MCP server:

```console
https://<FUNCTION_APP_NAME>.azurewebsites.net/runtime/webhooks/mcp
```

For more information, see [Remote MCP servers](<../../05_Triggers_and_Bindings/functions_bindings_mcp/_index.md>) in Azure Functions.
