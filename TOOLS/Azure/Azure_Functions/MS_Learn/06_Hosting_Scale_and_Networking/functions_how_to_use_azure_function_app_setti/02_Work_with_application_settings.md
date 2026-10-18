---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/02_Work_with_application_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage your function app - Work with application settings

[← Get started in the Azure portal](<01_Get_started_in_the_Azure_portal.md>) · [FTPS deployment settings →](<03_FTPS_deployment_settings.md>) · section 2/7 of [Manage your function app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to configure function app settings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In addition to the predefined app settings used by Azure Functions, you can create any number of app settings, as required by your function code. For more information, see [App settings reference for Azure Functions](<../../11_Reference/functions_app_settings/_index.md>).

These settings are stored encrypted. For more information, see [App settings security](<../../07_Security_Monitoring_and_Troubleshooting/security_concepts/10_Secure_operation_Managing_secrets.md#application-settings>).

You can manage app settings from the [Azure portal](<_index.md>), and by using the [Azure CLI](<_index.md>) and [Azure PowerShell](<_index.md>). You can also manage app settings from [Visual Studio Code](<../../04_Languages_and_Development/functions_develop_vs_code/12_Application_settings_in_Azure.md#application-settings-in-azure>) and from [Visual Studio](<../../04_Languages_and_Development/functions_develop_vs/08_Function_app_settings.md#function-app-settings>).

> **Note**
> Changing application settings causes your function app to restart by default across all hosting plans. For zero-downtime deployments when changing settings, use the [Flex Consumption plan](<../flex_consumption_plan/_index.md>) with [rolling updates as the site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>). For other hosting plans, see [optimize deployments](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/03_Optimize_deployments.md#optimize-deployments>) for guidance on minimizing downtime.

**Azure portal**

To view your app settings, see [Get started in the Azure portal](#get-started-in-the-azure-portal).

The **App settings** tab maintains settings that are used by your function app:

1. To see the values of the app settings, select **Show values**.

1. To add a setting, select **+ Add**, and then enter the **Name** and **Value** of the new key-value pair.

   ![Screen shot that shows the App settings page in a function app.](<../../_media/azure_function_app_settings_tab_72d71f.png>)

**Azure CLI**

The [`az functionapp config appsettings list`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-list) command returns the existing application settings, for example:

```azurecli-interactive
az functionapp config appsettings list --name <FUNCTION_APP_NAME> \
--resource-group <RESOURCE_GROUP_NAME>
```

The [`az functionapp config appsettings set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-set) command adds or updates an application setting. The following example creates a setting with a key named `CUSTOM_FUNCTION_APP_SETTING` and a value of `12345`:

```azurecli-interactive
az functionapp config appsettings set --name <FUNCTION_APP_NAME> \
--resource-group <RESOURCE_GROUP_NAME> \
--settings CUSTOM_FUNCTION_APP_SETTING=12345
```

**Azure PowerShell**

The [`Get-AzFunctionAppSetting`](https://learn.microsoft.com/en-us/powershell/module/az.functions/get-azfunctionappsetting) cmdlet returns the existing application settings, for example:

```azurepowershell-interactive
Get-AzFunctionAppSetting -Name <FUNCTION_APP_NAME> -ResourceGroupName <RESOURCE_GROUP_NAME>
```

The [`Update-AzFunctionAppSetting`](https://learn.microsoft.com/en-us/powershell/module/az.functions/update-azfunctionappsetting) command adds or updates an application setting. The following example creates a setting with a key named `CUSTOM_FUNCTION_APP_SETTING` and a value of `12345`:

```azurepowershell-interactive
Update-AzFunctionAppSetting -Name <FUNCTION_APP_NAME> -ResourceGroupName <RESOURCE_GROUP_NAME> -AppSetting @{"CUSTOM_FUNCTION_APP_SETTING" = "12345"}
```

---

### Use application settings

The function app settings values can also be read in your code as environment variables. For more information, see the Environment variables section of these language-specific reference articles:

* [C# precompiled](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library#environment-variables)
* [C# script (.csx)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp#environment-variables)
* [Java](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-java#environment-variables)
* [JavaScript](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node#environment-variables)
* [PowerShell](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-powershell#environment-variables)
* [Python](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#environment-variables)

When you develop a function app locally, you must maintain local copies of these values in the *local.settings.json* project file. For more information, see [Local settings file](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>).
