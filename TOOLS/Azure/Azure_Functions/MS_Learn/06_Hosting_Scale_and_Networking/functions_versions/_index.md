---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare Azure Functions runtime versions

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Azure Functions supports multiple versions of the runtime, and understand the differences between them and how to choose the one that's right for you.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions currently supports only version 4.x of the runtime host.

> **Important**
> [Support ended for version 1.x of the Azure Functions runtime on September 14, 2026](https://aka.ms/azure-functions-retirements/hostv1). [Migrate your apps to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-1-version-4) for full support.

Versions 2.x and 3.x of the Azure Functions runtime are also no longer supported. For more information, see [Retired versions](#retired-versions).

> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

[Migrate apps from Azure Functions version 3.x to version 4.x](<../../10_Migration_Guides/migrate_version_3_version_4/_index.md>).

## Sections (read in order)

1. [Levels of support + Languages](<01_Levels_of_support_Languages.md>)
2. [Run on a specific version](<02_Run_on_a_specific_version.md>)
3. [Minimum extension versions](<03_Minimum_extension_versions.md>)
4. [Retired versions](<04_Retired_versions.md>)
5. [Locally developed application versions](<05_Locally_developed_application_vers.md>)
