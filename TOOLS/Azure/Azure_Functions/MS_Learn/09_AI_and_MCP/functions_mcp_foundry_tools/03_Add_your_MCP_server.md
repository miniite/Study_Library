---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_mcp_foundry_tools/03_Add_your_MCP_server"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an MCP server on Azure Functions to a Foundry Agent Service agent - Add your MCP server

[← Get credentials](<02_Get_credentials.md>) · [Related articles →](<04_Related_articles.md>) · section 3/4 of [Connect an MCP server on Azure Functions to a Foundry Agent Service agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to connect your MCP server hosted on Azure Functions to Foundry Agent Service, enabling your agents to use custom tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The process for creating the agent connection to the MCP server depends on your specific endpoint authentication options.

**Key-based**

When you use key-based authentication, the agent authenticates by passing a function access key in the request header to your MCP server.

To connect to your MCP server endpoint:

1. Go to the [Foundry portal (new Foundry)](https://ai.azure.com/nextgen).

1. Select the **Build** tab at the top of the page and select an agent to connect to your MCP server. 

1. In the **Playground** tab, expand the **Tools** dropdown and select **Add**.

1. In the **Custom** tab in **Select a tool**, select **Model Context Protocol (MCP)** > **Create**.

1. In **Add Model Context Protocol tool**, provide information from this table to configure an access key-based connection:

    | Field | Description | Example |
    | ----- | ----------- | ------- |
    | **Name** | A unique identifier for your MCP server. Use your function app name as the default. | `contoso-mcp-tools` |
    | **Remote MCP Server endpoint** | The URL endpoint for your MCP server. | `https://contoso-mcp-tools.azurewebsites.net/runtime/webhooks/mcp` |
    | **Authentication** | The authentication method to use. | `Key-based` |
    | **Credential** | The key-value pair to authenticate with your function app. | `x-functions-key`: `aaaaaaaa-0b0b-1c1c-2d2d-333333333333` |

1. Select **Connect** to create a connection to your MCP server endpoint. You see your server name listed under **Tools**. 

1. Select **Save** to save the MCP tool configuration in your agent.

**Microsoft Entra**

When you use Microsoft Entra authentication, the agent authenticates by using a managed identity to connect to your MCP server.

To connect to your MCP server endpoint:

1. Go to the [Foundry portal (new Foundry)](https://ai.azure.com/nextgen).

1. Select the **Build** tab at the top of the page and select an agent to connect to your MCP server. 

1. In the **Playground** tab, expand the **Tools** dropdown and select **Add**.

1. In the **Custom** tab in **Select a tool**, select **Model Context Protocol (MCP)** > **Create**.

1. In **Add Model Context Protocol tool**, enter the information from this table to configure a Microsoft Entra-based connection:

    | Field | Description | Example |
    | ----- | ----------- | ------- |
    | **Name** | A unique identifier for your MCP server. You can use your function app name. | `contoso-mcp-tools` |
    | **Remote MCP Server endpoint** | The URL endpoint for your MCP server. | `https://contoso-mcp-tools.azurewebsites.net/runtime/webhooks/mcp` |
    | **Authentication** | The authentication method to use. | `Microsoft Entra` |
    | **Type** | The identity type the agent uses to authenticate. | `Project Managed Identity` |
    | **Audience** | The Application ID URI of your function app's Entra registration. This value tells the identity provider which app the token is intended for. | `api://aaaabbbb-0000-cccc-1111-dddd2222eeee` |

1. Select **Connect** to create a connection to your MCP server endpoint. You see your server name listed under **Tools**.

1. Select **Save** to save the MCP tool configuration in your agent.

**OAuth identity**

When you use OAuth identity passthrough, the agent prompts the user to sign in and then uses the returned access token when connecting to the server. 

1. Go to the [Foundry portal (new Foundry)](https://ai.azure.com/nextgen).

1. Select the **Build** tab at the top of the page and select an agent to connect to your MCP server. 

1. In the **Playground** tab, expand the **Tools** dropdown and select **Add**.

1. In the **Custom** tab in **Select a tool**, select **Model Context Protocol (MCP)** > **Create**.

1. In **Add Model Context Protocol tool**, enter the information from this table to configure OAuth Identity Passthrough connection:

    | Field | Description | Example |
    | ----- | ----------- | ------- |
    | **Name** | A unique identifier for your MCP server. You can use your function app name. | `contoso-mcp-tools` |
    | **Remote MCP Server endpoint** | The URL endpoint for your MCP server. | `https://contoso-mcp-tools.azurewebsites.net/runtime/webhooks/mcp` |
    | **Authentication** | The authentication method to use. | `OAuth Identity Passthrough` |
    | **Client ID** | The client ID of your function app Entra registration | `00001111-aaaa-2222-bbbb-3333cccc4444` |
    | **Client secret** | The client secret of your function app Entra registration | `abcEFGhijkLMNopqRST` |
    | **Token URL** | The endpoint your server app calls to exchange an authorization code or credential for an access token. | `https://login.microsoftonline.com/aaaabbbb-0000-cccc-1111-dddd2222eeee/oauth2/v2.0/token` |
    | **Auth URL** | The endpoint where users are redirected to authenticate and grant authorization to your server app. | `https://login.microsoftonline.com/aaaabbbb-0000-cccc-1111-dddd2222eeee/oauth2/v2.0/authorize` |
    | **Refresh URL** | The endpoint used to obtain a new access token when the current one expires. | `https://login.microsoftonline.com/aaaabbbb-0000-cccc-1111-dddd2222eeee/oauth2/v2.0/token` |
    | **Scopes** | The specific permissions or resource access levels your server app requests from the authorization server | `api://aaaabbbb-0000-cccc-1111-dddd2222eeee/user_impersonation` |

1. Select **Connect** to create a connection to your MCP server endpoint. 

1. After you create your credential provider, you receive a **Redirect URL**. Before you **Close** this window, make sure to copy the URL value. You must add this redirect URL to your Entra app registration.

1. Return to your Entra app registration and under **Manage** > **Authentication** select **+ Add redirect URI**. Select **Web**, paste the copied **Redirect URI** value, and select **Configure**. 

1. Go back to the agent window, select **Close** > **Save** to save the MCP tool configuration in your agent.

**Unauthenticated**

Use unauthenticated access only when your MCP server doesn't require authentication and accesses only public information.

To connect to your MCP server endpoint:

1. Go to the [Foundry portal (new Foundry)](https://ai.azure.com/nextgen).

1. Select the **Build** tab at the top of the page and select an agent to connect to your MCP server. 

1. In the **Playground** tab, expand the **Tools** dropdown and select **Add**.

1. In the **Custom** tab in **Select a tool**, select **Model Context Protocol (MCP)** > **Create**.

1. In **Add Model Context Protocol tool**, provide information from this table to configure an unauthenticated connection:

    | Field | Description | Example |
    | ----- | ----------- | ------- |
    | **Name** | A unique identifier for your MCP server. You can use your function app name. | `contoso-mcp-tools` |
    | **Remote MCP Server endpoint** | The URL endpoint for your MCP server. | `https://contoso-mcp-tools.azurewebsites.net/runtime/webhooks/mcp` |
    | **Authentication** | The authentication method to use. | `Unauthenticated` |

1. Select **Connect** to create an unauthenticated connection to your MCP server endpoint. You should now see your server name listed under **Tools**.

1. Select **Save** to save the MCP tool configuration in your agent.

---

## Test your MCP tools

After connecting your MCP server to your agent, verify that the tools work correctly.

1. In the Agent Builder, find the chat window under **Playground**.
1. Enter a prompt that triggers one of your MCP tools. For example, if your MCP server has a greeting tool, try: `Use the greeting tool to say hello`.
1. If you're using OAuth identity passthrough, select **Open Consent** and sign in with your Entra account.
1. When the agent requests to invoke an MCP tool, review the tool name and arguments, and select **Approve** to allow the call.
1. Verify the tool returns the expected result.

Your agent can now use the tools exposed by your MCP server hosted on Azure Functions.
