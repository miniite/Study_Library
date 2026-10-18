---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/dotnet_isolated_process_guide/03_Project_structure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Guide for running C# Azure Functions in the isolated worker model - Project structure

[← Supported versions](<02_Supported_versions.md>) · [Project and package references →](<04_Project_and_package_references.md>) · section 3/20 of [Guide for running C# Azure Functions in the isolated worker model](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/20)** - Learn how to use the .NET isolated worker model to run your C# functions in Azure, which lets you run your functions on currently supported versions of .NET and .NET Framework.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide](https://learn.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A .NET project for Azure Functions that uses the isolated worker model is basically a .NET console app project that targets a supported .NET runtime. The following files are the basic files required in any .NET isolated project:

+ C# project file (.csproj) that defines the project and dependencies.
+ Program.cs file that's the entry point for the app.
+ Any code files [defining your functions](#methods-recognized-as-functions).
+ [host.json](<../../11_Reference/functions_host_json/_index.md>) file that defines configuration shared by functions in your project.
+ [local.settings.json](<../functions_develop_local/03_Local_project_files.md#local-settings-file>) file that defines environment variables used by your project when run locally on your machine.
 
For complete examples, see the [.NET 8 sample project](https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples/FunctionApp) and the [.NET Framework 4.8 sample project](https://github.com/Azure/azure-functions-dotnet-worker/tree/main/samples/NetFxWorker).
