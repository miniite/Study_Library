---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_dotnet_to_isolated_model/07_Migrate_your_local_project_local_s"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate C# apps from the in-process model to the isolated worker model - Migrate your local project - local.settings.json file

[← Migrate your local project - Function signature changes](<06_Migrate_your_local_project_Functio.md>) · [Migrate your local project - host.json file →](<08_Migrate_your_local_project_host_js.md>) · section 7/11 of [Migrate C# apps from the in-process model to the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn how to migrate your existing C# function apps running on .NET in the in-process model to the isolated worker model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The *local.settings.json* file is only used when running locally. For information, see [Local settings file](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>).

When migrating from running in-process to running in an isolated worker process, you need to change the `FUNCTIONS_WORKER_RUNTIME` value to *dotnet-isolated*. Ensure that your *local.settings.json* file has at least the following elements:

```json
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "UseDevelopmentStorage=true",
        "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated"
    }
}
```

The value you have for `AzureWebJobsStorage` might be different. You don't need to change its value as part of the migration.
