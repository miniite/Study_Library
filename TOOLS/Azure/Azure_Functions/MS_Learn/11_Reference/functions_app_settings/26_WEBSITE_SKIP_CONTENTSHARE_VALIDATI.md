---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/26_WEBSITE_SKIP_CONTENTSHARE_VALIDATI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_SKIP\_CONTENTSHARE\_VALIDATION

[← WEBSITE\_RUN\_FROM\_PACKAGE](<25_WEBSITE_RUN_FROM_PACKAGE.md>) · [WEBSITE\_TIME\_ZONE →](<27_WEBSITE_TIME_ZONE.md>) · section 26/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [WEBSITE_CONTENTAZUREFILECONNECTIONSTRING](#website_contentazurefileconnectionstring) and [WEBSITE_CONTENTSHARE](#website_contentshare) settings have extra validation checks to ensure that the app can be properly started. Creation of application settings fail when the function app can't properly call out to the downstream Storage Account or Key Vault due to networking constraints or other limiting factors. When WEBSITE_SKIP_CONTENTSHARE_VALIDATION is set to `1`, the validation check is skipped. Otherwise, the value defaults to `0` and the validation takes place. 

|Key|Sample value|
|---|------------|
|WEBSITE_SKIP_CONTENTSHARE_VALIDATION|`1`|

If validation is skipped and either the connection string or content share isn't valid, the app isn't able to start properly. In this case, functions return HTTP 500 errors. For more information, see [Troubleshoot error: "Azure Functions Runtime is unreachable"](<../../07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account/_index.md>).

## WEBSITE\_SLOT\_NAME

Read-only. Name of the current deployment slot. The name of the production slot is `Production`.

|Key|Sample value|
|---|------------|
|WEBSITE_SLOT_NAME|`Production`|
