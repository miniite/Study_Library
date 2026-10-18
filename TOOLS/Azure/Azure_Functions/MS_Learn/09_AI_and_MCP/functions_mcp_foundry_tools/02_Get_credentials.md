---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_mcp_foundry_tools/02_Get_credentials"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect an MCP server on Azure Functions to a Foundry Agent Service agent - Get credentials

[← Prerequisites + Review connection options](<01_Prerequisites_Review_connection_op.md>) · [Add your MCP server →](<03_Add_your_MCP_server.md>) · section 2/4 of [Connect an MCP server on Azure Functions to a Foundry Agent Service agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to connect your MCP server hosted on Azure Functions to Foundry Agent Service, enabling your agents to use custom tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-foundry-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The credentials that your agent needs to connect to the MCP server depend on the way you plan to secure the connection. Choose the tab that indicates your connection authentication option.

**Key-based**

When you use an access key to connect to your MCP server endpoint, you use a shared secret key to make it more difficult for random agents to connect to your server.

>**Important**
>While access keys can help prevent unwanted endpoint access by default, consider using Microsoft Entra ID or OAuth identity authentication to provide enhanced security to your MCP server endpoints in production.   

The name of the access key you need depends on your MCP server deployment:

| MCP server type | Key name | Key type |
| --------------- | -------- | -------- |
| MCP extension-based server | `mcp_extension` | System key |
| Self-hosted MCP server | `default` | Host key |

To get the key from the Azure portal:

1. Go to your function app resource in the [Azure portal](https://portal.azure.com).
1. Expand the **Functions** dropdown in the left menu.
1. Select **App keys**.
1. Copy either the `mcp_extension` key (under **System keys**) or the `default` key (under **Host keys**), depending on your MCP server type.

For more information, see [Work with access keys in Azure Functions](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

**Microsoft Entra**

Both **Agent Identity** and **Project Managed Identity** use Microsoft Entra authentication. Currently, Functions only supports **Project managed identity**, which requires your server to use [built-in authentication and authorization](<../../03_Tutorials/functions_mcp_tutorial/08_Enable_built_in_MCP_authentication.md#enable-built-in-mcp-authentication-in-azure-portal>). 

1. If your server app doesn't have a user-assigned managed identity, [first create one](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-managed-identity#add-a-user-assigned-identity).
 
1. Connect the user-assigned managed identity from your server app to your Foundry project: 

    1. In the [Azure portal](https://portal.azure.com), search for `Foundry`. In Microsoft Foundry, select your Foundry resource from **All resources**.
    
    1. In **Resource management** > **Identity** > **User assigned**, select **+ Add**. Select the user-assigned managed identity used by your server app, and then select **Add**.   
    
    1. Select the newly added identity and copy the **Client ID** value. 
    
1. Add the user-assigned managed identity as an allowed client application in your server app:

    1. Go to your app resource in the [Azure portal](https://portal.azure.com).
    
    1. Select **Settings** > **Authentication** from the left menu.
    
    1. Select the **Edit** icon for your registered Entra identity provider.
    
    1. In your provider, set **Client application requirement** to **Allow requests from specific client applications** and select the edit button next to **Allowed client applications**.
    
    1. Add the client ID of your user-assigned managed identity, and select **OK** and then **Save**.    

1. Get the **Application ID URI** from your server app's Entra app registration, which you need to complete the Entra authentication registration in your agent:

    1. Back in the **Authentication** page for your app, select the name of the registered Entra identity provider. This selection takes you to the Entra app resource page.
    
    1. In the left menu, select **Manage** > **Expose an API**.
    
    1. Copy the **Application ID URI** at the top of the page. This ID value looks like `api://aaaabbbb-0000-cccc-1111-dddd2222eeee`.

**OAuth identity**

OAuth identity passthrough prompts users to sign in and authorize access to your MCP server. For a Functions-hosted MCP server with built-in authentication, use custom OAuth with a Microsoft Entra app registration. 

To get the required credentials from the Azure portal:

1. Go to your function app resource in the [Azure portal](https://portal.azure.com).

1. Select **Settings** > **Authentication** from the left menu.

1. Select the name of the Entra app next to **Microsoft**. This selection takes you to the Entra app resource.

1. From **Essentials** in the **Overview** page, copy the values from these fields:

    + **Application (client) ID**
    + **Directory (tenant) ID**
    + **Application ID URI**

1. Use the tenant ID to construct these required OAuth URLs:

    | URL type | Format |
    | -------- | ------ |
    | **Auth URL** | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize` |
    | **Token URL** | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token` |
    | **Refresh URL** | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token` |

    Replace `<TENANT_ID>` with your actual tenant ID value. Save these values for later. 

1. Select **Manage** > **Certificates & secrets**. Create a new client secret if there's not already one and copy its value for use later. 

1. Select **Manage** > **Expose an API** and copy the existing scope.  

After you configure OAuth identity passthrough in the Foundry portal, you receive a redirect URL. You must return to your Entra app registration to add this redirect URL to the Microsoft Entra app registration.

**Unauthenticated**

Because unauthenticated access requires no shared secrets or authentication, you don't need to collect any credentials. However, you must [disable key-based authentication](<../../03_Tutorials/functions_mcp_tutorial/10_Alternative_Manually_configure_bui.md#disable-key-based-auth>) so your server endpoint allows anonymous access.

>**Important**
>This option allows any client or agent to access your MCP server endpoint. Use it only for tools that return read-only public information or during private development.

---
