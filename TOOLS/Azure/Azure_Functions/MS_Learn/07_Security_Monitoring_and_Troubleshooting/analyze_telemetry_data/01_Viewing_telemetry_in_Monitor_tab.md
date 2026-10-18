---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/analyze_telemetry_data/01_Viewing_telemetry_in_Monitor_tab"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Azure Functions telemetry in Application Insights - Viewing telemetry in Monitor tab

[← overview](<_index.md>) · [View telemetry in Application Insights →](<02_View_telemetry_in_Application_Insi.md>) · section 1/5 of [Analyze Azure Functions telemetry in Application Insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to view and query for Azure Functions telemetry data collected by and stored in Azure Application Insights.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data](https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With [Application Insights integration enabled](<../configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>), you can view telemetry data in the **Monitor** tab.

1. In the function app page, select a function that has run at least once after Application Insights was configured. Then, select **Monitor** from the left pane. Select **Refresh** periodically, until the list of function invocations appears.

   ![Invocations list](<../../_media/monitor_tab_ai_invocations_9aff11.png>)

    > **Note**
    > It can take up to five minutes for the list to appear while the telemetry client batches data for transmission to the server. The delay doesn't apply to the [Live Metrics Stream](https://learn.microsoft.com/en-us/azure/azure-monitor/app/live-stream). That service connects to the Functions host when you load the page, so logs are streamed directly to the page.

1. To see the logs for a particular function invocation, select the **Date (UTC)** column link for that invocation. The logging output for that invocation appears in a new page.

   ![Invocation details](<../../_media/invocation_details_ai_4141b3.png>)

1. Choose **Run in Application Insights** to view the source of the query that retrieves the Azure Monitor log data in Azure Log. If this is your first time using Azure Log Analytics in your subscription, you're asked to enable it.

1. After you enable Log Analytics, the following query is displayed. You can see that the query results are limited to the last 30 days (`where timestamp > ago(30d)`), and the results show no more than 20 rows (`take 20`). In contrast, the invocation details list for your function is for the last 30 days with no limit.

   ![Application Insights Analytics invocation list](<../../_media/ai_analytics_invocation_list_7d9f91.png>)

For more information, see [Query telemetry data](#query-telemetry-data) later in this article.
