---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/15_MDMaxBackgroundUpgradePeriod"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - MDMaxBackgroundUpgradePeriod

[← FUNCTIONS\_WORKER\_RUNTIME](<14_FUNCTIONS_WORKER_RUNTIME.md>) · [MDNewSnapshotCheckPeriod →](<16_MDNewSnapshotCheckPeriod.md>) · section 15/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Controls the managed dependencies background update period for PowerShell function apps, with a default value of `7.00:00:00` (weekly).

Each PowerShell worker process initiates checking for module upgrades on the PowerShell Gallery on process start and every `MDMaxBackgroundUpgradePeriod` after the start. When a new module version is available in the PowerShell Gallery, it's installed to the file system and made available to PowerShell workers. Decreasing this value lets your function app get newer module versions sooner, but it also increases the app resource usage, including network I/O, CPU, and storage. Increasing this value decreases the app's resource usage, but it can also delay delivering new module versions to your app.

|Key|Sample value|
|---|------------|
|MDMaxBackgroundUpgradePeriod|`7.00:00:00`|

To learn more, see [Dependency management](<../../04_Languages_and_Development/functions_reference_powershell/08_Dependency_management.md#dependency-management>).
