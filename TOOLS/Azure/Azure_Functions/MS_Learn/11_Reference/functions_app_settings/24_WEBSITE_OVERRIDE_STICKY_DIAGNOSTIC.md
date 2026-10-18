---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/24_WEBSITE_OVERRIDE_STICKY_DIAGNOSTIC"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_OVERRIDE\_STICKY\_DIAGNOSTICS\_SETTINGS

[← WEBSITE\_CONTENTSHARE](<23_WEBSITE_CONTENTSHARE.md>) · [WEBSITE\_RUN\_FROM\_PACKAGE →](<25_WEBSITE_RUN_FROM_PACKAGE.md>) · section 24/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you perform [a slot swap](<../../08_Deployment_and_Integration/functions_deployment_slots/06_Swap_slots.md#swap-slots>) on a function app running on a Premium plan, the swap can fail when the dedicated storage account used by the app is network restricted. This failure is caused by a legacy [application logging feature](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/troubleshoot-diagnostic-logs#enable-application-logging-windows), which both Functions and App Service share. This setting overrides that legacy logging feature and allows the swap to occur.

|Key|Sample value|
|---|------------|
|WEBSITE\_OVERRIDE\_STICKY\_DIAGNOSTICS\_SETTINGS|`0`| 

Add `WEBSITE_OVERRIDE_STICKY_DIAGNOSTICS_SETTINGS` with a value of `0` to all slots to make sure that legacy diagnostic settings don't block your swaps. You can also add this setting and value to just the production slot as a [deployment slot (_sticky_) setting](<../../08_Deployment_and_Integration/functions_deployment_slots/04_Manage_settings.md#create-a-deployment-setting>).

## WEBSITE\_OVERRIDE\_STICKY\_EXTENSION\_VERSIONS

By default, the version settings for function apps are specific to each slot. This setting is used when upgrading functions by using [deployment slots](<../../08_Deployment_and_Integration/functions_deployment_slots/_index.md>). This approach prevents unanticipated behavior due to changing versions after a swap. Set to `0` in production and in the slot to make sure that all version settings are also swapped. For more information, see [Upgrade using slots](<../../10_Migration_Guides/migrate_version_3_version_4/13_Update_your_function_app_in_Azure.md#update-using-slots>). 

|Key|Sample value|
|---|------------|
|WEBSITE\_OVERRIDE\_STICKY\_EXTENSION\_VERSIONS|`0`|
