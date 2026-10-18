---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_http_endpoint"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an HTTP endpoint using Azure Functions in the portal

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use an HTTP trigger to create a function app with an HTTP endpoint using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-http-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions lets you run your code in a serverless environment without having to first create a virtual machine (VM) or publish a web application. In this article, you learn how to use Azure Functions to create a "hello world" HTTP trigger function in the Azure portal. 

Choose your preferred programming language at the top of the article.

>**Note**
>Editing your C# function code in the Azure portal is currently only supported for [C# script (.csx) functions](<../functions_reference_csharp/_index.md>). To learn more about the limitations on editing function code in the Azure portal, see [Development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>). 
>
> You should instead [develop your functions locally](<../functions_develop_local/_index.md>) and publish to a function app in Azure. Use one of the following links to get started with your chosen local development environment:
>+ [Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>)
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
+ [Terminal/command prompt](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
>**Note**
>Editing your Java function code in the Azure portal isn't currently supported. For more information, see [Development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>). 
> 
> You should instead [develop your functions locally](<../functions_develop_local/_index.md>) and publish to a function app in Azure. Use one of the following links to get started with your chosen local development environment:
>+ [Eclipse](<../../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>)
>+ [Gradle](<../../02_Quickstarts_and_Samples/functions_create_first_java_gradle.md>)
>+ [IntelliJ IDEA](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>) 
+ [Maven](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
>+ [Quarkus](<../../02_Quickstarts_and_Samples/functions_create_first_quarkus/_index.md>)
>+ [Spring Cloud](https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/getting-started-with-spring-cloud-function-in-azure?toc=/azure/azure-functions/toc.json)
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>) 
>**Note**
>Because of [development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>), you should instead [develop your functions locally](<../functions_develop_local/_index.md>) and publish to a function app in Azure. Use one of the following links to get started with your chosen local development environment:
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
+ [Terminal/command prompt](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
>**Note**
>Because of [development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>), you should instead [develop your functions locally](<../functions_develop_local/_index.md>) and publish to a function app in Azure. Use one of the following links to get started with your chosen local development environment:
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
+ [Terminal/command prompt](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
>**Note**
>Editing your TypeScript function code in the Azure portal isn't currently supported. For more information, see [Development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>). 
> 
> You should instead [develop your functions locally](<../functions_develop_local/_index.md>) and publish to a function app in Azure. Use one of the following links to get started with your chosen local development environment:
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
+ [Terminal/command prompt](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)
>**Note**
>Because of [development limitations in the Azure portal](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/06_Development_limitations_in_the_Azu.md#development-limitations-in-the-azure-portal>), you should instead [develop your functions locally](<../functions_develop_local/_index.md>) and publish to a function app in Azure. Use one of the following links to get started with your chosen local development environment:
>+ [Visual Studio Code](<../../02_Quickstarts_and_Samples/how_to_create_function_vs_code/_index.md>)
+ [Terminal/command prompt](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)

Please review the [known issues](<../recover_python_functions/08_Development_issues_in_the_Azure_po.md#development-issues-in-the-azure-portal>) for development of Azure Functions using Python in the Azure portal.

## Sections (read in order)

1. [Prerequisites + Create a function app](<01_Prerequisites_Create_a_function_ap.md>)
2. [Test the function](<02_Test_the_function.md>)
3. [Clean up resources](<03_Clean_up_resources.md>)
