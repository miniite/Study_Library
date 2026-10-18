---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_1_version_4/09_Migrate_your_local_project_local_s"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# <a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x - Migrate your local project - local.settings.json file

[← Migrate your local project - host.json file](<08_Migrate_your_local_project_host_js.md>) · [Migrate your local project - Class name changes →](<10_Migrate_your_local_project_Class_n.md>) · section 9/12 of [<a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - This article shows you how to migrate your existing function apps running on version 1.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The local.settings.json file is only used when running locally. For information, see [Local settings file](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>). In version 1.x, the local.settings.json file has only two required values:

When you migrate to version 4.x, make sure that your local.settings.json file has at least the following elements:

**.NET 10**

> **Note**
> When migrating from running in-process to running in an isolated worker process, you need to change the `FUNCTIONS_WORKER_RUNTIME` value to "dotnet-isolated".

**.NET Framework 4.8**

> **Note**
> When migrating from running in-process to running in an isolated worker process, you need to change the `FUNCTIONS_WORKER_RUNTIME` value to "dotnet-isolated".

**.NET 8 (in-process model)**

```json
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "AzureWebJobsStorageConnectionStringValue",
        "FUNCTIONS_WORKER_RUNTIME": "dotnet",
        "FUNCTIONS_INPROC_NET8_ENABLED": "1"
    }
}
```

> **Note**
> When choosing to target .NET 8 using the in-process model, you need to set the `FUNCTIONS_WORKER_RUNTIME` value to "dotnet" and set the `FUNCTIONS_INPROC_NET8_ENABLED` value to "1".

---
