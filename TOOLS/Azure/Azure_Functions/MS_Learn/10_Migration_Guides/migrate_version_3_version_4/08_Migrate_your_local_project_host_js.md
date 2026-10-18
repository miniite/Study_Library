---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_3_version_4/08_Migrate_your_local_project_host_js"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate apps from Azure Functions version 3.x to version 4.x - Migrate your local project - host.json file

[← Migrate your local project - local.settings.json file](<07_Migrate_your_local_project_local_s.md>) · [Migrate your local project - Class name changes →](<09_Migrate_your_local_project_Class_n.md>) · section 8/14 of [Migrate apps from Azure Functions version 3.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/14)** - Learn how to migrate your existing function apps running on version 3.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**.NET 10**

No changes are required to your `host.json` file. However, if your Application Insights configuration in this file from your in-process model project, you might want to make other changes in your `Program.cs` file. The `host.json` file only controls logging from the Functions host runtime, and in the isolated worker model, some of these logs come from your application directly, giving you more control. See [Managing log levels in the isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) for details on how to filter these logs.

**.NET Framework 4.8**

No changes are required to your `host.json` file. However, if your Application Insights configuration in this file from your in-process model project, you might want to make other changes in your `Program.cs` file. The `host.json` file only controls logging from the Functions host runtime, and in the isolated worker model, some of these logs come from your application directly, giving you more control. See [Managing log levels in the isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) for details on how to filter these logs.

**.NET 8 (in-process model)**

No changes are required to your `host.json` file.

---
