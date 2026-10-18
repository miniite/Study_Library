---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_3_version_4"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate apps from Azure Functions version 3.x to version 4.x

**Learn page, split into 14 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate your existing function apps running on version 3.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> As of December 13, 2022, function apps running on versions 2.x and 3.x of the Azure Functions runtime have reached the end of extended support. For more information, see [Retired versions](<../../06_Hosting_Scale_and_Networking/functions_versions/04_Retired_versions.md#retired-versions>).

Azure Functions version 4.x is highly backwards compatible to version 3.x. Most apps should safely migrate to 4.x without requiring significant code changes. For more information about Functions runtime versions, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).

> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

This article walks you through the process of safely migrating your function app to run on version 4.x of the Functions runtime. Because project migration instructions are language dependent, make sure to choose your development language from the selector at the top of the article.

> **Important**
> First-class Go function apps aren't supported on version 3.x of the Azure Functions runtime, so there's no Go-specific migration path. To create a first-class Go function app on version 4.x, see the [Go quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>).

## Sections (read in order)

1. [Identify function apps to migrate + Choose your target .NET version](<01_Identify_function_apps_to_migrate.md>)
2. [Prepare for migration](<02_Prepare_for_migration.md>)
3. [Migrate your local project](<03_Migrate_your_local_project.md>)
4. [Migrate your local project - Project file](<04_Migrate_your_local_project_Project.md>)
5. [Migrate your local project - Package and namespace changes](<05_Migrate_your_local_project_Package.md>)
6. [Migrate your local project - Program.cs file](<06_Migrate_your_local_project_Program.md>)
7. [Migrate your local project - local.settings.json file](<07_Migrate_your_local_project_local_s.md>)
8. [Migrate your local project - host.json file](<08_Migrate_your_local_project_host_js.md>)
9. [Migrate your local project - Class name changes](<09_Migrate_your_local_project_Class_n.md>)
10. [Migrate your local project - Other code changes](<10_Migrate_your_local_project_Other_c.md>)
11. [Migrate your local project - HTTP trigger template](<11_Migrate_your_local_project_HTTP_tr.md>)
12. [Migrate your local project - Run the pre-upgrade validator](<12_Migrate_your_local_project_Run_the.md>)
13. [Update your function app in Azure](<13_Update_your_function_app_in_Azure.md>)
14. [Breaking changes between 3.x and 4.x](<14_Breaking_changes_between_3_x_and_4.md>)
