---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model

**Learn page, split into 20 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article introduces working with Azure Functions in .NET using the isolated worker model. This model lets your project target versions of .NET independently of other runtime components. For information about specific .NET versions supported, see [supported version](#supported-versions). 

Use the following links to get started right away building .NET isolated worker model functions.

| Getting started | Concepts| Samples |
|--|--|--| 
| <ul><li>[Using Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)</li><li>[Using command line tools](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)</li><li>[Using Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>)</li></ul> | <ul><li>[Hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)</li><li>[Monitoring](<../../07_Security_Monitoring_and_Troubleshooting/functions_monitoring/_index.md>)</li> | <ul><li>[Reference samples](https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples)</li></ul> |

To learn about deploying an isolated worker model project to Azure, see [Deploy to Azure Functions](#deploy-to-azure-functions).

## Sections (read in order)

1. [Benefits of the isolated worker model](<01_Benefits_of_the_isolated_worker_mo.md>)
2. [Supported versions](<02_Supported_versions.md>)
3. [Project structure](<03_Project_structure.md>)
4. [Project and package references](<04_Project_and_package_references.md>)
5. [Start-up and configuration](<05_Start_up_and_configuration.md>)
6. [Start-up and configuration - Configuration](<06_Start_up_and_configuration_Configu.md>)
7. [Start-up and configuration - Dependency injection](<07_Start_up_and_configuration_Depende.md>)
8. [Start-up and configuration - Middleware](<08_Start_up_and_configuration_Middlew.md>)
9. [Start-up and configuration - Customizing JSON serialization](<09_Start_up_and_configuration_Customi.md>)
10. [Methods recognized as functions](<10_Methods_recognized_as_functions.md>)
11. [Function parameters](<11_Function_parameters.md>)
12. [Async programming](<12_Async_programming.md>)
13. [Bindings](<13_Bindings.md>)
14. [HTTP trigger](<14_HTTP_trigger.md>)
15. [Logging](<15_Logging.md>)
16. [Performance optimizations](<16_Performance_optimizations.md>)
17. [Deploy to Azure Functions](<17_Deploy_to_Azure_Functions.md>)
18. [Debugging](<18_Debugging.md>)
19. [Preview .NET versions](<19_Preview_NET_versions.md>)
20. [Next steps](<20_Next_steps.md>)
