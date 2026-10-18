---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_1_version_4"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# <a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x

**Learn page, split into 12 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4)

<!-- explainer:start -->
> **From Microsoft Learn** - This article shows you how to migrate your existing function apps running on version 1.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Go isn't supported by version 1.x of the Azure Functions runtime, so there's no Go-specific migration path. To create a first-class Go function app on version 4.x, see the [Go quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).

> **Important**
> Java isn't supported by version 1.x of the Azure Functions runtime. Perhaps you're instead looking to [migrate your Java app from version 3.x to version 4.x](<../migrate_version_3_version_4/_index.md>). If you're migrating a version 1.x function app, select either C# or JavaScript above.  

> **Important**
> TypeScript isn't supported by version 1.x of the Azure Functions runtime. Perhaps you're instead looking to [migrate your TypeScript app from version 3.x to version 4.x](<../migrate_version_3_version_4/_index.md>). If you're migrating a version 1.x function app, select either C# or JavaScript above.  

> **Important**
> PowerShell isn't supported by version 1.x of the Azure Functions runtime. Perhaps you're instead looking to [migrate your PowerShell app from version 3.x to version 4.x](<../migrate_version_3_version_4/_index.md>). If you're migrating a version 1.x function app, select either C# or JavaScript above.  

> **Important**
> Python isn't supported by version 1.x of the Azure Functions runtime. Perhaps you're instead looking to [migrate your Python app from version 3.x to version 4.x](<../migrate_version_3_version_4/_index.md>). If you're migrating a version 1.x function app, select either C# or JavaScript above.

> **Important**
> [Support ended for version 1.x of the Azure Functions runtime on September 14, 2026](https://aka.ms/azure-functions-retirements/hostv1). Migrate your apps to version 4.x by following the instructions in this article. For historical runtime 1.x behavior and reference resources, see the [runtime 1.x legacy reference](<../functions_runtime_1x_legacy/_index.md>).

This article walks you through the process of safely migrating your function app to run on version 4.x of the Functions runtime. Because project migration instructions are language dependent, make sure to choose your development language from the selector at the [top of the article](#top).

If you are running version 1.x of the runtime in Azure Stack Hub, see [Considerations for Azure Stack Hub](#considerations-for-azure-stack-hub) first.

## Sections (read in order)

1. [Identify function apps to migrate](<01_Identify_function_apps_to_migrate.md>)
2. [Choose your target .NET version](<02_Choose_your_target_NET_version.md>)
3. [Prepare for migration](<03_Prepare_for_migration.md>)
4. [Migrate your local project](<04_Migrate_your_local_project.md>)
5. [Migrate your local project - Project file](<05_Migrate_your_local_project_Project.md>)
6. [Migrate your local project - Package and namespace changes](<06_Migrate_your_local_project_Package.md>)
7. [Migrate your local project - Program.cs file](<07_Migrate_your_local_project_Program.md>)
8. [Migrate your local project - host.json file](<08_Migrate_your_local_project_host_js.md>)
9. [Migrate your local project - local.settings.json file](<09_Migrate_your_local_project_local_s.md>)
10. [Migrate your local project - Class name changes](<10_Migrate_your_local_project_Class_n.md>)
11. [Migrate your local project - Other code changes](<11_Migrate_your_local_project_Other_c.md>)
12. [Migrate your local project - HTTP trigger template](<12_Migrate_your_local_project_HTTP_tr.md>)
