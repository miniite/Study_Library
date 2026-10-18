---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/configure_monitoring/08_Solutions_with_high_volume_of_tele"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to configure monitoring for Azure Functions - Solutions with high volume of telemetry

[← Enable Application Insights integration](<07_Enable_Application_Insights_integr.md>) · [Overriding monitoring configuration at runtime →](<09_Overriding_monitoring_configuratio.md>) · section 8/9 of [How to configure monitoring for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Learn how to connect your function app to Application Insights for monitoring and how to configure data collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Function apps are an essential part of solutions that can cause high volumes of telemetry, such as IoT solutions, rapid event driven solutions, high load financial systems, and integration systems. In this case, you should consider extra configuration to reduce costs while maintaining observability.

The generated telemetry can be consumed in real-time dashboards, alerting, detailed diagnostics, and so on. Depending on how the generated telemetry is consumed, you need to define a strategy to reduce the volume of data generated. This strategy allows you to properly monitor, operate, and diagnose your function apps in production. Consider the following options:

+ **Use the correct table plan**:  [Table plans](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-platform-logs#table-plans) help you manage data costs by controlling how often you use the data in a table and the kind of analysis you need to perform. To reduce costs, you can choose the `Basic` plan, which does lack some features available in the `Analytics` plan.
  
+ **Use sampling**: As mentioned [previously](#configure-sampling), sampling helps to dramatically reduce the volume of telemetry events ingested while maintaining a statistically correct analysis. It could happen that even using sampling you still get a high volume of telemetry. Inspect the options that [adaptive sampling](https://learn.microsoft.com/en-us/azure/azure-monitor/app/sampling#configuring-adaptive-sampling-for-aspnet-applications) provides to you. For example, set the `maxTelemetryItemsPerSecond` to a value that balances the volume generated with your monitoring needs. Keep in mind that the telemetry sampling is applied per host executing your function app.

+ **Default log level**: Use `Warning` or `Error` as the default value for all telemetry categories. Later, you can decide which [categories](#configure-categories) you want to set at the `Information` level, so that you can monitor and diagnose your functions properly.

+ **Tune your functions telemetry**: With the default log level set to `Error` or `Warning`, no detailed information from each function is gathered (dependencies, custom metrics, custom events, and traces). For those functions that are key for production monitoring, define an explicit entry for the `Function.<YOUR_FUNCTION_NAME>` category and set it to `Information`, so that you can gather detailed information. To avoid gathering [user-generated logs](<../functions_monitoring/04_Collecting_telemetry_data.md#writing-to-logs>) at the `Information` level, set the `Function.<YOUR_FUNCTION_NAME>.User` category to the `Error` or `Warning` log level.

+ **Host.Aggregator category**: As described in [configure categories](#configure-categories), this category provides aggregated information of function invocations. The information from this category is gathered in the Application Insights `customMetrics` table, and is shown in the function **Overview** tab in the Azure portal. Depending on how you configure the aggregator, consider that there can be a delay, determined by the `flushTimeout` setting, in the telemetry gathered. If you set this category to a value different from `Information`, you stop gathering the data in the `customMetrics` table and don't display metrics in the function **Overview** tab.

  The following screenshot shows `Host.Aggregator` telemetry data displayed in the function **Overview** tab:

  ![Screenshot that shows the Host.Aggregator telemetry displayed in the function Overview tab.](<../../_media/host_aggregator_function_overview_0d3f3c.png>)

  The following screenshot shows `Host.Aggregator` telemetry data in Application Insights `customMetrics` table:

  ![Screenshot that shows Host.Aggregator telemetry in the customMetrics Application Insights table.](<../../_media/host_aggregator_custom_metrics_e60d6d.png>)

+ **Host.Results category**: As described in [configure categories](#configure-categories), this category provides the runtime-generated logs indicating the success or failure of a function invocation. The information from this category is gathered in the Application Insights `requests` table, and is shown in the function **Monitor** tab and in different Application Insights dashboards (Performance, Failures, and so on). If you set this category to a value different than `Information`, you gather only telemetry generated at the log level defined (or higher). For example, setting it to `error` results in tracking requests data only for failed executions.

  The following screenshot shows the `Host.Results` telemetry data displayed in the function **Monitor** tab:

  ![Screenshot that shows Host.Results telemetry in the function Monitor tab.](<../../_media/host_results_function_monitor_7f79a8.png>)

  The following screenshot shows `Host.Results` telemetry data displayed in Application Insights Performance dashboard:

  ![Screenshot that shows the Host.Results telemetry in the Application Insights Performance dashboard.](<../../_media/host_results_application_insights_30a0da.png>)

+ **Host.Aggregator vs Host.Results**: Both categories provide good insights about function executions. If needed, you can remove the detailed information from one of these categories, so that you can use the other for monitoring and alerting.
Here's a sample:

``` json
{
  "version": "2.0",  
  "logging": {
    "logLevel": {
      "default": "Warning",
      "Function": "Error",
      "Host.Aggregator": "Error",
      "Host.Results": "Information", 
      "Function.Function1": "Information",
      "Function.Function1.User": "Error"
    },
    "applicationInsights": {
      "samplingSettings": {
        "isEnabled": true,
        "maxTelemetryItemsPerSecond": 1,
        "excludedTypes": "Exception"
      }
    }
  }
} 
```

With this configuration:

+ The default value for all functions and telemetry categories is set to `Warning` (including Microsoft and Worker categories). So, by default, all errors and warnings generated by runtime and custom logging are gathered.

+ The `Function` category log level is set to `Error`, so for all functions, by default, only exceptions and error logs are gathered. Dependencies, user-generated metrics, and user-generated events are skipped.

+ For the `Host.Aggregator` category, as it's set to the `Error` log level, aggregated information from function invocations isn't gathered in the `customMetrics` Application Insights table, and information about executions counts (total, successful, and failed) aren't shown in the function overview dashboard.

+ For the `Host.Results` category, all the host execution information is gathered in the `requests` Application Insights table. All the invocations results are shown in the function Monitor dashboard and in Application Insights dashboards.

+ For the function called `Function1`, we set the log level to `Information`. So, for this concrete function, all the telemetry is gathered (dependency, custom metrics, and custom events). For the same function, we set the `Function1.User` category (user-generated traces) to `Error`, so only custom error logging is gathered.

+ Sampling is configured to send one telemetry item per second per type, excluding the exceptions. This sampling happens for each server host running our function app. So, if we have four instances, this configuration emits four telemetry items per second per type and all the exceptions that might occur.

  > **Note**
  > Metric counts such as request rate and exception rate are adjusted to compensate for the sampling rate, so that they show approximately correct values in Metric Explorer.

> **Tip**
> Experiment with different configurations to ensure that you cover your requirements for logging, monitoring, and alerting. Also, ensure that you have detailed diagnostics in case of unexpected errors or malfunctioning.
