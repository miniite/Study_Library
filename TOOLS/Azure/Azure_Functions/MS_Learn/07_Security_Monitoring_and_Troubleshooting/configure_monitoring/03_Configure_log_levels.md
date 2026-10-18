---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/configure_monitoring/03_Configure_log_levels"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to configure monitoring for Azure Functions - Configure log levels

[← Configure categories](<02_Configure_categories.md>) · [Configure sampling →](<04_Configure_sampling.md>) · section 3/9 of [How to configure monitoring for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Learn how to connect your function app to Application Insights for monitoring and how to configure data collection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *log level* is assigned to every log. The value is an integer that indicates relative importance:

|LogLevel    |Code| Description |
|------------|---|--------------|
|Trace       | 0 |Logs that contain the most detailed messages. These messages might contain sensitive application data. These messages are disabled by default and should never be enabled in a production environment.|
|Debug       | 1 | Logs that are used for interactive investigation during development. These logs should primarily contain information useful for debugging and have no long-term value. |
|Information | 2 | Logs that track the general flow of the application. These logs should have long-term value. |
|Warning     | 3 | Logs that highlight an abnormal or unexpected event in the application flow, but don't otherwise cause the application execution to stop. |
|Error       | 4 | Logs that highlight when the current flow of execution is stopped because of a failure. These errors should indicate a failure in the current activity, not an application-wide failure. |
|Critical    | 5 | Logs that describe an unrecoverable application or system crash, or a catastrophic failure that requires immediate attention. |
|None        | 6 | Disables logging for the specified category. |

The [*host.json* file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-host-json) configuration determines how much logging a functions app produces. These log level settings are applied globally to the .NET logging pipeline and affect all log destinations, including Application Insights, Azure Monitor diagnostic settings (such as the `FunctionAppLogs` table), and local file logs. Any log entry filtered out by these settings won't appear in any of these destinations.

For each category, you indicate the minimum log level to send by configuring the `logging.logLevel` settings in the *host.json* file.

The following examples define logging based on the following rules:

+ The default logging level is set to `Warning` to prevent [excessive logging](#solutions-with-high-volume-of-telemetry) for unanticipated categories.
+ `Host.Aggregator` and `Host.Results` are set to lower levels. Setting logging levels too high (especially higher than `Information`) can result in loss of metrics and performance data.
+ Logging for function runs is set to `Information`. If necessary, you can [override](<../../11_Reference/functions_host_json/10_Override_host_json_values.md#override-hostjson-values>) this setting in local development to `Debug` or `Trace`.

```json
{
  "logging": {
    "fileLoggingMode": "debugOnly",
    "logLevel": {
      "default": "Warning",
      "Host.Aggregator": "Trace",
      "Host.Results": "Information",
      "Function": "Information"
    }
  }
}
```

If *[host.json]* includes multiple logs that start with the same string, the more defined logs ones are matched first. Consider the following example that logs everything in the runtime, except `Host.Aggregator`, at the `Error` level:

```json
{
  "logging": {
    "fileLoggingMode": "debugOnly",
    "logLevel": {
      "default": "Information",
      "Host": "Error",
      "Function": "Error",
      "Host.Aggregator": "Information"
    }
  }
}
```

You can use a log level setting of `None` to prevent any logs from being written for a category.

> **Caution**
> Azure Functions integrates with Application Insights by storing telemetry events in Application Insights tables. If you set a category log level to any value different from `Information`, it prevents the telemetry from flowing to those tables, and you won't be able to see related data in the **Application Insights** and **Function Monitor** tabs.
>
> For example, for the previous samples:
>
> + If you set the `Host.Results` category to the `Error` log level, Azure gathers only host execution telemetry events in the `requests` table for failed function executions, preventing the display of host execution details of successful executions in both the **Application Insights** and **Function Monitor** tabs.
> + If you set the `Function` category to the `Error` log level, it stops gathering function telemetry data related to `dependencies`, `customMetrics`, and `customEvents` for all the functions, preventing you from viewing any of this data in Application Insights. Azure gathers only `traces` logged at the `Error` level.
>
> In both cases, Azure continues to collect errors and exceptions data in the **Application Insights** and **Function Monitor** tabs. For more information, see [Solutions with high-volume of telemetry](#solutions-with-high-volume-of-telemetry).

## Configure the aggregator

As noted in the previous section, the runtime aggregates data about function executions over a period of time. The default period is 30 seconds or 1,000 runs, whichever comes first. You can configure this setting in the *[host.json]* file. For example:

```json
{
    "aggregator": {
      "batchSize": 1000,
      "flushTimeout": "00:00:30"
    }
}
```
