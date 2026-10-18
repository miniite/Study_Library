---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_dotnet_to_isolated_model/08_Migrate_your_local_project_host_js"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate C# apps from the in-process model to the isolated worker model - Migrate your local project - host.json file

[← Migrate your local project - local.settings.json file](<07_Migrate_your_local_project_local_s.md>) · [Migrate your local project - Other code changes →](<09_Migrate_your_local_project_Other_c.md>) · section 8/11 of [Migrate C# apps from the in-process model to the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Learn how to migrate your existing C# function apps running on .NET in the in-process model to the isolated worker model.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

No changes are required to your *host.json* file. However, if your Application Insights configuration is in this file from your in-process model project, you might want to make more changes in your *Program.cs* file. The *host.json* file only controls logging from the Functions host runtime. In the isolated worker model, some of these logs come from your application directly, giving you more control. See [Managing log levels in the isolated worker model](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) for details on how to filter these logs.
