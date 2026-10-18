---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/set_runtime_version/03_View_the_current_runtime_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to target Azure Functions runtime versions - View the current runtime version

[← Update your runtime version](<02_Update_your_runtime_version.md>) · [Pin to a specific version →](<04_Pin_to_a_specific_version.md>) · section 3/5 of [How to target Azure Functions runtime versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to specify the runtime version of a function app hosted in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version](https://learn.microsoft.com/en-us/azure/azure-functions/set-runtime-version); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view the current runtime version of your function app in one of these ways:

**Azure portal**

To view and update the runtime version currently used by a function app, follow these steps:

1. In the [Azure portal](https://portal.azure.com), browse to your function app.

1. Expand **Settings**, and then select **Configuration**.

1. In the **Function runtime settings** tab, note the **Runtime version**. In this example, the version is set to `~4`.

    ![Screenshot that shows how to view the runtime version.](<../../_media/functions_view_runtime_version_4_56fdf3.png>)

**Azure CLI**

You can view the `FUNCTIONS_EXTENSION_VERSION` app setting from the Azure CLI.  

Using the Azure CLI, view the current runtime version with the [`az functionapp config appsettings list`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings) command:

```azurecli-interactive
az functionapp config appsettings list --name <function_app> \
--resource-group <my_resource_group>
```

In this code, replace `<function_app>` with the name of your function app. Also replace `<my_resource_group>` with the name of the resource group for your function app.

You see the `FUNCTIONS_EXTENSION_VERSION` in the following partial output:

```output
[
  {
    "name": "FUNCTIONS_EXTENSION_VERSION",
    "slotSetting": false,
    "value": "~4"
  },
  {
    "name": "FUNCTIONS_WORKER_RUNTIME",
    "slotSetting": false,
    "value": "dotnet"
  },
  
  ...
]
```

Select **Open Cloud Shell** in the preceding code example to run the command in [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/azure-functions/../cloud-shell/overview). You can also run the [Azure CLI locally](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to execute this command. When running locally, you must first run [`az login`](https://learn.microsoft.com/en-us/cli/azure/reference-index#az-login) to sign in.

**Azure PowerShell**

To check the Azure Functions runtime, use the following cmdlet:

```azurepowershell-interactive
Get-AzFunctionAppSetting -Name "<FUNCTION_APP>" -ResourceGroupName "<RESOURCE_GROUP>"
```

Replace `<FUNCTION_APP>` with the name of your function app and `<RESOURCE_GROUP>`. The current value of the `FUNCTIONS_EXTENSION_VERSION` setting is returned in the hash table.

---
