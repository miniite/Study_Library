---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/analyze_telemetry_data/02_View_telemetry_in_Application_Insi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Azure Functions telemetry in Application Insights - View telemetry in Application Insights

[← Viewing telemetry in Monitor tab](<01_Viewing_telemetry_in_Monitor_tab.md>) · [Query telemetry data →](<03_Query_telemetry_data.md>) · section 2/5 of [Analyze Azure Functions telemetry in Application Insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to view and query for Azure Functions telemetry data collected by and stored in Azure Application Insights.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data](https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To open Application Insights from a function app in the [Azure portal](https://portal.azure.com):

1. Browse to your function app in the portal.

1. Select **Application Insights** under **Settings** in the left page. 

1. If this is your first time using Application Insights with your subscription, you'll be prompted to enable it. To do this, select **Turn on Application Insights**, and then select **Apply** on the next page.

![Open Application Insights from the function app Overview page](<../../_media/ai_link_4b63ad.png>)

For information about how to use Application Insights, see the [Application Insights documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview). This section shows some examples of how to view data in Application Insights. If you're already familiar with Application Insights, you can go directly to [the sections about how to configure and customize the telemetry data](<../configure_monitoring/03_Configure_log_levels.md#configure-log-levels>).

![Application Insights Overview tab](<../../_media/metrics_explorer_3893a2.png>)

The following areas of Application Insights can be helpful when evaluating the behavior, performance, and errors in your functions:

| Investigate | Description |
| ---- | ----------- |
| **[Failures](https://learn.microsoft.com/en-us/azure/azure-monitor/app/asp-net-exceptions)** |  Create charts and alerts based on function failures and server exceptions. The **Operation Name** is the function name. Failures in dependencies aren't shown unless you implement custom telemetry for dependencies. |
| **[Performance](https://learn.microsoft.com/en-us/azure/azure-monitor/app/performance-counters)** | Analyze performance issues by viewing resource utilization and throughput per **Cloud role instances**. This performance data can be useful for debugging scenarios where functions are bogging down your underlying resources. |
| **[Metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/metrics-charts)** | Create charts and alerts that are based on metrics. Metrics include the number of function invocations, execution time, and success rates. |
| **[Live Metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/app/live-stream)** | View metrics data as it's created in near real time. |
