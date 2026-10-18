---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/configure_monitoring/05_Enable_SQL_query_collection"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to configure monitoring for Azure Functions - Enable SQL query collection

[← Configure sampling](<04_Configure_sampling.md>) · [Configure scale controller logs →](<06_Configure_scale_controller_logs.md>) · section 5/9 of [How to configure monitoring for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to connect your function app to Application Insights for monitoring and how to configure data collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Application Insights automatically collects data on dependencies for HTTP requests, database calls, and for several bindings. For more information, see [Dependencies](<../functions_monitoring/04_Collecting_telemetry_data.md#dependencies>). For SQL calls, the name of the server and database is always collected and stored, but SQL query text isn't collected by default. You can use `dependencyTrackingOptions.enableSqlCommandTextInstrumentation` to enable SQL query text logging by using the following settings (at a minimum) in your [host.json file](<../../11_Reference/functions_host_json/02_applicationInsights.md#applicationinsightsdependencytrackingoptions>):

```json
"logging": {
    "applicationInsights": {
        "enableDependencyTracking": true,    
        "dependencyTrackingOptions": {
            "enableSqlCommandTextInstrumentation": true
        }
    }
}
```

For more information, see [Advanced SQL tracking to get full SQL query](https://learn.microsoft.com/en-us/azure/azure-monitor/app/asp-net-dependencies#advanced-sql-tracking-to-get-full-sql-query).
