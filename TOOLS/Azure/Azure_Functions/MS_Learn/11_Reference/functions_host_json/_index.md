---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 2.x and later

**Learn page, split into 10 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json)

<!-- explainer:start -->
> **From Microsoft Learn** - Describes the various available settings for the Azure Functions host that can be set in the host.json file for the Functions v4 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> [!div class="op_single_selector" title1="Select the version of the Azure Functions runtime you are using: "]
> * [Version 1](<../functions_host_json_v1/_index.md>)
> * [Version 2+](<_index.md>)

The host.json metadata file contains configuration options that affect all functions in a function app instance. This article lists the settings that are available starting with version 2.x of the Azure Functions runtime.  

> **Note**
> This article is for Azure Functions 2.x and later versions.  For a reference of host.json in Functions 1.x, see [host.json reference for Azure Functions 1.x](<../functions_host_json_v1/_index.md>).

Other function app configuration options are managed depending on where the function app runs:

+ **Deployed to Azure**: in your [application settings](<../functions_app_settings/_index.md>) 
+ **On your local computer**: in the [local.settings.json](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) file.

Configurations in host.json related to bindings are applied equally to each function in the function app. 

You can also [override or apply settings per environment](#override-hostjson-values) using application settings.

## Sections (read in order)

1. [Sample host.json file](<01_Sample_host_json_file.md>)
2. [applicationInsights](<02_applicationInsights.md>)
3. [blobs](<03_blobs.md>)
4. [customHandler](<04_customHandler.md>)
5. [extensionBundle](<05_extensionBundle.md>)
6. [functionTimeout](<06_functionTimeout.md>)
7. [healthMonitor](<07_healthMonitor.md>)
8. [logging](<08_logging.md>)
9. [singleton](<09_singleton.md>)
10. [Override host.json values](<10_Override_host_json_values.md>)
