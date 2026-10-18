---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_mcp_tutorial/08_Enable_built_in_MCP_authentication"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Host an MCP server on Azure Functions - Enable built-in MCP authentication in Azure portal

[← Remote MCP server authorization](<07_Remote_MCP_server_authorization.md>) · [Connect to server →](<09_Connect_to_server.md>) · section 8/11 of [Tutorial: Host an MCP server on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Host your MCP server on Azure Functions with ease. Learn to configure endpoints, enable authentication, and deploy scalable serverless solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure portal provides a one-click experience to configure built-in authentication and authorization for your MCP server. This **preview** feature automatically creates and configures Microsoft Entra ID as the identity provider, registers the required client applications, and adds the required app settings for you. Turning on built-in MCP auth using this feature will _automatically_ turn off the default key-based access to the server.

To enable built-in MCP auth in the Azure portal:  

1. Open your server app in the portal.

1. On the left menu, find the **AI (preview)** tab.

1. Find the **Authentication** section, and click the **Turn on MCP authentication** button. 

1. In the opened side pane, enter a unique Entra app registration name. This app is required to set up authentication. 

1. Click **Save** and wait for the configuration to complete. 

> **Note**
> If you prefer to set up authentication manually, see [Alternative: Manually configure built-in authentication](#alternative-manually-configure-built-in-authentication).
