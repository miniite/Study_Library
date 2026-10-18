---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/migrate_version_1_version_4/02_Choose_your_target_NET_version"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# <a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x - Choose your target .NET version

[← Identify function apps to migrate](<01_Identify_function_apps_to_migrate.md>) · [Prepare for migration →](<03_Prepare_for_migration.md>) · section 2/12 of [<a name="top"></a>Migrate apps from Azure Functions version 1.x to version 4.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - This article shows you how to migrate your existing function apps running on version 1.x of the Azure Functions runtime to be able to run on version 4.x of the runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-1-version-4); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On version 1.x of the Functions runtime, your C# function app targets .NET Framework.

When you migrate your function app, you have the opportunity to choose the target version of .NET. You can update your C# project to one of the following versions of .NET that are supported by Functions version 4.x: 

| .NET version       | [.NET Official Support Policy] release type        | Functions process model<sup>1,2</sup>                       |
|--------------------|----------------------------------------------------|-------------------------------------------------------------|
| .NET 10            | LTS (end of support November 14 2028)              | [Isolated worker model]                                     |
| .NET 9             | STS (end of support November 10, 2026)<sup>3</sup> | [Isolated worker model]                                     |
| .NET 8             | LTS (end of support November 10, 2026)             | [Isolated worker model],<br/>[In-process model]<sup>2</sup> |
| .NET Framework 4.8 | [See policy][netfxpolicy]                          | [Isolated worker model]                                     |

<sup>1</sup> The [isolated worker model] supports Long Term Support (LTS) and Standard Term Support (STS) versions of .NET, as well as .NET Framework. The [in-process model] only supports LTS releases of .NET, ending with .NET 8. For a full feature and functionality comparison between the two models, see [Differences between in-process and isolate worker process .NET Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-in-process-differences). 

<sup>2</sup> Support ends for the in-process model on November 10, 2026. For more information, see [this support announcement](https://aka.ms/azure-functions-retirements/in-process-model). For continued full support, you should  [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-dotnet-to-isolated-model).

<sup>3</sup> .NET 9 previously had an expected end-of-support date of May 12, 2026. During the .NET 9 service window, the .NET team extended support for STS versions to 24 months, starting with .NET 9. For more information, see [the blog post](https://devblogs.microsoft.com/dotnet/dotnet-sts-releases-supported-for-24-months/).

[.NET Official Support Policy]: https://dotnet.microsoft.com/platform/support/policy
[netfxpolicy]: https://dotnet.microsoft.com/platform/support/policy/dotnet-framework
[Isolated worker model]: ../articles/azure-functions/dotnet-isolated-process-guide.md
[In-process model]: ../articles/azure-functions/functions-dotnet-class-library.md

> **Tip**
> **Unless your app depends on a library or API only available to .NET Framework, update to .NET 10 on the isolated worker model.** Many apps on version 1.x target .NET Framework only because that choice was available when they were created. If your app doesn't need to stay on .NET Framework because of a dependency, target .NET 10, the current long-term support (LTS) release.
>
> Although you can choose to use the in-process model instead, this approach isn't recommended if you can avoid it. [Support ends for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model), so you need to move to the isolated worker model before then. Migrating models while you migrate to version 4.x decreases the total effort required, and the isolated worker model gives your app [additional benefits](<../../04_Languages_and_Development/dotnet_isolated_in_process_differences/_index.md>), including the ability to target future versions of .NET more easily. If you're moving to the isolated worker model, the [.NET Upgrade Assistant] can also handle many of the necessary code changes for you.

The isolated worker model examples in this guide target .NET 10. The .NET 8 examples apply only to the in-process model.
