---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/02_Supported_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Supported versions

[← Benefits of the isolated worker model](<01_Benefits_of_the_isolated_worker_mo.md>) · [Project structure →](<03_Project_structure.md>) · section 2/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Versions of the Functions runtime support specific versions of .NET. To learn more about Functions versions, see [Azure Functions runtime versions overview](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions). Version support also depends on whether your functions run in-process or isolated worker process. 

>**Note**
>To learn how to change the Functions runtime version used by your function app, see [view and update the current runtime version](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/set-runtime-version#view-the-current-runtime-version).

The following table shows the highest level of .NET or .NET Framework that can be used with a specific version of Functions.

| Functions runtime version | [Isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide) | [In-process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library)<sup>3</sup> |
| ---- | --- | ---- |
| Functions 4.x<sup>1</sup> | .NET 10<sup>4</sup><br/>.NET 9.0<br/>.NET 8.0<br/>.NET Framework 4.8<sup>2</sup> | .NET 8.0 |

<sup>1</sup> .NET 6 was previously supported on both models but reached the [end of official support] on November 12, 2024. .NET 7 was previously supported on the isolated worker model but reached the [end of official support] on May 14, 2024. 

<sup>2</sup> The build process also requires the [.NET SDK](https://dotnet.microsoft.com/download).

<sup>3</sup> Support ends for the in-process model on November 10, 2026. For more information, see [this support announcement](https://aka.ms/azure-functions-retirements/in-process-model). For continued full support, you should  [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-dotnet-to-isolated-model).

<sup>4</sup> You can't run .NET 10 apps on Linux in the Consumption plan. To run on Linux, you should instead use the [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan). For step-by-step migration instructions, see [Migrate Consumption plan apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex).

For the latest news about Azure Functions releases, including the removal of specific older minor versions, monitor [Azure App Service announcements](https://github.com/Azure/app-service-announcements/issues).

[end of official support]: https://dotnet.microsoft.com/platform/support/policy
