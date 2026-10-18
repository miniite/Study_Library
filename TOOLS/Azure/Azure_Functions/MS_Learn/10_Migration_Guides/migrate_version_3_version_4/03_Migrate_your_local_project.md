---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_3_version_4/03_Migrate_your_local_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate apps from Azure Functions version 3.x to version 4.x - Migrate your local project

[← Prepare for migration](<02_Prepare_for_migration.md>) · [Migrate your local project - Project file →](<04_Migrate_your_local_project_Project.md>) · section 3/14 of [Migrate apps from Azure Functions version 3.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/14)** - Learn how to migrate your existing function apps running on version 3.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Upgrading instructions are language dependent. If you don't see your language, choose it from the selector at the [top of the article](#top).

Choose the tab that matches your target version of .NET and the desired process model (in-process or isolated worker process).

> **Tip**
> If you're moving to an LTS or STS version of .NET using the isolated worker model, the [.NET Upgrade Assistant] can be used to automatically make many of the changes mentioned in the following sections.
