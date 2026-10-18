---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/19_Monitor_your_app_in_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Monitor your app in Azure

[← View currently supported regions](<18_View_currently_supported_regions.md>) · [overview ↑](<_index.md>) · section 19/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Monitor provides these distinct sets of metrics to help you better understand how your function app runs in Azure:

- Platform metrics: provides infrastructure-level insights
- Application Insights: provides code-level insights, including traces and error logs.

If you [enable Application Insights in your app](<../../07_Security_Monitoring_and_Troubleshooting/configure_monitoring/07_Enable_Application_Insights_integr.md#enable-application-insights-integration>), you can:

- Track detailed execution times and dependencies
- Monitor individual function performance
- Analyze failures and exceptions
- Correlate platform metrics with application behavior by using custom queries

For more information, see [Monitor Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/monitor_functions.md>).

### Supported metrics

Run this script to view all of the platform metrics that are currently available for your app:

```azurecli
appId=$(az functionapp show --name <APP_NAME> --resource-group <RESOURCE_GROUP> --query id -o tsv)
az monitor metrics list-definitions --resource $appId --query "[].{Name:name.localizedValue,Value:name.value}" -o table
```

In this example, replace `<RESOURCE_GROUP>` and `<APP_NAME>` with your resource group and function app names. This script gets the fully qualified app ID and returns the available platform metrics in a table.

### View metrics

You can review current metrics either in the Azure portal or by using the Azure CLI.

In the Azure portal, you can also create metrics alerts and pin charts and other reports to dashboards in the portal.

**Azure CLI**

Use this script to generate a report of the current metrics for your app:

```azurecli
appId=$(az functionapp show --name <APP_NAME> --resource-group <RESOURCE_GROUP> --query id -o tsv)

echo -e "\nAlways-ready and on-demand execution counts..."
az monitor metrics list --resource $appId --metric "AlwaysReadyFunctionExecutionCount" --interval PT1H --output table
az monitor metrics list --resource $appId --metric "OnDemandFunctionExecutionCount" --interval PT1H --output table

echo -e "\nExecution units (MB-ms) in always-ready and on-demand execution counts..."
az monitor metrics list --resource $appId --metric "AlwaysReadyFunctionExecutionUnits" --interval PT1H --output table
az monitor metrics list --resource $appId --metric "OnDemandFunctionExecutionUnits" --interval PT1H --output table

echo -e "\nAlways-ready resource utilization..."
az monitor metrics list --resource $appId --metric "AlwaysReadyUnits" --interval PT1H --output table

echo -e "\nMemory utilization..."
az monitor metrics list --resource $appId --metric "AverageMemoryWorkingSet" --interval PT1H --output table
az monitor metrics list --resource $appId --metric "MemoryWorkingSet" --interval PT1H --output table

echo -e "\nInstance count and CPU utilization..."
az monitor metrics list --resource $appId --metric "InstanceCount" --interval PT1H --output table
az monitor metrics list --resource $appId --metric "CpuPercentage" --interval PT1H --output table
```

**Azure portal**

1. In your function app page in the [Azure portal], select **Monitoring** > **Metrics**. If the current chart is blank, select **+ Add metric**.

1. With your app as the **Scope**, choose one or more of the supported **Metric** options to add to the current chart.

1. Repeat the previous step to add other metrics to the chart.

1. (Optional) Select **Save to dashboard** to add the current chart to a new or existing dashboard. Remember to include both always-ready and on-demand metrics for broad visibility.

1. (Optional) Select **New alert rule** to create an alert on a specific metric. Remember to include both always-ready and on-demand metrics for broad visibility.

**Visual Studio Code**

You can't currently review and set metrics by using Visual Studio Code.

---

To learn more about metrics for Azure Functions, see [Monitor Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/monitor_functions.md>).

### View logs

When you connect your app to Application Insights, you can better analyze your app performance and troubleshoot problems during execution. In the Application Insights resource for your app:

- Use **Performance** to analyze response times and dependencies.
- Use **Failures** to identify any errors that occur after migration.
- Create custom queries in **Logs** to analyze function behavior.

For example, use this query to compare success rates by instance:

Use this query to compare success rates by instance:

```kusto
requests
| where timestamp > ago(7d)
| summarize successCount=countif(success == true), failureCount=countif(success == false) by bin(timestamp, 1h), cloud_RoleName
| render timechart
```

Use this query to analyze the number of instances that are actively processing your function:

```kusto
let _startTime = ago(20m); //Adjust start time as needed
let _endTime = now(); //Adjust end time as needed
let bins = 1s; //Adjust bin as needed - this will give per second results
requests
| where operation_Name == 'EventHubsTrigger' //Replace with the name of the function in the function app that you are analyzing
| where timestamp between(_startTime .. _endTime)
| make-series dcount(cloud_RoleInstance) default=0 on timestamp from _startTime to _endTime step bins
| render columnchart
```

### View costs

Because you can tune your app to adjust performance versus operating costs, it's important to track the costs associated with running your app in the Flex Consumption plan.

To view the current costs:

1. In your function app page in the [Azure portal], select the resource group link.

1. In the resource group page, select **Cost Management** > **Cost analysis**.

1. Review the current costs and cost trajectory of the app itself.

1. Optionally, select **Cost Management** > **Alerts** and then **+ Add** to create a new alert for the app.

## Fine-tune your app

The Flex Consumption plan provides several settings that you can tune to refine the performance of your app. Actual performance and costs can vary based on your app-specific workload patterns and configuration. For example, higher [memory instance sizes](<../flex_consumption_plan/02_Instance_sizes.md#instance-sizes>) can improve performance for memory-intensive operations but at a higher cost per active period.

Here are some adjustments you can make to fine-tune performance versus cost:

- [Adjust concurrency settings](<../../05_Triggers_and_Bindings/functions_concurrency/_index.md>) to maximize throughput per instance.
- [Choose the appropriate memory size](#configure-instance-memory) for your workload. Higher memory sizes cost more but can improve performance.

## Related content

- [Azure Functions Flex Consumption plan hosting](<../flex_consumption_plan/_index.md>)
- [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)

[`az functionapp create`]: /cli/azure/functionapp#az-functionapp-create
[remote build]: ./functions-deployment-technologies.md#remote-build
[Azure portal]: https://portal.azure.com
