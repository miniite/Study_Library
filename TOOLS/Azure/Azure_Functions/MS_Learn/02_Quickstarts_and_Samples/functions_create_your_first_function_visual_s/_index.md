---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create your first C# function in Azure using Visual Studio

**Learn page, split into 6 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio)

<!-- explainer:start -->
> **From Microsoft Learn** - In this quickstart, you learn how to use Visual Studio to create and publish a C# HTTP triggered function to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you use Visual Studio to create local C# function projects and then easily publish this project to run in a scalable serverless environment in Azure. If you prefer to develop your C# apps locally using Visual Studio Code, you should instead consider the [Visual Studio Code-based version](<../how_to_create_function_vs_code/_index.md>) of this article.

By default, this article shows you how to create C# functions that run on .NET 8 in an [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>). Function apps that run in an isolated worker process are supported on all versions of .NET that are supported by Functions. For more information, see [Supported versions](<../../04_Languages_and_Development/dotnet_isolated_process_guide/02_Supported_versions.md#supported-versions>).

In this article, you learn how to:

> [!div class="checklist"]
> * Use Visual Studio to create a C# class library project.
> * Create a function that responds to HTTP requests.
> * Run your code locally to verify function behavior.
> * Deploy your code project to Azure Functions.

Completing this quickstart incurs a small cost of a few USD cents or less in your Azure account.

This video shows you how to create a C# function in Azure.
> [!VIDEO efa236ad-db85-4dfc-9f1e-b353c3b09498]

The steps in the video are also described in the following sections.

## Sections (read in order)

1. [Prerequisites + Create a function app project](<01_Prerequisites_Create_a_function_ap.md>)
2. [Rename the function](<02_Rename_the_function.md>)
3. [Run the function locally](<03_Run_the_function_locally.md>)
4. [Publish the project to Azure](<04_Publish_the_project_to_Azure.md>)
5. [Verify your function in Azure](<05_Verify_your_function_in_Azure.md>)
6. [Clean up resources](<06_Clean_up_resources.md>)
