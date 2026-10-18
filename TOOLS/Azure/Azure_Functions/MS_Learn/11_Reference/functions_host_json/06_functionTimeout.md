---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json/06_functionTimeout"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later - functionTimeout

[← extensionBundle](<05_extensionBundle.md>) · [healthMonitor →](<07_healthMonitor.md>) · section 6/10 of [host.json reference for Azure Functions 2.x and later](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Indicates the timeout duration for all function executions. It follows the [timespan string format](https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-timespan-parse). A value of `-1` indicates unbounded execution, but keeping a fixed upper bound is recommended.

```json
{
    "functionTimeout": "00:05:00"
}
```
The format of the timespan string needs to follow the syntax `[d.]hh:mm:ss` and the valid values are:
- d = days (optional)
- hh = hours (0–23)
- mm = minutes (0–59)
- ss = seconds (0–59)

> **Tip**
> When you need to set a 24-hour timeout, you must define it as one day (`"1.00:00:00"`) instead of 24 hours (`"24:00:00"`). You might also use `"23:59:59"`.

For more information on the default and maximum values for specific plans, see [Function app timeout duration](<../../01_Overview_and_Resources/functions_scale/_index.md>).
