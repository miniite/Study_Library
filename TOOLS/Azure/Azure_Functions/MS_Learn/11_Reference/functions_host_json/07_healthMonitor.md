---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json/07_healthMonitor"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later - healthMonitor

[← functionTimeout](<06_functionTimeout.md>) · [logging →](<08_logging.md>) · section 7/10 of [host.json reference for Azure Functions 2.x and later](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration settings for [Host health monitor](https://github.com/Azure/azure-webjobs-sdk-script/wiki/Host-Health-Monitor).

```json
{
    "healthMonitor": {
        "enabled": true,
        "healthCheckInterval": "00:00:10",
        "healthCheckWindow": "00:02:00",
        "healthCheckThreshold": 6,
        "counterThreshold": 0.80
    }
}
```

|Property  |Default | Description |
|---------|---------|---------| 
|enabled|true|Specifies whether the feature is enabled. | 
|healthCheckInterval|10 seconds|The time interval between the periodic background health checks. | 
|healthCheckWindow|2 minutes|A sliding time window used in conjunction with the `healthCheckThreshold` setting.| 
|healthCheckThreshold|6|Maximum number of times the health check can fail before a host recycle is initiated.| 
|counterThreshold|0.80|The threshold at which a performance counter will be considered unhealthy.|

## http

Configuration settings can be found in [http triggers and bindings](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook.md#hostjson-settings>).
