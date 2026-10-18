---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/07_Platform_features"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your function app - Platform features

[← Development limitations in the Azure portal](<06_Development_limitations_in_the_Azu.md>) · [overview ↑](<_index.md>) · section 7/7 of [Manage your function app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to configure function app settings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Function apps run in the Azure App Service platform, which maintains them. As such, your function apps have access to most of the features of Azure's core web hosting platform. When you use the [Azure portal](https://portal.azure.com), the left pane is where you access the many features of the App Service platform that you can use in your function apps.

The following matrix indicates Azure portal feature support by hosting plan and operating system:

| Feature | Consumption plan | Flex Consumption plan | Premium plan  | Dedicated plan |
| --- | --- | --- | --- |
| [Advanced tools (Kudu)](#kudu) | Windows: ✔ <br/>Linux: **X** | **X** | ✔ | ✔|
| [App Service editor](#editor) | Windows: ✔ <br/>Linux: **X**   | **X** | Windows: ✔ <br/>Linux: **X** | Windows: ✔ <br/>Linux: **X**|
| [Backups](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/manage-backup) |**X** |**X** | **X** | ✔|
| [Console](#console) | Windows: command-line <br/>Linux: **X** | **X** | Windows: command-line <br/>Linux: SSH | Windows: command-line <br/>Linux: SSH |

The rest of this article focuses on the following features in the portal that are useful for your function apps:

+ [App Service editor](#editor)
+ [Console](#console)
+ [Advanced tools (Kudu)](#kudu)
+ [Deployment options](#deployment)
+ [CORS](#cors)
+ [Authentication](#auth)

For more information about how to work with App Service settings, see [Configure Azure App Service Settings](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-common).

### <a name="editor"></a>App Service editor

The App Service editor is an advanced in-portal editor that you can use to modify JSON configuration files and code files alike. Choosing this option launches a separate browser tab with a basic editor. This editor enables you to integrate with the Git repository, run and debug code, and modify function app settings. This editor provides an enhanced development environment for your functions compared with the built-in function editor.

![Screenshot that shows the App Service editor.](<../../_media/configure_function_app_appservice_editor_da7b36.png>)

We recommend that you consider developing your functions on your local computer. When you develop locally and publish to Azure, your project files are read-only in the Azure portal. For more information, see [Code and test Azure Functions locally](<../../04_Languages_and_Development/functions_develop_local/_index.md>).

### <a name="console"></a>Console

The in-portal console is an ideal developer tool when you prefer to interact with your function app from the command line. Common commands include directory and file creation and navigation, as well as executing batch files and scripts.

![Screenshot that shows the function app console.](<../../_media/configure_function_console_13cb2f.png>)

When developing locally, we recommend using the [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) and the [Azure CLI].

### <a name="kudu"></a>Advanced tools (Kudu)

The advanced tools for App Service (also known as Kudu) provide access to advanced administrative features of your function app. From Kudu, you manage system information, app settings, environment variables, site extensions, HTTP headers, and server variables. You can also launch **Kudu** by browsing to the SCM endpoint for your function app, for example: `https://<myfunctionapp>.scm.azurewebsites.net/`.

![Screenshot that shows the advanced tools for App Service (Kudo).](<../../_media/configure_function_app_kudu_f656cd.png>)

### <a name="deployment"></a>Deployment Center

When you use a source control solution to develop and maintain your functions code, Deployment Center lets you build and deploy from source control. Your project is built and deployed to Azure when you make updates. For more information, see [Deployment technologies in Azure Functions](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>).

### <a name="cors"></a>Cross-origin resource sharing

To prevent malicious code execution on the client, modern browsers block requests from web applications to resources running in a separate domain. [Cross-origin resource sharing (CORS)](https://developer.mozilla.org/docs/Web/HTTP/CORS) lets an `Access-Control-Allow-Origin` header declare which origins are allowed to call endpoints on your function app.

**Azure portal**

When you configure the **Allowed origins** list for your function app, the `Access-Control-Allow-Origin` header is automatically added to all responses from HTTP endpoints in your function app.

![Screenshot that shows how to configure CORS list of your function app.](<../../_media/configure_function_app_cors_358561.png>)

If there's another domain entry, the wildcard (\*) is ignored.

**Azure CLI**

Use the [`az functionapp cors add`](https://learn.microsoft.com/en-us/cli/azure/functionapp/cors#az-functionapp-cors-add) command to add a domain to the allowed origins list. The following example adds the contoso.com domain:

```azurecli-interactive
az functionapp cors add --name <FUNCTION_APP_NAME> \
--resource-group <RESOURCE_GROUP_NAME> \
--allowed-origins https://contoso.com
```

Use the [`az functionapp cors show`](https://learn.microsoft.com/en-us/cli/azure/functionapp/cors#az-functionapp-cors-show) command to list the current allowed origins.

**Azure PowerShell**

You can't currently update CORS settings using Azure PowerShell.

---

### <a name="auth"></a>Authentication

When functions use an HTTP trigger, you can require calls to first be authenticated. App Service supports Microsoft Entra authentication and sign-in with social providers, such as Facebook, Microsoft, and X. For information about configuring specific authentication providers, see [Azure App Service authentication overview](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-authentication-authorization).

![Screenshot that shows how to configure authentication for a function app.](<../../_media/configure_function_app_authentication_b4f4a0.png>)

## Related content

+ [Configure an App Service app](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-common)
+ [Continuous deployment for Azure Functions](<../../08_Deployment_and_Integration/functions_continuous_deployment/_index.md>)

[Azure CLI]: /cli/azure/
[Azure portal]: https://portal.azure.com
