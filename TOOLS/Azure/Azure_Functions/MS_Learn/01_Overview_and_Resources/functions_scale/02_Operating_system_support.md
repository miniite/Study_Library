---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scale/02_Operating_system_support"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosting options - Operating system support

[← Overview of plans](<01_Overview_of_plans.md>) · [Function app timeout duration →](<03_Function_app_timeout_duration.md>) · section 2/10 of [Azure Functions hosting options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Compare the various options you need to consider when choosing a hosting plan in which to run your function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table shows operating system support for the hosting options. 

| Hosting | Linux<sup>1</sup> deployment| Windows<sup>2</sup> deployment | 
| --- | --- | --- | 
| **[Flex Consumption plan]** | ✅ Code-only<br/>❌ Container (not supported) | ❌ Not supported |
| **[Premium plan]** | ✅ Code-only<br/>✅ Container | ✅ Code-only | 
| **[Dedicated plan]** | ✅ Code-only<br/>✅ Container | ✅ Code-only |
| **[Container Apps]** | ✅ Container-only | ❌ Not supported |
| **[Consumption plan]** | ✅ Code-only (Retired)<br/>❌ Container (not supported) | ✅ Code-only (legacy) |

1. Linux is the only supported operating system for the [Python runtime stack](<../../04_Languages_and_Development/functions_reference_python/_index.md>).  
2. Windows deployments are code-only. Azure Functions doesn't currently support Windows containers. 

> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.
