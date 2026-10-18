---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_versions/01_Levels_of_support_Languages"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Compare Azure Functions runtime versions - Levels of support + Languages

[← overview](<_index.md>) · [Run on a specific version →](<02_Run_on_a_specific_version.md>) · section 1/5 of [Compare Azure Functions runtime versions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how Azure Functions supports multiple versions of the runtime, and understand the differences between them and how to choose the one that's right for you.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-versions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Levels of support

There are two levels of support:

* **Generally available (GA)** - Fully supported and approved for production use.
* **Preview** - Not yet supported, but expected to reach GA status in the future.

All functions in a function app must share the same language. Choose the language of functions in your function app when you create the app. The language of your function app is maintained in the [FUNCTIONS\_WORKER\_RUNTIME](<../../11_Reference/functions_app_settings/_index.md>) setting, and can't be changed when there are existing functions. 

Make sure to select your preferred development language at the [top of the article](#top).
The following table shows the .NET versions supported by Azure Functions.

The supported version of .NET depends on both your Functions runtime version and your selected execution model.

**Isolated worker model**

Your function app code runs in a separate .NET worker process. Use with [supported versions of .NET and .NET Framework](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#supported-versions). For more information, see [Guide for running C# Azure Functions in the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide).

**In-process model**

> **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

Your function app code runs in the same process as the Functions host process. This model supports only [Long Term Support (LTS) versions of .NET](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library#supported-versions). For more information, see [Develop C# class library functions using Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library).  

---

**v4.x**

| Supported version | Support level | Expected end-of-support date |
| ---- | ---- |--- |
| [.NET 8 (LTS)][dotnet-policy] | GA | November 10, 2026 |

Support for .NET 6 reached the end of official support on [November 12, 2024][dotnet-policy].

> **Important**
> The in-process model currently only supports .NET 8. To be able to update your function app to use a later .NET version, you must [migrate to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-dotnet-to-isolated-model).

For more information, see [Develop C# class library functions using Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library) and [Azure Functions legacy C# script (.csx) developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp).

**v4.x**

| Supported version    | Support level | Expected end-of-support date                                  |
|----------------------|---------------|---------------------------------------------------------------|
| .NET 10              | GA            | [November 14, 2028][dotnet-policy]                            |
| .NET 9               | GA            | [November 10, 2026][dotnet-policy]<sup>1</sup>                |
| .NET 8               | GA            | [November 10, 2026][dotnet-policy]                            |
| .NET Framework 4.8.1 | GA            | See [.NET Framework Support Policy][dotnet-framework-policy]  |

<sup>1</sup> .NET 9 previously had an expected end-of-support date of May 12, 2026. During the .NET 9 service window, the .NET team extended support for STS versions to 24 months, starting with .NET 9. For more information, see [the blog post](https://devblogs.microsoft.com/dotnet/dotnet-sts-releases-supported-for-24-months/).

> **Note**
> .NET 9 is the last .NET version supported for Linux Consumption plan apps. Newer .NET versions aren't added to Linux Consumption. For more information, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex).

[dotnet-policy]: https://dotnet.microsoft.com/platform/support/policy/dotnet-core#lifecycle
[dotnet-framework-policy]: https://dotnet.microsoft.com/platform/support/policy/dotnet-framework

.NET 6 reached the end of official support on [November 12, 2024][dotnet-policy].

.NET 7 reached the end of official support on [May 14, 2024][dotnet-policy].

For more information, see [Guide for running C# Azure Functions in the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide).

---

The following table shows the language versions supported for Java function apps:

| Supported version | Support level | Supported until |
| ---- | ---- |--- |
| **Java 25** | GA | May 2029 |
| **Java 21** | GA | September 2028 |
| **Java 17** | GA | September 2027 |
| **Java 11** | GA | September 2027 |
| **Java 8** | GA | September 2027 |

> **Note**
> Java 21 is the last Java version supported for Linux Consumption plan apps. Newer Java versions aren't added to Linux Consumption. For more information, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex).

For more information on developing and running Java function apps, see [Azure Functions Java developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-java).

The following table shows the language versions supported for Node.js function apps:

| Supported version | Support level | Expected end-of-support date |
| ---- | ---- |--- |
| [Node.js 24](https://endoflife.date/nodejs) | GA | April 30, 2028 |
| [Node.js 22](https://endoflife.date/nodejs) | GA | April 30, 2027 |

TypeScript is supported through transpiling to JavaScript. For more information, see [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node#programming-model).

> **Note**
> Node.js 22 is the last Node.js version supported for Linux Consumption plan apps. Newer Node.js versions aren't added to Linux Consumption. For more information, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex).

The following table shows the language versions supported for PowerShell function apps:

| Supported version | Support level | Expected end-of-support date |
| ---- | ---- |--- |
| [PowerShell 7.6](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle#powershell-end-of-support-dates) | GA | November 14, 2028 |
| [PowerShell 7.4](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle#powershell-end-of-support-dates) | GA | November 10, 2026 |

PowerShell 7.6 is supported on all Azure Functions hosting plans except Linux Consumption, including Premium and Dedicated on Windows and Linux, Windows Consumption, and Flex Consumption.

> **Important**
> Before you upgrade a Linux Consumption plan app from PowerShell 7.4 to PowerShell 7.6, you must first [migrate the app to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex). PowerShell 7.4 is the last version supported on the Linux Consumption plan.

For more information, see [Azure Functions PowerShell developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-powershell).
The following table shows the language versions supported for Python function apps: 

| Supported version | Support level | Expected end-of-support date |
| ---- | ---- |--- |
| Python 3.14 | GA | April 2029 |
| Python 3.13 | GA | October 2029 |
| Python 3.12 | GA | October 2028 |
| Python 3.11 | GA | October 2027 |
| Python 3.10 | GA | October 2026 |

> **Note**
> Python 3.12 is the last Python version supported for Linux Consumption plan apps. Newer Python versions aren't added to Linux Consumption. For more information, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex).

For more information, see [Azure Functions Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python).
The following table shows the Go versions supported by Azure Functions:

| Supported version | Support level | Expected end-of-support date |
| ---- | ---- |--- |
| Go 1.24 or later | Preview | Pending<sup>1</sup> |

<sup>1</sup> The end-of-support date for Go support is determined when general availability (GA) is declared.

> **Note**
> Go support is currently available only for function apps hosted in the Flex Consumption plan.

For more information, see [Azure Functions Go developer reference](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-go).

For information about planned changes to language support, see the [Azure roadmap updates](https://techcommunity.microsoft.com/search?q=functions+roadmap).

For information about language versions of previously supported Functions runtime versions, see [Retired runtime versions](<../../01_Overview_and_Resources/language_support_policy.md#language-support-related-resources>).
