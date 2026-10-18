---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/03_APPLICATIONINSIGHTS_CONNECTION_STR"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - APPLICATIONINSIGHTS_CONNECTION_STRING

[← APPLICATIONINSIGHTS_AUTHENTICATION_STRING](<02_APPLICATIONINSIGHTS_AUTHENTICATION.md>) · [AZURE_FUNCTIONS_ENVIRONMENT →](<04_AZURE_FUNCTIONS_ENVIRONMENT.md>) · section 3/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The connection string for Application Insights. Don't use both `APPINSIGHTS_INSTRUMENTATIONKEY` and `APPLICATIONINSIGHTS_CONNECTION_STRING`. We recommend the use of `APPLICATIONINSIGHTS_CONNECTION_STRING` in all cases. It's a requirement in the following cases:

- When your function app requires the added customizations supported by using the connection string  
- When your Application Insights instance runs in a sovereign cloud, which requires a custom endpoint

For more information, see [Connection strings](https://learn.microsoft.com/en-us/azure/azure-monitor/app/sdk-connection-string).

|Key|Sample value|
|---|------------|
|APPLICATIONINSIGHTS_CONNECTION_STRING|`InstrumentationKey=...`|

To connect to Application Insights with Microsoft Entra authentication, you should use [`APPLICATIONINSIGHTS_AUTHENTICATION_STRING`](#applicationinsights_authentication_string).

## AZURE_FUNCTION_PROXY_DISABLE_LOCAL_CALL

> **Important**
> Azure Functions Proxies is a legacy feature that isn't supported in the current Functions runtime. For historical configuration details, see [Application settings in the legacy Proxies reference](https://learn.microsoft.com/en-us/previous-versions/azure/azure-functions/legacy-proxies#application-settings).

## AZURE_FUNCTION_PROXY_BACKEND_URL_DECODE_SLASHES

> **Important**
> Azure Functions Proxies is a legacy feature that isn't supported in the current Functions runtime. For historical configuration details, see [Application settings in the legacy Proxies reference](https://learn.microsoft.com/en-us/previous-versions/azure/azure-functions/legacy-proxies#application-settings).
