---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/monitor_functions_reference"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions monitoring data reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - This article contains important reference material you need when you monitor Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-reference](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

See [Monitor Azure Functions](<monitor_functions.md>) for details on the data you can collect for Azure Functions and how to use it.

See [Monitor executions in Azure Functions](<functions_monitoring/_index.md>) for details on using Application Insights to collect and analyze log data from individual functions in your function app.

Hosting plans that allow your apps to scale dynamically support extra Functions-specific metrics: 

**Flex Consumption plan**

These metrics are used to estimate the costs associated with _on demand_ and _always ready_ meters used for billing in a [Flex Consumption plan](<../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>):

| Metric | Description | Meter calculation |
| ------ | ---------- | ----------------- |
| **On Demand Function Execution Count**    | Total number of function executions in on demand instances.  | `OnDemandFunctionExecutionCount` relates to the **On Demand Total Executions** meter.  |
| **Always Ready Function Execution Count** | Total number of function executions in always ready instances. | `AlwaysReadyFunctionExecutionCount` relates to the **Always Ready Total Executions** meter. |
| **On Demand Function Execution Units**  | Total MB-milliseconds from on demand instances while actively executing functions. | `OnDemandFunctionExecutionUnits / 1,024,000` is the On Demand Execution Time meter, in GB-seconds. |
| **Always Ready Function Execution Units** | Total MB-milliseconds from always ready instances while actively executing functions. | `AlwaysReadyFunctionExecutionUnits / 1,024,000` is the Always Ready Execution Time meter, in GB-seconds. |
| **Always Ready Units** | The total MB-milliseconds of always ready instances assigned to the app, whether or not functions are actively executing. | `AlwaysReadyUnits / 1,024,000` is the Always Ready Baseline meter, in GB-seconds. |

In this table, all execution units are calculated by multiplying the fixed instance memory size, such as 512 MB or 2,048 MB, by total execution times, in milliseconds.

These metrics are used to monitor the performance and scaling behavior of your function app in a Flex Consumption plan:

| Metric | Description |
| ------ | ----------- |
| **Automatic Scaling Instance Count** | The number of instances on which this app is running. Note that this is emitted every 30 seconds, and given Flex Consumption scales out and in fast, the number will be an aggregate of all new instances the app used in this time period. Make sure to change the aggregation to the minimum possible in the graph and the aggregation to "count". |
| **Memory working set** | The current amount of memory used by the app, in MB. Can be further filtered for each instance of the app. |
| **Average memory working set** | The average amount of memory used by the app, in megabytes (MB). Can be further filtered for each instance of the app. |
| **CPU Percentage** | The average percentage of CPU being used. Can be further filtered for each instance of the app. This is currently rolling out and might not be available for apps in all regions yet. |

These performance metrics help you understand resource utilization and scaling patterns in your Flex Consumption function app. The instance count metric is particularly useful for monitoring the dynamic scaling behavior, while memory and CPU metrics provide insights into resource consumption patterns.

**Consumption plan**

These metrics are used specifically when [estimating Consumption plan costs](<../06_Hosting_Scale_and_Networking/functions_consumption_costs/_index.md>). 

| Metric | Description |
| ---- | ---- |
| **FunctionExecutionCount** | Function execution count indicates the number of times your function app executed. This value correlates to the number of times a function runs in your app. This metric isn't currently supported for Premium and Dedicated (App Service) plans running on Linux.|
| **FunctionExecutionUnits** | Function execution units are a combination of execution time and your memory usage. Memory data isn't a metric currently available through Azure Monitor. However, if you want to optimize the memory usage of your app, can use the performance counter data collected by Application Insights. This metric isn't currently supported for Premium and Dedicated (App Service) plans running on Linux.|

---

### Supported metrics for Microsoft.Web/sites

The following table lists the metrics available for the Microsoft.Web/sites resource type. Most of these metrics apply to both function app and web apps, which both run on App Service.

>**Note**
>These metrics aren't available when your function app runs on Linux in a [Consumption plan](<../06_Hosting_Scale_and_Networking/consumption_plan.md>).

### Supported resource logs for Microsoft.Web/sites

The log specific to Azure Functions is **FunctionAppLogs**.

For more information, see the [App Service monitoring data reference](https://learn.microsoft.com/en-us/azure/app-service/monitor-app-service-reference#metrics).

### App Services
Microsoft.Web/sites
- [FunctionAppLogs](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/functionapplogs)

The following table lists operations related to Azure Functions that might be created in the activity log.

| Operation | Description |
|:---|:---|
|Microsoft.web/sites/functions/listkeys/action | Return the [keys for the function](<../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).|
|Microsoft.Web/sites/host/listkeys/action | Return the [host keys for the function app](<../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).|
|Microsoft.Web/sites/host/sync/action | [Sync triggers](<../08_Deployment_and_Integration/functions_deployment_technologies/03_Key_concepts.md#trigger-syncing>) operation.|
|Microsoft.Web/sites/start/action| Function app started. |
|Microsoft.Web/sites/stop/action| Function app stopped.|
|Microsoft.Web/sites/write| Change a function app setting, such as runtime version or enable remote debugging.|

You may also find logged operations that relate to the underlying App Service behaviors. For a more complete list, see [Microsoft.Web resource provider operations](https://learn.microsoft.com/en-us/azure/role-based-access-control/resource-provider-operations#microsoftweb).

## Related content

- See [Monitor Azure Functions](<monitor_functions.md>) for a description of monitoring Azure Functions.
- See [Monitor Azure resources with Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/monitor-azure-resource) for details on monitoring Azure resources.
