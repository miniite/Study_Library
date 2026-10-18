---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_in_process_differences/02_Supported_versions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-in-process-differences"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Differences between the isolated worker model and the in-process model for .NET on Azure Functions - Supported versions

[← Execution model comparison table](<01_Execution_model_comparison_table.md>) · [overview ↑](<_index.md>) · section 2/2 of [Differences between the isolated worker model and the in-process model for .NET on Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Compares features and functionality differences between running .NET Functions in-process or as an isolated worker process.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-in-process-differences](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-in-process-differences); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

## Next steps

> [!div class="nextstepaction"]
> [Learn more about the isolated worker model](<../dotnet_isolated_process_guide/_index.md>)

> [!div class="nextstepaction"]
> [Migrate to the isolated worker model][migrate]

[migrate]: ./migrate-dotnet-to-isolated-model.md

[`ILogger`]: /dotnet/api/microsoft.extensions.logging.ilogger
[`ILogger<T>`]: /dotnet/api/microsoft.extensions.logging.logger-1
