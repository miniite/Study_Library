---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/analyze_telemetry_data/04_Query_scale_controller_logs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze Azure Functions telemetry in Application Insights - Query scale controller logs

[← Query telemetry data](<03_Query_telemetry_data.md>) · [Consumption plan-specific metrics →](<05_Consumption_plan_specific_metrics.md>) · section 4/5 of [Analyze Azure Functions telemetry in Application Insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to view and query for Azure Functions telemetry data collected by and stored in Azure Application Insights.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data](https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_This feature is in preview._

After enabling both [scale controller logging](<../configure_monitoring/06_Configure_scale_controller_logs.md#configure-scale-controller-logs>) and [Application Insights integration](<../configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>), you can use the Application Insights log search to query for the emitted scale controller logs. Scale controller logs are saved in the `traces` collection under the **ScaleControllerLogs** category.

The following query can be used to search for all scale controller logs for the current function app within the specified time period:

```kusto
traces 
| extend CustomDimensions = todynamic(tostring(customDimensions))
| where CustomDimensions.Category == "ScaleControllerLogs"
```

The following query expands on the previous query to show how to get only logs indicating a change in scale:

```kusto
traces 
| extend CustomDimensions = todynamic(tostring(customDimensions))
| where CustomDimensions.Category == "ScaleControllerLogs"
| where message == "Instance count changed"
| extend Reason = CustomDimensions.Reason
| extend PreviousInstanceCount = CustomDimensions.PreviousInstanceCount
| extend NewInstanceCount = CustomDimensions.CurrentInstanceCount
```

## Query Flex Consumption code deployment logs

The following query can be used to search for all code deployment logs for the current function app within the specified time period:

```kusto
traces
| extend deploymentId = customDimensions.deploymentId
| where deploymentId != ''
| project timestamp, deploymentId, message, severityLevel, customDimensions, appName
```
