---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_dotnet_to_isolated_model"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate C# apps from the in-process model to the isolated worker model

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate your existing C# function apps running on .NET in the in-process model to the isolated worker model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> [Support for the in-process model ends on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). Migrate your apps to the isolated worker model by following the instructions in this article.

This article walks you through the process of safely migrating your .NET function app from the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) to the [isolated worker model][isolated-guide]. To learn about the high-level differences between these models, see the [execution mode comparison](<../../04_Languages_and_Development/dotnet_isolated_in_process_differences/_index.md>).

This guide assumes that your app is running on version 4.x of the Functions runtime. If not, use the following guides to upgrade your host version. These host-version migration guides also help you migrate to the isolated worker model as you work through them.

- [Migrate apps from Azure Functions version 2.x and 3.x to version 4.x](<../migrate_version_3_version_4/_index.md>)
- [Migrate apps from Azure Functions version 1.x to version 4.x](<../migrate_version_1_version_4/_index.md>)

When supported, this article takes advantage of [ASP.NET Core integration] in the isolated worker model, which improves performance and provides a familiar programming model when your app uses HTTP triggers.

## Sections (read in order)

1. [Identify function apps to migrate](<01_Identify_function_apps_to_migrate.md>)
2. [Migrate your local project](<02_Migrate_your_local_project.md>)
3. [Migrate your local project - Project file](<03_Migrate_your_local_project_Project.md>)
4. [Migrate your local project - Package references](<04_Migrate_your_local_project_Package.md>)
5. [Migrate your local project - Program.cs file](<05_Migrate_your_local_project_Program.md>)
6. [Migrate your local project - Function signature changes](<06_Migrate_your_local_project_Functio.md>)
7. [Migrate your local project - local.settings.json file](<07_Migrate_your_local_project_local_s.md>)
8. [Migrate your local project - host.json file](<08_Migrate_your_local_project_host_js.md>)
9. [Migrate your local project - Other code changes](<09_Migrate_your_local_project_Other_c.md>)
10. [Migrate your local project - HTTP trigger migration example](<10_Migrate_your_local_project_HTTP_tr.md>)
11. [Update your function app in Azure](<11_Update_your_function_app_in_Azure.md>)
