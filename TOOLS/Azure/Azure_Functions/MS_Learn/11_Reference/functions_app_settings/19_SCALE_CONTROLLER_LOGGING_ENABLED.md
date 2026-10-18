---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/19_SCALE_CONTROLLER_LOGGING_ENABLED"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - SCALE\_CONTROLLER\_LOGGING\_ENABLED

[← PYTHON\_ENABLE\_WORKER\_EXTENSIONS](<18_PYTHON_ENABLE_WORKER_EXTENSIONS.md>) · [WEBSITE\_AUTH\_ENCRYPTION\_KEY →](<20_WEBSITE_AUTH_ENCRYPTION_KEY.md>) · section 19/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_This setting is currently in preview._

This setting controls logging from the Azure Functions scale controller. For more information, see [Scale controller logs](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/05_Streaming_Logs.md#scale-controller-logs>).

|Key|Sample value|
|-|-|
|SCALE_CONTROLLER_LOGGING_ENABLED|`AppInsights:Verbose`|

The value for this key is supplied in the format `<DESTINATION>:<VERBOSITY>`, which is defined as follows:

| Property | Description |
|--|--|
|**`<DESTINATION>`**| The destination to which logs are sent. Valid values are `AppInsights` and `Blob`.<br/>When you use `AppInsights`, ensure that the [Application Insights is enabled in your function app](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/configure-monitoring#enable-application-insights-integration).<br/>When you set the destination to `Blob`, logs are created in a blob container named `azure-functions-scale-controller` in the default storage account set in the `AzureWebJobsStorage` application setting. |
|**`<VERBOSITY>`** | Specifies the level of logging. Supported values are `None`, `Warning`, and `Verbose`.<br/>When set to `Verbose`, the scale controller logs a reason for every change in the worker count, and information about the triggers that factor into those decisions. Verbose logs include trigger warnings and the hashes used by the triggers before and after the scale controller runs. |

> **Tip**
> Keep in mind that while you leave scale controller logging enabled, it impacts the [potential costs of monitoring your function app](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-monitoring#application-insights-pricing-and-limits). Consider enabling logging until you collect enough data to understand how the scale controller is behaving, and then disabling it.

## SCM\_DO\_BUILD\_DURING\_DEPLOYMENT

Controls remote build behavior during deployment. When `SCM_DO_BUILD_DURING_DEPLOYMENT` is set to `true`, the project is built remotely during deployment.

|Key|Sample value|
|-|-|
|SCM_DO_BUILD_DURING_DEPLOYMENT|`true`|

## SCM\_LOGSTREAM\_TIMEOUT

Controls the timeout, in seconds, when connected to streaming logs. The default value is 7200 (2 hours). 

|Key|Sample value|
|-|-|
|SCM_LOGSTREAM_TIMEOUT|`1800`|

The preceding sample value of `1800` sets a timeout of 30 minutes. For more information, see [Enable streaming execution logs in Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/streaming_logs.md>).
