---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json/08_logging"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later - logging

[← healthMonitor](<07_healthMonitor.md>) · [singleton →](<09_singleton.md>) · section 8/10 of [host.json reference for Azure Functions 2.x and later](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Controls the logging behaviors of the function app, including Application Insights.

```json
"logging": {
    "fileLoggingMode": "debugOnly",
    "logLevel": {
      "Function.MyFunction": "Information",
      "default": "None"
    },
    "console": {
        ...
    },
    "applicationInsights": {
        ...
    }
}
```

|Property  |Default | Description |
|---------|---------|---------|
|fileLoggingMode|debugOnly|Determines the file logging behavior when running in Azure. Options are `never`, `always`, and `debugOnly`. This setting isn't used when running locally. When possible, you should use Application Insights when debugging your functions in Azure. Using `always` negatively impacts your app's cold start behavior and data throughput. The default `debugOnly` setting generates log files when you're debugging using the Azure portal. |
|logLevel|n/a|Object that defines the log category filtering for functions in the app. This setting lets you filter logging for specific functions. For more information, see [Configure log levels](<../../07_Security_Monitoring_and_Troubleshooting/configure_monitoring/03_Configure_log_levels.md#configure-log-levels>). |
|console|n/a| The [console](#console) logging setting. |
|applicationInsights|n/a| The [applicationInsights](#applicationinsights) setting. |

## managedDependency

Managed dependency is a feature that is currently only supported with PowerShell based functions. It enables dependencies to be automatically managed by the service. When the `enabled` property is set to `true`, the `requirements.psd1` file is processed. Dependencies are updated when any minor versions are released. For more information, see [Managed dependency](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#dependency-management>) in the PowerShell article.

```json
{
    "managedDependency": {
        "enabled": true
    }
}
```

## queues

Configuration settings can be found in [Storage queue triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue/_index.md>).

## sendGrid

Configuration setting can be found in [SendGrid triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_sendgrid/_index.md>).

## serviceBus

Configuration setting can be found in [Service Bus triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_service_bus/_index.md>).
