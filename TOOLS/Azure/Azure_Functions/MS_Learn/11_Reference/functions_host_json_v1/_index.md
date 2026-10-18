---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json_v1"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 1.x

**Learn page, split into 8 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference documentation for the Azure Functions host.json file with the v1 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> [Support ended for version 1.x of the Azure Functions runtime on September 14, 2026](https://aka.ms/azure-functions-retirements/hostv1). [Migrate your apps to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4) for full support.

The *host.json* metadata file contains configuration options that affect all functions in a function app instance. This article lists the settings that are available for the version 1.x runtime. The JSON schema is at http://json.schemastore.org/host.

> **Note**
> This article preserves the *host.json* reference for Azure Functions runtime 1.x. For other historical information, see the [runtime 1.x legacy reference](<../../10_Migration_Guides/functions_runtime_1x_legacy/_index.md>). For the current *host.json* reference, see [host.json reference for Azure Functions 2.x and later](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json).

Other function app configuration options are managed in your [app settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings).

Some host.json settings are only used when running locally in the [local.settings.json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local#local-settings-file) file.

## Sections (read in order)

1. [Sample host.json file](<01_Sample_host_json_file.md>)
2. [DocumentDB](<02_DocumentDB.md>)
3. [healthMonitor](<03_healthMonitor.md>)
4. [http](<04_http.md>)
5. [logger](<05_logger.md>)
6. [queues](<06_queues.md>)
7. [serviceBus](<07_serviceBus.md>)
8. [singleton](<08_singleton.md>)
