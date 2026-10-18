---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_monitoring"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor executions in Azure Functions

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure Application Insights with Azure Functions to monitor function executions. Application Insights collects log, performance, and error data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Azure Functions](<../../01_Overview_and_Resources/functions_overview.md>) offers built-in integration with [Azure Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) to monitor function executions. This article provides an overview of the monitoring capabilities provided by Azure for monitoring Azure Functions, including how to choose a telemetry exporter.

Application Insights collects log, performance, and error data. By automatically detecting performance anomalies and featuring powerful analytics tools, you can more easily diagnose issues and better understand how your functions are used. These tools are designed to help you continuously improve performance and usability of your functions. You can even use Application Insights during local function app project development.

As Application Insights instrumentation is built into Azure Functions, you need a valid connection string or instrumentation key to connect your function app to an Application Insights resource. This connection is configured as an application setting when you create your function app resource in Azure. If your function app doesn't already have this setting, you can [set it manually](<../configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>).  

You can also monitor the function app itself by using Azure Monitor. To learn more, see [Monitor Azure Functions](<../monitor_functions.md>).

## Sections (read in order)

1. [Telemetry export options](<01_Telemetry_export_options.md>)
2. [Application Insights pricing and limits](<02_Application_Insights_pricing_and_l.md>)
3. [Application Insights integration](<03_Application_Insights_integration.md>)
4. [Collecting telemetry data](<04_Collecting_telemetry_data.md>)
5. [Streaming Logs](<05_Streaming_Logs.md>)
