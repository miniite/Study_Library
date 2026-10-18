---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs)

<!-- explainer:start -->
> **From Microsoft Learn** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual Studio provides a way to develop, test, and deploy C# class library functions to Azure. If this experience is your first with Azure Functions, see [Azure Functions overview](<../../01_Overview_and_Resources/functions_overview.md>).

To get started right away, consider completing the [Functions quickstart for Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>). 

This article provides detailed information about how to use Visual Studio to develop C# class library functions and publish them to Azure. 
There are two models for developing C# class library functions: the [isolated worker model](<../dotnet_isolated_process_guide/_index.md>) and the [in-process model](<../functions_dotnet_class_library/_index.md>).
You're reading the isolated worker model version of this article. You can select your preferred model at the top of the article. 
You're reading the in-process model version of this article. You can select your preferred model at the top of the article.

> **Important**
> [Support for the in-process model ends on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We recommend that you [migrate your apps to the isolated worker model](<../../10_Migration_Guides/migrate_dotnet_to_isolated_model/_index.md>).
Unless otherwise noted, procedures and examples shown are for Visual Studio 2022. For more information about Visual Studio 2022 releases, see the [release notes](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-notes) or the [preview release notes](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-notes-preview).

## Sections (read in order)

1. [Prerequisites + Create an Azure Functions project](<01_Prerequisites_Create_an_Azure_Func.md>)
2. [Work with app settings locally](<02_Work_with_app_settings_locally.md>)
3. [Configure the project for local development](<03_Configure_the_project_for_local_de.md>)
4. [Add a function to your project](<04_Add_a_function_to_your_project.md>)
5. [Add bindings](<05_Add_bindings.md>)
6. [Run functions locally](<06_Run_functions_locally.md>)
7. [Publish to Azure](<07_Publish_to_Azure.md>)
8. [Function app settings](<08_Function_app_settings.md>)
9. [Remote debugging](<09_Remote_debugging.md>)
10. [Test functions](<10_Test_functions.md>)
11. [Related content](<11_Related_content.md>)
