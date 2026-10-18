---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_monitoring/03_Application_Insights_integration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor executions in Azure Functions - Application Insights integration

[← Application Insights pricing and limits](<02_Application_Insights_pricing_and_l.md>) · [Collecting telemetry data →](<04_Collecting_telemetry_data.md>) · section 3/5 of [Monitor executions in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to use Azure Application Insights with Azure Functions to monitor function executions. Application Insights collects log, performance, and error data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Typically, you create an Application Insights instance when you create your function app. In this case, the instrumentation key required for the integration is already set as an application setting named `APPINSIGHTS_INSTRUMENTATIONKEY`. If for some reason your function app doesn't have the instrumentation key set, you need to [enable Application Insights integration](<../configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>).  

> **Important**
> Sovereign clouds, such as Azure Government, require the use of the Application Insights connection string (`APPLICATIONINSIGHTS_CONNECTION_STRING`) instead of the instrumentation key. To learn more, see the [APPLICATIONINSIGHTS_CONNECTION_STRING reference](<../../11_Reference/functions_app_settings/_index.md>).

The following Application Insights features are available for monitoring your function apps:

- Automatic collection of requests, exceptions, performance counters, and HTTP, Service Bus, Event Hubs, and SQL dependencies.
- QuickPulse/Live Metrics with a secure control channel, sampling, and heartbeats.
- Correlation for Service Bus and Event Hubs.
- [Fully configurable](#custom-telemetry-data) telemetry collection.

\* To enable the collection of SQL query string text, see [Enable SQL query collection](<../configure_monitoring/05_Enable_SQL_query_collection.md#enable-sql-query-collection>).
