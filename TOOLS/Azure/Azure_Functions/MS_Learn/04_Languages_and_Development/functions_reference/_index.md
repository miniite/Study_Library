---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer guide

**Learn page, split into 5 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the Azure Functions concepts and techniques that you need to develop functions in Azure, across all programming languages and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Azure Functions, all functions share some core technical concepts and components, regardless of your preferred language or development environment. This article is language-specific. Choose your preferred language at the top of the article.

This article assumes that you already read the [Azure Functions overview](<../../01_Overview_and_Resources/functions_overview.md>).

If you prefer to jump right in, you can complete a quickstart tutorial using [Visual Studio](<../../02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/_index.md>), [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-csharp), or from the [command prompt](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-csharp).
If you prefer to jump right in, you can complete a quickstart tutorial using [Maven](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-java) (command line), [Eclipse](<../../02_Quickstarts_and_Samples/functions_create_maven_eclipse.md>), [IntelliJ IDEA](<../../02_Quickstarts_and_Samples/functions_create_maven_intellij/_index.md>), [Gradle](<../../02_Quickstarts_and_Samples/functions_create_first_java_gradle.md>), [Quarkus](<../../02_Quickstarts_and_Samples/functions_create_first_quarkus/_index.md>), [Spring Cloud](https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/getting-started-with-spring-cloud-function-in-azure?toc=/azure/azure-functions/toc.json), or [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-java).
If you prefer to jump right in, you can complete a quickstart tutorial using [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-node) or from the [command prompt](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-node).
If you prefer to jump right in, you can complete a quickstart tutorial using [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-typescript) or from the [command prompt](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-typescript).
If you prefer to jump right in, you can complete a quickstart tutorial using [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-powershell) or from the [command prompt](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-powershell).
If you prefer to jump right in, you can complete a quickstart tutorial using [Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-vs-code-python) or from the [command prompt](https://learn.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-python).

## Sections (read in order)

1. [Code project](<01_Code_project.md>)
2. [Development tools](<02_Development_tools.md>)
3. [Deployment](<03_Deployment.md>)
4. [Connect to services](<04_Connect_to_services.md>)
5. [Open source repositories](<05_Open_source_repositories.md>)
