---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_mcp_tutorial/10_Alternative_Manually_configure_bui"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Host an MCP server on Azure Functions - Alternative: Manually configure built-in authentication

[← Connect to server](<09_Connect_to_server.md>) · [Server authorization protocol →](<11_Server_authorization_protocol.md>) · section 10/11 of [Tutorial: Host an MCP server on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Host your MCP server on Azure Functions with ease. Learn to configure endpoints, enable authentication, and deploy scalable serverless solutions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following instructions show how to manually enable the built-in authorization and authentication feature on the server app and configure Microsoft Entra ID as the identity provider. Use these steps if you prefer not to use the [one-click portal experience](#enable-built-in-mcp-authentication-in-azure-portal).

### Disable key-based auth

When enabling built-in auth, disable the default key-based authentication first by allowing anonymous access. If you haven't done that and your app is already deployed, follow the instructions below.

**MCP extension server**
To disable host-based authentication in your MCP server, add a setting named `AzureFunctionsJobHost__extensions__mcp__system__webhookAuthorizationLevel` with a value of `Anonymous` to your application settings. You can add this setting in the portal or use the following Azure CLI command:

```azurecli
az functionapp config appsettings set --name <APP_NAME> --resource-group <RESOURCE_GROUP> \
  --settings "AzureFunctionsJobHost__extensions__mcp__system__webhookAuthorizationLevel=Anonymous"
```

In this example, replace `<APP_NAME>` and `<RESOURCE_GROUP>` with the name of your function app and resource group.

>**Tip**
>This setting is equivalent to setting `system.webhookAuthorizationLevel` to `Anonymous` in the MCP Extension section of the `host.json` file. However, that method requires you to republish your server project.

**Self-hosted server**
To disable host-based authentication in your MCP server, add a setting named `AzureFunctionsJobHost__customHandler__http__DefaultAuthorizationLevel` with a value of `anonymous` to your application settings. You can add this setting in the portal or use the following Azure CLI command:

```azurecli
az functionapp config appsettings set --name <APP_NAME> --resource-group <RESOURCE_GROUP> \
  --settings "AzureFunctionsJobHost__customHandler__http__DefaultAuthorizationLevel=anonymous"
```

In this example, replace `<APP_NAME>` and `<RESOURCE_GROUP>` with the name of your function app and resource group.

>**Tip**
>This setting is equivalent to setting `http.DefaultAuthorizationLevel` to `anonymous` in the custom handler section of the `host.json` file. That approach requires you to republish your server project.

---

### Configure authentication on server app

1. Open the server app on the Azure portal, and select **Settings** > **Authentication** from the left menu.

1. Select **Add identity provider** > **Microsoft** as the identity provider.

1. For **Choose a tenant for your application and its users**, select **Workforce configuration (current tenant)**.

1. Under **App registration:** use these settings:

    | Setting | Selection |
    | --- | --- |
    | **App registration type** | **Create new app registration** |
    | **Name** | Enter a descriptive name for your app |
    | **Client secret expiration** | **Recommended: 180 days** |
    | **Supported account types** | **Current tenant - Single tenant** |

 1. Under **Additional checks:**, for **Client application requirement** select **Allow requests from specific client applications**, select the pencil icon, add the Visual Studio Code client ID `aebc6443-996d-45c2-90f0-388ff96faa56`, and select **OK**. Leave the other sections as they are. 

1. Under **App Service authentication settings** use these settings:

    | Setting | Selection |
    | --- | --- |
    |  **Restrict access** | **Require authentication** |
    | **Unauthenticated requests** | **HTTP 401 Unauthorized: recommended for APIs** |
    | **Token store** | Check the box, which allows token refresh |

1. Select **Add**. After settings propagate, you should see the following result: 

    ![Screenshot of App Service authentication settings showing 'Require authentication' selected and 'HTTP 401 Unauthorized' set for unauthenticated requests.](<../../_media/authentication_portal_c999fe.png>)

### Preauthorize Visual Studio Code as client 

1. Select the name of the Entra app next to **Microsoft**. This action takes you to the **Overview** of the Entra app resource. 

1. On the left menu, find **Manage -> Expose an API**.

1. Under **Authorized client applications**, select **+Add a client application**.

1. Enter Visual Studio Code's client ID: `aebc6443-996d-45c2-90f0-388ff96faa56`.

1. Select the box in front of the scope that looks like `api://abcd123-efg456-hijk-7890123/user_impersonation`.

1. Select **Add application**.

### Configure protected resource metadata (preview)

1. In the same **Expose an API** view, find the **Scopes** section, and copy the scope that allows admins and users to consent to the Entra app. This value looks like `api://abcd123-efg456-hijk-7890123/user_impersonation`.

1. Run the same command as previous to add the setting `WEBSITE_AUTH_PRM_DEFAULT_WITH_SCOPES`: 

    ```shell
    az functionapp config appsettings set --name <function-app-name> --resource-group <resource-group-name> --settings "WEBSITE_AUTH_PRM_DEFAULT_WITH_SCOPES=<scope>"
    ```

1. Also in the **Expose an API** view, find the **Application ID URI** (looks like `api://abcd123-efg456-hijk-7890123`) on the top and save for later step.
