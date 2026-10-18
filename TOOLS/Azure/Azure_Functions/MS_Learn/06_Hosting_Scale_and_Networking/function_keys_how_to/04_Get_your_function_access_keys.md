---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/function_keys_how_to/04_Get_your_function_access_keys"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with access keys in Azure Functions - Get your function access keys

[← Call endpoints with access keys](<03_Call_endpoints_with_access_keys.md>) · [Renew or create access keys →](<05_Renew_or_create_access_keys.md>) · section 4/5 of [Work with access keys in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about access keys in Azure Functions, including how to get and renew keys and how to use access keys when calling function endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can get function and host keys programmatically by using these Azure Resource Manager APIs: 

- [List Function Keys](https://learn.microsoft.com/en-us/rest/api/appservice/webapps/listfunctionkeys)
- [List Host Keys](https://learn.microsoft.com/en-us/rest/api/appservice/webapps/listhostkeys)
- [List Function Keys Slot](https://learn.microsoft.com/en-us/rest/api/appservice/webapps/listfunctionkeysslot)
- [List Host Keys Slot](https://learn.microsoft.com/en-us/rest/api/appservice/webapps/listhostkeysslot)

To learn how to call Azure Resource Manager APIs, see the [Azure REST API reference](https://learn.microsoft.com/en-us/rest/api/azure/).

> **Note**
> When you deploy your function app to Azure Container Apps and use `AzureWebJobsSecretStorageType=ContainerApps`, you must use Container Apps-specific methods to retrieve function keys. For more information, see [Manage access keys](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-secrets-host-keys#manage-access-keys) in Container Apps documentation.

Use these methods to get access keys without using the REST APIs. 

**Azure portal**

1. Sign in to the Azure portal, and then search for and select **Function App**.

1. Select the function app you want to work with.

1. In the left menu, expand **Functions**, and then select **App keys**.

    The **App keys** page appears. On this page, the host keys are displayed, which you can use to access any function in the app. The system key is also displayed, which gives anyone administrator-level access to all function app APIs.

You can also practice least privilege by using the key for a specific function. You can get function-specific keys from the **Function keys** tab of a specific HTTP-triggered function.

**Azure CLI**

Run the following command in Azure Cloud Shell. The output of the command is the `default` host key, which you can use to access any HTTP-triggered function in the function app.

```azurecli-interactive
az functionapp keys list --resource-group <RESOURCE_GROUP> --name <APP_NAME> --query functionKeys.default --output tsv
```

Replace `<RESOURCE_GROUP>` and `<APP_NAME>` with the resource group and your function app name.

Because the output contains sensitive information, don't persist the output or secure any persisted file outputs.

**Azure PowerShell**

Run the following script. The output is the `default` host key, which you can use to access any HTTP-triggered function in the function app.

```powershell-interactive
$rGroup = '<RESOURCE_GROUP>'
$appName = '<APP_NAME>'
$path = "/subscriptions/$((Get-AzContext).Subscription.Id)/resourceGroups/$rGroup/providers/Microsoft.Web/sites/$appName/host/default/listKeys?api-version=2018-11-01"

((Invoke-AzRestMethod -Path $path -Method POST).Content | ConvertFrom-JSON).functionKeys.default
```

In this script, replace `<RESOURCE_GROUP>` and `<APP_NAME>` with the resource group and your function app name.

---

>**Tip**
>You can also get access keys for your functions by using the Azure Functions Core Tools command `func azure functionapp list-functions` with the `--show-keys` option. For more information, see the [Azure Functions Core Tools reference](<../../11_Reference/functions_core_tools_reference/11_func_azure_functionapp.md#func-azure-functionapp-list-functions>).
