---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/01_App_setting_considerations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - App setting considerations

[← overview](<_index.md>) · [APPLICATIONINSIGHTS_AUTHENTICATION_STRING →](<02_APPLICATIONINSIGHTS_AUTHENTICATION.md>) · section 1/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use app settings, you should be aware of the following considerations:

- Changing application settings causes your function app to restart by default across all hosting plans. For zero-downtime deployments when changing settings, use the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) with [rolling updates as the site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>). For other hosting plans, see [optimize deployments](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/03_Optimize_deployments.md#optimize-deployments>) for guidance on minimizing downtime.

- In setting names, double-underscore (`__`) and colon (`:`) are considered reserved values. Double-underscores are interpreted as hierarchical delimiters on both Windows and Linux. Colons are interpreted in the same way only on Windows. For example, the setting `AzureFunctionsWebHost__hostid=somehost_123456` would be interpreted as the following JSON object:

    ```json
    "AzureFunctionsWebHost": {
        "hostid": "somehost_123456"
    }
    ````
    
    In this article, only double-underscores are used, since they're supported on both operating systems. Most of the settings that support managed identity connections use double-underscores.

- When functions runs locally, app settings are specified in the `Values` collection in the [local.settings.json](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>).

- There are other function app configuration options in the [host.json](<../functions_host_json/_index.md>) file and in the [local.settings.json](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) file.

- You can use application settings to override host.json setting values without having to change the host.json file itself. This approach is helpful for scenarios where you need to configure or modify specific host.json settings for a specific environment. This approach also lets you change host.json settings without having to republish your project. To learn more, see the [host.json reference article](<../functions_host_json/10_Override_host_json_values.md#override-hostjson-values>). 

- This article documents the settings that are most relevant to your function apps. Because Azure Functions runs on App Service, other application settings are also supported. For more information, see [Environment variables and app settings in Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings).

- Some scenarios also require you to work with settings documented in [App Service site settings](#app-service-site-settings). 

- Changing any _read-only_ [App Service application settings](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings#app-environment) can put your function app into an unresponsive state. 

- Take care when updating application settings by using REST APIs, including ARM templates. Because these APIs replace the existing application settings, you must include all existing settings when adding or modifying settings using REST APIs or ARM templates. When possible, use Azure CLI or Azure PowerShell to programmatically work with application settings. For more information, see [Work with application settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>).

## APPINSIGHTS_INSTRUMENTATIONKEY

The instrumentation key for Application Insights. Don't use both `APPINSIGHTS_INSTRUMENTATIONKEY` and `APPLICATIONINSIGHTS_CONNECTION_STRING`. When possible, use `APPLICATIONINSIGHTS_CONNECTION_STRING`. When Application Insights runs in a sovereign cloud, you must use `APPLICATIONINSIGHTS_CONNECTION_STRING`. For more information, see [How to configure monitoring for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/configure_monitoring/_index.md>).

|Key|Sample value|
|---|------------|
|APPINSIGHTS_INSTRUMENTATIONKEY|`55555555-af77-484b-9032-64f83bb83bb`|

Don't use both `APPINSIGHTS_INSTRUMENTATIONKEY` and `APPLICATIONINSIGHTS_CONNECTION_STRING`. We recommend that you use `APPLICATIONINSIGHTS_CONNECTION_STRING`.
