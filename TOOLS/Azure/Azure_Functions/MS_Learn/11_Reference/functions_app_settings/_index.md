---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions

**Learn page, split into 30 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Application settings in a function app contain configuration options that affect all functions for that function app. These settings are accessed as environment variables. This article lists the app settings that are available in function apps.

There are several ways that you can add, update, and delete function app settings:

- [In the Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#settings)
- [By using the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-set)
- [By using Azure PowerShell](https://learn.microsoft.com/en-us/powershell/module/az.functions/update-azfunctionappsetting)

Changes to function app settings require your function app to be restarted.

In this article, example connection string values are truncated for readability.

Azure Functions uses the Azure App Service platform for hosting. You might find some settings relevant to hosting your function app in [Environment variables and app settings in Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/reference-app-settings).

## Sections (read in order)

1. [App setting considerations](<01_App_setting_considerations.md>)
2. [APPLICATIONINSIGHTS_AUTHENTICATION_STRING](<02_APPLICATIONINSIGHTS_AUTHENTICATION.md>)
3. [APPLICATIONINSIGHTS_CONNECTION_STRING](<03_APPLICATIONINSIGHTS_CONNECTION_STR.md>)
4. [AZURE_FUNCTIONS_ENVIRONMENT](<04_AZURE_FUNCTIONS_ENVIRONMENT.md>)
5. [AzureFunctionsWebHost__hostid](<05_AzureFunctionsWebHost_hostid.md>)
6. [AzureWebJobsFeatureFlags](<06_AzureWebJobsFeatureFlags.md>)
7. [AzureWebJobsKubernetesSecretName](<07_AzureWebJobsKubernetesSecretName.md>)
8. [AzureWebJobsSecretStorageKeyVaultName](<08_AzureWebJobsSecretStorageKeyVaultN.md>)
9. [AzureWebJobsSecretStorageKeyVaultUri](<09_AzureWebJobsSecretStorageKeyVaultU.md>)
10. [AzureWebJobsSecretStorageType](<10_AzureWebJobsSecretStorageType.md>)
11. [FUNCTIONS\_EXTENSION\_VERSION](<11_FUNCTIONS_EXTENSION_VERSION.md>)
12. [FUNCTIONS\_NODE\_BLOCK\_ON\_ENTRY\_POINT\_ERROR](<12_FUNCTIONS_NODE_BLOCK_ON_ENTRY_POIN.md>)
13. [FUNCTIONS\_REQUEST\_BODY\_SIZE\_LIMIT](<13_FUNCTIONS_REQUEST_BODY_SIZE_LIMIT.md>)
14. [FUNCTIONS\_WORKER\_RUNTIME](<14_FUNCTIONS_WORKER_RUNTIME.md>)
15. [MDMaxBackgroundUpgradePeriod](<15_MDMaxBackgroundUpgradePeriod.md>)
16. [MDNewSnapshotCheckPeriod](<16_MDNewSnapshotCheckPeriod.md>)
17. [PIP\_INDEX\_URL](<17_PIP_INDEX_URL.md>)
18. [PYTHON\_ENABLE\_WORKER\_EXTENSIONS](<18_PYTHON_ENABLE_WORKER_EXTENSIONS.md>)
19. [SCALE\_CONTROLLER\_LOGGING\_ENABLED](<19_SCALE_CONTROLLER_LOGGING_ENABLED.md>)
20. [WEBSITE\_AUTH\_ENCRYPTION\_KEY](<20_WEBSITE_AUTH_ENCRYPTION_KEY.md>)
21. [WEBSITE\_CONTENTAZUREFILECONNECTIONSTRING](<21_WEBSITE_CONTENTAZUREFILECONNECTION.md>)
22. [WEBSITE\_CONTENTOVERVNET](<22_WEBSITE_CONTENTOVERVNET.md>)
23. [WEBSITE\_CONTENTSHARE](<23_WEBSITE_CONTENTSHARE.md>)
24. [WEBSITE\_OVERRIDE\_STICKY\_DIAGNOSTICS\_SETTINGS](<24_WEBSITE_OVERRIDE_STICKY_DIAGNOSTIC.md>)
25. [WEBSITE\_RUN\_FROM\_PACKAGE](<25_WEBSITE_RUN_FROM_PACKAGE.md>)
26. [WEBSITE\_SKIP\_CONTENTSHARE\_VALIDATION](<26_WEBSITE_SKIP_CONTENTSHARE_VALIDATI.md>)
27. [WEBSITE\_TIME\_ZONE](<27_WEBSITE_TIME_ZONE.md>)
28. [linuxFxVersion](<28_linuxFxVersion.md>)
29. [vnetContentShareEnabled](<29_vnetContentShareEnabled.md>)
30. [Flex Consumption plan deprecations](<30_Flex_Consumption_plan_deprecations.md>)
