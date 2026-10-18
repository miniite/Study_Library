---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_dotnet_class_library/02_Functions_class_library_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop legacy C# class library functions using Azure Functions - Functions class library project

[← Supported versions](<01_Supported_versions.md>) · [Methods recognized as functions →](<03_Methods_recognized_as_functions.md>) · section 2/15 of [Develop legacy C# class library functions using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/15)** - Understand how to use C# to develop and publish code as class libraries that run in-process with the Azure Functions runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Visual Studio, the **Azure Functions** project template creates a C# class library project that contains the following files:

- [host.json](<../../11_Reference/functions_host_json/_index.md>) - stores configuration settings that affect all functions in the project when running locally or in Azure.
- [local.settings.json](<../functions_develop_local/03_Local_project_files.md#local-settings-file>) - stores app settings and connection strings that are used when running locally. This file contains secrets and isn't published to your function app in Azure. Instead, [add app settings to your function app](<../functions_develop_vs/08_Function_app_settings.md#function-app-settings>).

When you build the project, a folder structure that looks like the following example is generated in the build output directory:

```text
<framework.version>
 | - bin
 | - MyFirstFunction
 | | - function.json
 | - MySecondFunction
 | | - function.json
 | - host.json
```

This directory is what gets deployed to your function app in Azure. The binding extensions required in [version 2.x](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>) of the Functions runtime are [added to the project as NuGet packages](<../functions_develop_vs/05_Add_bindings.md#add-bindings>).

> **Important**
> The build process creates a *function.json* file for each function. This *function.json* file isn't meant to be edited directly. You can't change binding configuration or disable the function by editing this file. To learn how to disable a function, see [How to disable functions](<../../06_Hosting_Scale_and_Networking/disable_function.md>).
